# 10 — Database

Four datastores. Only three are in this compose stack; JeMPI's Dgraph is
external.

| # | Engine | Container | DB / namespace | Owner | In this repo |
|---|---|---|---|---|---|
| 1 | PostgreSQL 16 | `hapi-db` | `hapi` | HAPI FHIR (JPA/Hibernate) | yes |
| 2 | PostgreSQL 16 | `hapi-db` | `admin_review` | admin-mediator review queue | yes (schema in code) |
| 3 | MongoDB 4.0 | `mongo-db` | `openhim-development` | OpenHIM Core (clients, channels, transactions, ATNA) | yes |
| 4 | Dgraph (+ Postgres + Kafka) | JeMPI stack (external VPS) | golden records / interactions | JeMPI | no — config only (`jempi-config/`) |

---

## 1. HAPI FHIR — `hapi` (PostgreSQL)

### Provisioning

Created automatically by the `postgres:16-alpine` entrypoint from
`POSTGRES_DB=hapi`, `POSTGRES_USER=admin`, `POSTGRES_PASSWORD=admin`
(`docker-compose.yml`). HAPI connects via
`jdbc:postgresql://hapi-db:5432/hapi` (`hapi-config/application.yaml`).

### Schema

Managed **by HAPI itself** (Hibernate `hbm2ddl`, Flyway disabled:
`spring.flyway.enabled: false`). There are no migration files in this repo — HAPI
creates/updates its ~150 tables (`hfj_resource`, `hfj_res_ver`, `hfj_spidx_*`,
`hfj_forced_id`, `trm_*`, …) on first boot and on version upgrades. Nothing here
to run manually.

### Identity-relevant configuration

| Setting | Value | Why it matters for MPI |
|---|---|---|
| `server_id_strategy: uuid` | server-assigned `Resource.id` is a UUID | the Patient's `id` stays opaque |
| `client_id_strategy: ANY` | accepts client-assigned ids incl. all-numeric | permits `PUT /Patient/{numericHealthId}` if ever used directly; the mediators now use a **conditional update** instead (`mediator/src/fhir/hapiClient.js` `conditionalUpdate`) |

### Indexes relevant to patient matching

HAPI auto-creates a search index (`hfj_spidx_token`) for every searchable token
parameter, including `Patient.identifier`. The mediator relies on
`GET /Patient?identifier=<system>|<value>` being fast and exact:

- `nepal-health-id|<id>` — the conditional-update key (`patient.js`,
  `patientIdentity.js`).
- `jempi-golden-uid|<uid>` — the patient portal's fan-out
  (`patient-portal-mediator/src/handlers/patientPortal.js`).
- `bima-insurance-number|<imis>` — demo lookups.

No custom SQL indexes are defined in the repo.

### Backup / restore

```bash
# backup
docker exec hapi-db pg_dump -U admin -Fc hapi > hapi-$(date +%F).dump
# restore (into an empty DB)
docker exec -i hapi-db pg_restore -U admin -d hapi --clean --if-exists < hapi-YYYY-MM-DD.dump
```

Volume: `hapi-db-data`. See [21 — Backup & restore](21-backup-restore.md).

### Connection troubleshooting

| Symptom | Check |
|---|---|
| `fhir` container `unhealthy` > 2 min | `docker compose logs fhir` — usually "waiting for hapi-db"; `docker compose logs hapi-db` for `pg_isready` |
| HAPI 500s on write | pool exhaustion (`maximum-pool-size: 10`) — check for stuck mediator retries |
| `admin-mediator` can't connect | it uses the **same** `hapi-db` container; verify `REVIEW_DB_HOST=hapi-db`, `REVIEW_DB_USER=admin` |

---

## 2. admin-mediator review queue — `admin_review` (PostgreSQL)

### Provisioning (automatic)

`admin-mediator/src/db/pool.js`:

1. `ensureDatabase()` connects to the `postgres` database on `hapi-db`, probes
   `pg_database` for `admin_review`, and `CREATE DATABASE "admin_review"` if
   absent (Postgres has no `CREATE DATABASE IF NOT EXISTS`; error `42P04` — race
   — is swallowed).
2. `migrate()` applies `CREATE TABLE IF NOT EXISTS review_tasks` + two indexes.

Runs on every boot before the server starts (`admin-mediator/src/index.js`
`start()`). The `hapi-db` volume already exists, so Postgres initdb hooks never
re-run — this in-app bootstrap is why.

### Schema (`review_tasks`)

Source: `admin-mediator/src/db/pool.js` `SCHEMA`.

| Column | Type | Notes |
|---|---|---|
| `id` | `UUID PRIMARY KEY` | `randomUUID()` from the app |
| `pair_key` | `TEXT NOT NULL UNIQUE` | canonical sorted pair of golden UIDs `"<x>\|<y>"` (`pairKey()` sorts hex numerically) — dedupes a pair regardless of scan direction |
| `golden_a` | `TEXT NOT NULL` | first golden UID (sorted) |
| `golden_b` | `TEXT NOT NULL` | second golden UID |
| `score` | `NUMERIC(6,4) NOT NULL` | normalised 0..1 Fellegi-Sunter score |
| `band` | `TEXT NOT NULL` | `likely` \| `possible` \| `below` |
| `status` | `TEXT NOT NULL DEFAULT 'OPEN'` | `OPEN` \| `MERGED` \| `DISMISSED` \| `MERGE_PARTIAL` |
| `detail` | `JSONB NOT NULL DEFAULT '{}'` | scored field breakdown + demographic snapshots (`a`, `b`) |
| `resolution` | `JSONB` | survivor/loser, error, timestamp |
| `resolved_by` | `TEXT` | `X-Admin-User` forwarded by the BFF |
| `resolved_at` | `TIMESTAMPTZ` | — |
| `created_at` / `updated_at` | `TIMESTAMPTZ NOT NULL DEFAULT now()` | — |

Indexes: `review_tasks_status_score_idx (status, score DESC)`,
`review_tasks_goldens_idx (golden_a, golden_b)`.

### Behavioural rules baked into the repo layer (`reviewRepo.js`)

- `upsertTask` — `INSERT ... ON CONFLICT (pair_key) DO UPDATE ... WHERE
  review_tasks.status = 'OPEN'`: a rescan refreshes an OPEN pair's score but
  **never resurrects** a `DISMISSED` / `MERGED` pair.
- `claimOpenTask` — conditional `UPDATE ... WHERE status IN ('OPEN',
  'MERGE_PARTIAL')`: two admins cannot both merge the same pair (merges are
  irreversible).
- `purgeOpenTasksForGolden` — after a merge, deletes OPEN tasks naming the now
  deleted losing golden.

### ERD

```mermaid
erDiagram
    review_tasks {
        uuid id PK
        text pair_key UK "sorted goldenA|goldenB"
        text golden_a "JeMPI golden UID"
        text golden_b "JeMPI golden UID"
        numeric score
        text band
        text status "OPEN|MERGED|DISMISSED|MERGE_PARTIAL"
        jsonb detail
        jsonb resolution
        text resolved_by
        timestamptz resolved_at
        timestamptz created_at
        timestamptz updated_at
    }
    GOLDEN_RECORD_JeMPI }o--|| review_tasks : "golden_a references (logical, cross-store)"
    GOLDEN_RECORD_JeMPI }o--|| review_tasks : "golden_b references (logical, cross-store)"
```

`golden_a` / `golden_b` are **logical** references to JeMPI golden records in a
different datastore — there is no FK. The only physical table is `review_tasks`.

### Backup / restore

```bash
docker exec hapi-db pg_dump -U admin -Fc admin_review > admin_review-$(date +%F).dump
docker exec -i hapi-db pg_restore -U admin -d admin_review --clean --if-exists < admin_review-YYYY-MM-DD.dump
```

Losing this DB loses only the review-queue history; it is rebuilt by re-running
`POST /admin/review/scan`. Already resolved (DISMISSED/MERGED) decisions are
**not** recoverable from JeMPI/HAPI — back it up.

---

## 3. OpenHIM Core — MongoDB `openhim-development`

### Provisioning

`mongo:4.0`, no auth (`mongo_url: mongodb://mongo-db/openhim-development`). OpenHIM
creates its own collections: `clients`, `channels`, `mediators`, `transactions`,
`users`, `roles`, `keystore`, `audits`, etc. No schema files here; OpenHIM owns
it.

### What lives here

| Collection | Contents | How it's populated |
|---|---|---|
| `users` | `root@openhim.org` + password | first boot; password changed via Console (doc 07 §3) |
| `clients` | one per hospital (NHFR code) + `admin-portal` + `patient-portal` | `create-hip-client.js` / `create-*-client.js` / Console |
| `channels` | the four mediator channels | mediator `syncChannels()` on every boot |
| `mediators` | mediator registrations + heartbeat | `registerMediator()` on boot |
| `transactions` | every routed request + orchestration trail | at request time (the audit log) |

### Backup / restore

```bash
docker exec mongo-db mongodump --db openhim-development --archive > openhim-$(date +%F).archive
docker exec -i mongo-db mongorestore --drop --archive < openhim-YYYY-MM-DD.archive
```

Volume: `mongo-data`. Losing this loses clients/channels/transaction history;
clients+channels are re-creatable via scripts, transactions are not.

---

## 4. JeMPI (Dgraph) — external

Not in this compose. JeMPI stores golden records and interactions in Dgraph
(graph DB) with its own Postgres + Kafka. The only artefact here is
`jempi-config/config-reference-link-dp.json` (linker rules + m/u weights).

**Schema change awareness:** the repo's linker config adds a `dob` index
(`@index(exact,trigram)`) to the Dgraph schema. Applying it requires
**regenerating the Dgraph schema** on the JeMPI host, not just a linker restart
(`jempi-config/README.md` "Deploy"). See [11 — MPI](11-mpi-jempi.md) §7.

JeMPI backup/restore is the JeMPI operator's responsibility and out of scope for
this repo.

---

## 5. Connection matrix

| From | To | Address | Auth |
|---|---|---|---|
| HAPI | hapi-db | `hapi-db:5432/hapi` | `admin`/`admin` |
| admin-mediator | hapi-db | `hapi-db:5432/{postgres,admin_review}` | `admin`/`admin` |
| OpenHIM Core | mongo-db | `mongodb://mongo-db/openhim-development` | none |
| mediator / admin-mediator | JeMPI | `${JEMPI_BASE_URL}` | none (`:50000`); Keycloak (`:50001`, not wired) |
| all mediators | HAPI | `http://fhir:8080/fhir` | none (network isolation) |
| all mediators | OpenHIM API | `https://openhim-core:8080` | OpenHIM root user (`openhim-mediator-utils` salted token) |
