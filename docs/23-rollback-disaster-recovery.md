# 23 — Rollback & Disaster Recovery

⚠️ Operations marked **DESTRUCTIVE** delete data. Take a backup
([21 §3](21-backup-restore.md)) before any of them unless the data is already
lost.

---

## 1. Application rollback (code only)

```bash
cd /opt/openhie
docker compose stop mediator fhir-intake-mediator admin-mediator patient-portal-mediator
git checkout "$(cat /opt/openhie/.last-deploy)"     # or a known-good tag/commit
docker compose up -d --build mediator fhir-intake-mediator admin-mediator patient-portal-mediator
docker compose logs -f --tail 30 mediator
```

Then re-run the smoke tests in [22 §6](22-upgrade-redeployment.md). Channels are
re-upserted on boot, so a reverted `src/openhim.js` restores the old channel
shape automatically.

If `docker-compose.yml` was part of the bad deploy: `git checkout` covers it;
follow with `docker compose up -d` (add `--force-recreate openhim-core` if its
env/entrypoint reverted).

---

## 2. Configuration rollback

`*/.env`, root `.env`, `openhim-config/realm-public.pem`, `hapi-config/`,
`jempi-config/` are **not** in git. Roll them back from the backup:

```bash
SRC=/opt/backups/openhie/<good-STAMP>
cp -a "$SRC"/mediator/.env mediator/.env            # etc for each service
cp -a "$SRC/realm-public.pem" openhim-config/realm-public.pem
docker compose up -d --force-recreate mediator admin-mediator patient-portal-mediator fhir-intake-mediator openhim-core
```

If only the realm key drifted (tokens 401 after a Keycloak change):
`./keycloak/extract-realm-pubkey.sh && docker compose up -d --force-recreate openhim-core`.

---

## 3. Database rollback

There is no "undo" for a DB — restore from backup.

| Store | Procedure | Notes |
|---|---|---|
| HAPI `hapi` | `pg_restore --clean --if-exists` from `hapi.dump` ([21 §4a](21-backup-restore.md)) | **DESTRUCTIVE** — replaces current data. Any writes since the backup are lost. |
| `admin_review` | `pg_restore --clean --if-exists` from `admin_review.dump` ([21 §4b](21-backup-restore.md)) | Or just `POST /admin/review/scan` to rebuild OPEN pairs (loses resolved-decision history) |
| OpenHIM Mongo | `mongorestore --drop` from `openhim.archive` ([21 §4c](21-backup-restore.md)) | Or recreate clients/channels via scripts; tx history is lost |
| Keycloak | delete realm + `kc.sh import` ([21 §4d](21-backup-restore.md)) | Then **re-extract the realm key** and force-recreate `openhim-core` |

**HAPI + JeMPI can drift apart on a rollback.** If you restore HAPI to before a
set of merges but JeMPI still has them merged (or vice-versa), identity and
clinical data disagree. There is no automated reconciler. Options:

- Restore **both** to the same point (JeMPI restore is the JeMPI operator's job).
- Or re-run `POST /admin/review/scan` and re-resolve — merges are idempotent
  (`admin-mediator/src/services/mergeService.js`), so re-applying a merge that
  JeMPI already has is safe.

---

## 4. Failed-migration recovery

### HAPI schema migration failed on image upgrade

Symptom: `fhir` container restarts / logs Liquibase/Hibernate errors; the `hapi`
DB is half-migrated.

1. `docker compose stop fhir`
2. Restore `hapi.dump` into `hapi` (`pg_restore --clean --if-exists`) —
   **DESTRUCTIVE**, back to the pre-upgrade schema.
3. Pin the HAPI image back to the previous working tag in `docker-compose.yml`.
4. `docker compose up -d fhir`; confirm `/fhir/metadata`.
5. Re-attempt the upgrade later on a copy of the DB first.

### `admin_review` schema change failed

`migrate()` only does `IF NOT EXISTS` — a failure means Postgres is unreachable
or the SQL is malformed. Fix by hand:
`docker exec -it hapi-db psql -U admin -d admin_review` and apply the intended
DDL, then restart `admin-mediator`. A dropped column is not auto-recreated —
restore `admin_review.dump` if data was lost.

### JeMPI Dgraph schema regen failed

The `dob` index change (`jempi-config/`) needs a schema regen on the JeMPI host.
If it fails, `eq(dob)`/`match(dob,3)` error and the write path 502s on
`crRegister`. Recovery is on the JeMPI host: restore the previous
`config-reference-link-dp.json` (`use.sh` the `.bak`) and re-bootstrap; the DB
being empty is the low-risk assumption in `jempi-config/README.md`.

---

## 5. Full stack reset — DESTRUCTIVE

```bash
cd /opt/openhie
docker compose down -v --rmi all
```

Drops: Keycloak H2 (realm, clients, mappers), OpenHIM Mongo (clients, channels,
transactions), HAPI Postgres (+ `admin_review`), Caddy certs; forces an image
re-pull. Survives on disk: `keycloak/keys/*.pem` (hospital keypairs — reused by
`create-jwt-client.sh`), `*/.env` (but `OPENHIM_PASSWORD` is now wrong — root
resets to `openhim-password`), `openhim-config/realm-public.pem` (**stale** — new
realm = new key), `hapi-config/`, `jempi-config/`. **JeMPI golden records are
untouched** — JeMPI is external, so a "fresh" stack still matches previously
registered patients.

Rebuild order (`SETUP-WINDOWS.md` §11): `docker compose up -d` → reset + propagate
OpenHIM root password ([05 §12](05-vps-deployment.md)) → realm
([05 §13](05-vps-deployment.md)) → `extract-realm-pubkey.sh`
([05 §14](05-vps-deployment.md)) → `onboard-hospital.sh` per hospital
([05 §16](05-vps-deployment.md)) → smoke test.

Only if you also deleted `openhim-config/` do you need to recreate the empty
`realm-public.pem` first (the directory trap — [05 §8](05-vps-deployment.md)).

---

## 6. Keycloak realm lost (the common disaster)

Cause: someone ran `docker compose down`. The realm's H2 DB did not survive the
ungraceful stop; Keycloak booted a fresh empty DB.

- **Safety net:** `--import-realm` + `keycloak/realm-export.json` auto-recreate
  the `openhie` realm + `demo-client`/`demo`/`demo123` on any boot where the
  realm is missing (no-op otherwise). So *something* works immediately.
- **Not covered:** every hospital client, its RSA keypair registration, its
  `sub`→NHFR mapper, and any `FACILITY_REGISTRY_JSON` entries. The Keycloak
  `sub`s change on every realm rebuild.

Recovery:

```bash
./keycloak/extract-realm-pubkey.sh
docker compose up -d --force-recreate openhim-core
docker compose restart mediator admin-mediator patient-portal-mediator fhir-intake-mediator
# then per hospital (keypairs on disk are reused):
./keycloak/onboard-hospital.sh <nhfr> "<name>"
```

`DEMO.md` budgets ~5 minutes for the hospital re-onboarding.

**Recommended production:** `KC_DB: postgres` (drop `start-dev` / `--import-realm`)
so the realm lives in a durable DB and this stops being fragile
(`SETUP-WINDOWS.md` §10j).

---

## 7. VPS recovery (host lost)

1. New VPS, same OS. Follow [04](04-linux-installation.md) + [05 §1–§8](05-vps-deployment.md).
2. `git clone` the repo (or restore `/opt/openhie` from backup for the
   non-git files).
3. Restore volumes/dumps from the latest off-box backup
   ([21 §4](21-backup-restore.md) or §5 raw-volume).
4. Restore `keycloak/keys/`, all `*.env`, root `.env`.
5. `./keycloak/extract-realm-pubkey.sh` → `docker compose up -d --force-recreate openhim-core`.
6. Re-point DNS A records at the new IP; wait for propagation; start the `vps`
   profile so Caddy re-issues certs.
7. WireGuard: bring `wg0` back up; re-add the `MASQUERADE` rule; on the JeMPI
   host, update the peer/allowed-IP for the new VPS if the WireGuard key changed.
8. Smoke tests ([22 §6](22-upgrade-redeployment.md)).

---

## 8. Destructive-operation quick list

| Command | Destroys |
|---|---|
| `docker compose down` | Keycloak realm (H2) |
| `docker compose down -v` | + all named volumes (HAPI, `admin_review`, Mongo, Caddy certs) |
| `docker compose down -v --rmi all` | + all images |
| `pg_restore --clean` | current contents of the target DB |
| `mongorestore --drop` | current contents of the Mongo DB |
| `docker volume rm openhim_*` | that volume's data |
| `kcadm.sh delete realms/openhie` | the realm and every client/mapper in it |
| JeMPI stack teardown (for schema regen) | JeMPI data store (safe only when empty — `jempi-config/README.md`) |
