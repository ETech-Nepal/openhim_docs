# 21 — Backup & Restore

There are **no backup scripts in the repo** — all procedures below are manual.

## 1. What to back up

| Item | Store | Recoverable without backup? |
|---|---|---|
| HAPI FHIR data | Postgres `hapi` (`hapi-db-data` volume) | **No** — clinical records |
| Review queue history | Postgres `admin_review` (same volume) | Partly — OPEN pairs rebuild via `POST /admin/review/scan`; **DISMISSED/MERGED decisions do not** |
| OpenHIM config + tx log | Mongo `openhim-development` (`mongo-data` volume) | Clients/channels via scripts; **transaction/audit history: no** |
| Keycloak realm | H2 in `keycloak-data` volume | Realm + demo user via `--import-realm`/`setup.sh`; **hospital clients + their `sub` mappers: no** (each has a generated keypair) |
| Hospital private keys | `keycloak/keys/*.key.pem` (host, gitignored) | **No** — must be re-issued to hospitals |
| Config files | `*/.env`, `openhim-config/realm-public.pem`, root `.env`, `hapi-config/`, `jempi-config/` | `.env` from `.env.example` + manual values; `realm-public.pem` re-extractable |
| Caddy certificates | `caddy-data` volume | Yes — Caddy re-requests (mind Let's Encrypt rate limits) |
| JeMPI golden records | external Dgraph | JeMPI operator's responsibility — **out of scope** |

## 2. Backup — automated procedure (none shipped)

None. Use §3. **Recommended:** a cron job running §3 nightly to an off-box
target.

## 3. Backup — manual procedure

Run from the repo root on the host. `STAMP=$(date +%F_%H%M)`; write to
`/opt/backups/openhie/$STAMP/`.

```bash
STAMP=$(date +%F_%H%M); DEST=/opt/backups/openhie/$STAMP
mkdir -p "$DEST"

# 3a. HAPI Postgres  (custom format, compressed, restorable table-by-table)
docker exec hapi-db pg_dump -U admin -Fc hapi          > "$DEST/hapi.dump"

# 3b. admin_review Postgres
docker exec hapi-db pg_dump -U admin -Fc admin_review  > "$DEST/admin_review.dump"

# 3c. OpenHIM Mongo
docker exec mongo-db mongodump --db openhim-development --archive > "$DEST/openhim.archive"

# 3d. Keycloak realm  (export from the running server)
docker exec keycloak /opt/keycloak/bin/kc.sh export \
  --dir /tmp/kc-export --realm openhie --users realm_file
docker cp keycloak:/tmp/kc-export "$DEST/keycloak-realm"

# 3e. config + keys + volumes-as-tar (belt and braces)
cp -a mediator/.env admin-mediator/.env patient-portal-mediator/.env \
      fhir-intake-mediator/.env .env openhim-config/realm-public.pem "$DEST/" 2>/dev/null || true
cp -a keycloak/keys "$DEST/keycloak-keys"
cp -a hapi-config jempi-config "$DEST/"

# 3f. (optional) raw volume snapshot
for v in hapi-db-data mongo-data keycloak-data; do
  docker run --rm -v "openhim_${v}:/v" -v "$DEST:/b" alpine \
    tar czf "/b/vol-${v}.tar.gz" -C /v .
done

# 3g. lock it down + ship off-box
chmod -R 600 "$DEST"; tar czf "$DEST.tar.gz" -C "$(dirname "$DEST")" "$STAMP"
# scp / rclone "$DEST.tar.gz" to remote storage
```

> Volume names are prefixed with the compose project name `openhim` → e.g.
> `openhim_hapi-db-data`. Confirm with `docker volume ls`.

**Recommended production:** encrypt `$DEST.tar.gz` (`gpg -c` or `age`) before it
leaves the host — it contains DB dumps and hospital private keys.

### 3h. Backup verification

```bash
# Postgres dumps list their contents:
docker exec -i hapi-db pg_restore -l < "$DEST/hapi.dump" | head
# Mongo archive:
docker exec -i mongo-db mongorestore --archive --dryRun < "$DEST/openhim.archive"
# Keycloak export is JSON:
jq -e '.realm=="openhie"' "$DEST/keycloak-realm/openhie-realm.json"
```

## 4. Restore — manual procedure

Stop writers first: `docker compose stop mediator fhir-intake-mediator admin-mediator patient-portal-mediator`.

```bash
SRC=/opt/backups/openhie/<STAMP>

# 4a. HAPI
docker exec -i hapi-db pg_restore -U admin -d hapi --clean --if-exists < "$SRC/hapi.dump"

# 4b. admin_review
docker exec -i hapi-db pg_restore -U admin -d admin_review --clean --if-exists < "$SRC/admin_review.dump"

# 4c. OpenHIM Mongo
docker exec -i mongo-db mongorestore --drop --archive < "$SRC/openhim.archive"

# 4d. Keycloak realm  (delete then import)
docker exec keycloak /opt/keycloak/bin/kcadm.sh config credentials \
  --server http://localhost:8080 --realm master --user admin --password admin
docker exec keycloak /opt/keycloak/bin/kcadm.sh delete realms/openhie || true
docker cp "$SRC/keycloak-realm" keycloak:/tmp/kc-import
docker exec keycloak /opt/keycloak/bin/kc.sh import --dir /tmp/kc-import
docker compose restart keycloak

# 4e. config + keys
cp -a "$SRC"/.env mediator/.env ... etc      # restore the *.env you saved
cp -a "$SRC/keycloak-keys/." keycloak/keys/

# 4f. realm key must match the restored realm
./keycloak/extract-realm-pubkey.sh
docker compose up -d --force-recreate openhim-core

# 4g. restart writers
docker compose up -d
```

### 4h. Restore verification

```bash
docker compose ps                                    # all Up / healthy
curl -fsS http://127.0.0.1:8081/fhir/metadata >/dev/null && echo "HAPI ok"
docker exec hapi-db psql -U admin -d hapi -c "select count(*) from hfj_resource;"
docker exec hapi-db psql -U admin -d admin_review -c "select status,count(*) from review_tasks group by status;"
TOKEN=$(./keycloak/get-jwt-client-token.sh <nhfr>)   # a known hospital still works
curl -k -sS "https://localhost:5000/fhir/Patient?identifier=http://mohp.gov.np/fhir/NamingSystem/nepal-health-id|<known-id>" \
  -H "Authorization: Bearer $TOKEN" | jq '.total'
```

## 5. Raw-volume restore (alternative to logical dumps)

```bash
docker compose down            # ⚠ wipes the Keycloak realm — only acceptable in a full restore
docker volume rm openhim_hapi-db-data openhim_mongo-data openhim_keycloak-data
for v in hapi-db-data mongo-data keycloak-data; do
  docker volume create "openhim_${v}"
  docker run --rm -v "openhim_${v}:/v" -v "$SRC:/b" alpine \
    sh -c "cd /v && tar xzf /b/vol-${v}.tar.gz"
done
docker compose up -d
./keycloak/extract-realm-pubkey.sh && docker compose up -d --force-recreate openhim-core
```

Use logical dumps (§4) when possible — they survive engine version changes;
raw-volume restores require the **same** Postgres/Mongo major versions.

## 6. Scheduling (recommended, not shipped)

`/etc/cron.d/openhie-backup`:

```
15 2 * * *  deploy  cd /opt/openhie && /opt/openhie/scripts/backup.sh >> /var/log/openhie-backup.log 2>&1
```

(where `scripts/backup.sh` wraps §3 — write it once from that block).
