# 22 — Upgrade / Redeployment

Two kinds of change: **application code** (this repo's mediators + config) and
**base images** (OpenHIM / HAPI / Keycloak / Postgres / Mongo / Caddi, all
pinned as `latest` except Keycloak `26.7.2` and Postgres `16` / Mongo `4.0`).

---

## 1. Pre-deployment

```bash
cd /opt/openhie
git status                                  # working tree clean?
docs/21 §3 backup block                      # FULL backup first — always
git fetch && git log --oneline HEAD..@{u}    # what's incoming
```

Note the current commit for rollback: `git rev-parse HEAD > /opt/openhie/.last-deploy`.

Maintenance window: the stack has no read replica, so writes fail during the
mediator restart (seconds). For a clean pause, `docker compose stop mediator
fhir-intake-mediator` before pulling.

---

## 2. Application code update (mediators / compose / config)

```bash
cd /opt/openhie
docker compose stop mediator fhir-intake-mediator admin-mediator patient-portal-mediator
git pull --ff-only

# review changes that need operator action:
git diff --stat HEAD@{1} HEAD -- '*/.env.example' docker-compose.yml jempi-config/

# if any *.env.example gained a variable, add it to the matching *.env by hand
# (compare: diff <(sed 's/=.*//' mediator/.env.example | sort) <(sed 's/=.*//' mediator/.env | sort))

docker compose up -d --build \
  mediator fhir-intake-mediator admin-mediator patient-portal-mediator
docker compose logs -f --tail 50 mediator     # "Mediator listening on :4000", channel upserted
```

The containers re-run `npm install` on start, so a `package.json` change is
picked up; `--build` also rebuilds the image layer.

### If `docker-compose.yml` changed

`docker compose up -d` (no service list) reconciles every service. If
`openhim-core`'s `authentication_*` env or the entrypoint changed, add
`--force-recreate openhim-core`.

### If `jempi-config/config-reference-link-dp.json` changed

- `admin-mediator` reads it at boot → `docker compose restart admin-mediator`.
- The **JeMPI host** also needs the new file applied — see
  [11 §8](11-mpi-jempi.md) (includes a possible Dgraph schema regen).

---

## 3. Base image upgrade

```bash
docker compose pull                 # pulls newer :latest / same pinned tags
docker compose up -d                # recreates changed images
docker compose --profile vps up -d  # include Caddy on a VPS
```

| Image | Upgrade risk |
|---|---|
| `hapiproject/hapi:latest` | HAPI runs its own schema migration on boot on the `hapi` DB — **irreversible**; a failed migration can leave the DB half-migrated. Backup `hapi.dump` first; test on a copy if possible. |
| `postgres:16-alpine` | Same major (16) → safe. A **major** bump (17+) needs `pg_dump`/restore, not an in-place volume. |
| `mongo:4.0` | Pinned. Bumping Mongo majors needs the documented `mongodump`/`mongorestore` upgrade path. |
| `quay.io/keycloak/keycloak:26.7.2` | Pinned. A version bump on `start-dev`/H2 is fragile — do a realm export first (`docs/21 §3d`). |
| `jembi/openhim-core:latest` | Config-schema drift possible; verify `authentication_jwt_*` still parse (plain strings). |
| `caddy:2-alpine` | Low risk; `caddy validate` after. |

**Recommended:** pin every image to a digest / explicit version before
production and upgrade deliberately.

---

## 4. Database migrations

- **HAPI:** automatic on boot (Hibernate; Flyway disabled). Nothing to run.
  A version upgrade *is* the migration — see §3.
- **`admin_review`:** `CREATE TABLE IF NOT EXISTS` + `CREATE INDEX IF NOT
  EXISTS` on every boot (`admin-mediator/src/db/pool.js`). New columns/indexes
  added to `SCHEMA` there apply automatically; **column drops/renames are not
  handled** — do those by hand with `psql` and update `SCHEMA` to match.
- **OpenHIM Mongo:** schemaless; OpenHIM handles its own.
- **JeMPI Dgraph:** the `dob` index change in `jempi-config/` needs a schema
  regen on the JeMPI host ([11 §8](11-mpi-jempi.md)).

---

## 5. Frontend

The bundled frontend is the OpenHIM **Console** (`organsushi/medisha-him:latest`)
— upgraded via `docker compose pull openhim-console && docker compose up -d
openhim-console`. In `vps` mode re-assert the `OPENHIM_CONSOLE_*` env
([17 §6](17-nginx-domain-ssl.md)). The admin duplicate-review UI is a separate
project (`../../admin_portal`, not in this repo) with its own deploy.

---

## 6. Post-deployment smoke tests

```bash
# a. everything up
docker compose ps          # add --profile vps

# b. mediators registered
#    OpenHIM Console → Mediators: 4 green ; Channels: 4 present

# c. auth chain
TOKEN=$(./keycloak/get-jwt-client-token.sh <nhfr>)   # non-empty

# d. write path (synthetic)
curl -k -sS -X POST https://localhost:5000/fhir/Patient \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/fhir+json' \
  -d '{"resourceType":"Patient","name":[{"family":"DEMO","given":["UPGRADE"]}],
       "gender":"unknown","birthDate":"1990-01-01"}' | jq '{id,identifier}'
#    → 201/200 with nepal-health-id + jempi-golden-uid

# e. dedup still works: re-POST the same body → same id

# f. read path
curl -k -sS "https://localhost:5000/fhir/Patient/<id-from-d>" \
  -H "Authorization: Bearer $TOKEN" | jq '.id'

# g. intake path
curl -k -sS -X POST https://localhost:5000/ingest \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"hospital_patient_number":"UP-1","encounter_number":"UP-SMOKE-1",
       "first_name":"UP","last_name":"TEST","sex":"other",
       "department_type":"C","department_id":"1","department_name":"Test",
       "visit_date_ad_time":"2026-01-01 00:00:00.000"}'   # → 201; replay → no dup

# h. admin queue reachable
curl -sS -u admin-portal:<pw> "https://localhost:5000/admin/review/tasks?status=OPEN" | jq '.counts'

# i. unit tests (intake mediator, no network)
docker exec fhir-intake-mediator npm test
```

Also run the OpenHIM Console **Transactions** check on (d): orchestrations
`JeMPI register` → `HAPI read` → `PUT HAPI Patient`.

---

## 7. Rollback

If any smoke test fails, see [23 — Rollback & disaster recovery](23-rollback-disaster-recovery.md).
Quick form for a code-only deploy:

```bash
docker compose stop mediator fhir-intake-mediator admin-mediator patient-portal-mediator
git checkout "$(cat /opt/openhie/.last-deploy)"
docker compose up -d --build mediator fhir-intake-mediator admin-mediator patient-portal-mediator
```

DB changes (HAPI migration, dropped `admin_review` column) do **not** roll back
with the code — restore from the pre-deploy backup ([21 §4](21-backup-restore.md)).
