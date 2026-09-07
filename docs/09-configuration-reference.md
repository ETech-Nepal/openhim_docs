# 09 — Configuration Reference

Every configuration mechanism in the repo:

| Mechanism | Files |
|---|---|
| Compose env + service definitions | `docker-compose.yml` |
| Root `.env` (compose variable substitution) | `.env` (gitignored; created by operator / `deploy-vps.sh`) |
| Mediator `.env` files | `mediator/.env`, `fhir-intake-mediator/.env`, `admin-mediator/.env`, `patient-portal-mediator/.env` (each from its `.env.example`) |
| HAPI Spring config | `hapi-config/application.yaml` |
| JeMPI linker config | `jempi-config/config-reference-link-dp.json` (applied on the JeMPI host) |
| Reverse proxy | `Caddyfile`, `Caddyfile.ip` |
| Realm import | `keycloak/realm-export.json` |
| Realm public key | `openhim-config/realm-public.pem` (generated) |

Secrets in this document are **placeholders**. The repo ships default
credentials (`admin`/`admin`, `openhim-password`, `demo123`,
`change-me-same-as-bff-...`) — these are flagged in [19 — Security](19-security.md)
§2 and must be changed for anything but local dev.

---

## 1. Root `.env` (compose substitution)

Read directly by `docker-compose.yml` and passed to `caddy` / `caddy-ip` /
`keycloak` / `openhim-core`.

| Name | Required | Purpose | Example | Source | Production |
|---|---|---|---|---|---|
| `DOMAIN` | domain mode only | Bare zone; `Caddyfile` builds `keycloak.{$DOMAIN}` etc. Also `caddy` service `DOMAIN` env. | `hie.example.org` | `docker-compose.yml` L35, `Caddyfile` | No scheme/subdomain/trailing dot |
| `VPS_IP` | raw-IP mode only | Public IP `caddy-ip` serves Keycloak on (HTTP). | `203.0.113.10` | `docker-compose.yml` L62, `Caddyfile.ip` | Test only — HTTP |
| `KEYCLOAK_PUBLIC_URL` | VPS | Becomes Keycloak `KC_HOSTNAME` → the `iss` of every token. | `https://keycloak.hie.example.org` | `docker-compose.yml` L115 | Must match what clients request tokens from |
| `KEYCLOAK_ISSUER` | VPS | Becomes OpenHIM `authentication_jwt_issuer`. | `https://keycloak.hie.example.org/realms/openhie` | `docker-compose.yml` L155 | Must equal `KEYCLOAK_PUBLIC_URL` + `/realms/openhie` |

Unset → defaults: `KC_HOSTNAME=http://localhost:8083`,
`authentication_jwt_issuer=http://localhost:8083/realms/openhie`. Any mismatch
between token `iss` and `authentication_jwt_issuer` → **401 at `:5000`**.

---

## 2. `docker-compose.yml` — service-level config

### openhim-core

| Env | Value (shipped) | Purpose |
|---|---|---|
| `mongo_url` / `mongo_atnaUrl` | `mongodb://mongo-db/openhim-development` | OpenHIM datastore |
| `NODE_ENV` | `development` | OpenHIM mode |
| `api_authenticationTypes` | `["local","basic","token","openid"]` | Allowed API auth modes |
| `authentication_enableJWTAuthentication` | `true` | Turn on Keycloak JWT auth on the transaction ports |
| `authentication_jwt_algorithms` | `RS256` | **Plain string**, not `["RS256"]` — OpenHIM does `.split(' ')` |
| `authentication_jwt_issuer` | `${KEYCLOAK_ISSUER:-http://localhost:8083/realms/openhie}` | Expected `iss` |
| `authentication_jwt_audience` | `account` | Expected `aud` |
| `authentication_jwt_secretOrPublicKey` | **not set inline** — injected by the entrypoint from `/etc/openhim/realm-public.pem` | RS256 verification key |
| entrypoint | `export authentication_jwt_secretOrPublicKey="$(cat /etc/openhim/realm-public.pem)"; exec docker-entrypoint.sh node lib/server.js` | one file = the key |
| volume | `./openhim-config/realm-public.pem:/etc/openhim/realm-public.pem:ro` | mounts the key |
| ports | `8080:8080`, `5000:5000`, `127.0.0.1:5001:5001` | API, HTTPS tx, HTTP tx (loopback) |

### keycloak

| Env | Value | Purpose |
|---|---|---|
| `KC_BOOTSTRAP_ADMIN_USERNAME` / `_PASSWORD` | `admin` / `admin` | Bootstrap admin — **change for non-local** |
| `KC_HOSTNAME` | `${KEYCLOAK_PUBLIC_URL:-http://localhost:8083}` | Advertised issuer host |
| `KC_HOSTNAME_STRICT` | `false` | Allow loopback + proxy access |
| `KC_PROXY_HEADERS` | `xforwarded` | Trust Caddy `X-Forwarded-*` |
| command | `start-dev --import-realm` | Dev mode + auto-import `realm-export.json` if realm absent |
| port | `127.0.0.1:8083:8080` | loopback only |
| volume | `keycloak-data:/opt/keycloak/data` + realm-export mount | realm persistence (H2) |

### hapi-db / mongo-db

| Item | Value |
|---|---|
| `hapi-db` `POSTGRES_DB` / `USER` / `PASSWORD` | `hapi` / `admin` / `admin` |
| `hapi-db` port | none (internal `hapi-db:5432`) |
| `mongo-db` | `mongo:4.0`, no port, `mongo-data` volume |

### fhir (HAPI)

| Item | Value |
|---|---|
| port | `127.0.0.1:8081:8080` |
| volumes | `hapi-config/application.yaml` → `/app/config/application.yaml`; `np.core-0.1.0.tgz` → `/app/config/np.core-0.1.0.tgz` |
| healthcheck | `curl -fsS http://localhost:8080/fhir/metadata` |

### caddy / caddy-ip

| Item | caddy (`vps`) | caddy-ip (`vps-ip`) |
|---|---|---|
| ports | `80`, `443` | `80` |
| config | `./Caddyfile` (needs `DOMAIN`) | `./Caddyfile.ip` (needs `VPS_IP`) |
| volumes | `caddy-data`, `caddy-config` | same |

---

## 3. `mediator/.env` (FHIR MPI Orchestrator)

Source: `mediator/src/config.js` (zod schema), `mediator/.env.example`.

| Name | Req | Purpose | Example | Prod note |
|---|---|---|---|---|
| `MEDIATOR_PORT` | no (4000) | Express listen port (container-internal) | `4000` | Do not publish |
| `MEDIATOR_URN` | **yes** | Mediator URN for OpenHIM registration | `urn:mediator:fhir-mpi-orchestrator` | Stable |
| `MEDIATOR_ROUTE_HOST` | no (`mediator`) | Host OpenHIM routes to = compose service name | `mediator` | `host.docker.internal` only if run on host |
| `NODE_ENV` | no (`development`) | `development` \| `production` \| `test` | `production` | Set `production` (pino level `info`, no pretty) |
| `OPENHIM_API_URL` | **yes** (URL) | OpenHIM Core API | `https://openhim-core:8080` | keep internal |
| `OPENHIM_USERNAME` | **yes** | OpenHIM root user | `root@openhim.org` | — |
| `OPENHIM_PASSWORD` | **yes** | OpenHIM root password (blank in example) | `<openhim-root-pw>` | secret; `chmod 600 .env` |
| `OPENHIM_TRUST_SELF_SIGNED` | no (false) | Trust OpenHIM's self-signed API cert | `true` | `false` once Caddy fronts the API |
| `OPENHIM_CHANNEL_ROLE` | no (`np-fhir-clients`) | Role bound to the `^/fhir` channel `allow` | `np-fhir-clients` | — |
| `HAPI_FHIR_BASE_URL` | **yes** (URL) | HAPI FHIR base | `http://fhir:8080/fhir` | internal |
| `HAPI_TIMEOUT_MS` | no (15000) | axios timeout to HAPI | `15000` | raise for large bundles |
| `JEMPI_BASE_URL` | **yes** (URL) | JeMPI API base | `http://202.51.71.81:50000/JeMPI` or `http://10.8.0.1:50000/JeMPI` | use `:50001` + WireGuard for prod (**not yet wired**) |
| `JEMPI_REGISTER_ROUTE` | **yes** | crRegister route | `/crRegister` | — |
| `JEMPI_FIND_ROUTE` | **yes** | crFind route (present, largely unused) | `/crFind` | — |
| `JEMPI_CANDIDATES_ROUTE` | no (`/crCandidates`) | Resolve golden UID on a deterministic dup | `/crCandidates` | — |
| `JEMPI_GOLDEN_GET_ROUTE` | **yes** | expandedGoldenRecord route | `/expandedGoldenRecord` | — |
| `JEMPI_TIMEOUT_MS` | no (10000) | axios timeout to JeMPI | `10000` | — |
| `JEMPI_CANDIDATE_THRESHOLD` | no (0.9, 0–1) | Min score to link synchronously in `crRegister` | `0.9` | — |
| `JEMPI_DEFAULT_FACILITY` | no (`UNKNOWN`) | Fallback facility when no clientID / registry entry | `UNKNOWN` | set to a real "unknown" code |
| `FACILITY_REGISTRY_JSON` | no (`{}`) | Map OpenHIM clientID → NHFR code (legacy clients whose clientID is not an NHFR code) | `{"a1b2-...":"3130400221"}` | only for the `onboard-hospital` step-4 fallback |

---

## 4. `fhir-intake-mediator/.env`

Source: `fhir-intake-mediator/src/config.js`, `.env.example`.

| Name | Req | Purpose | Example |
|---|---|---|---|
| `MEDIATOR_PORT` | no (4003) | listen port | `4003` |
| `MEDIATOR_URN` | **yes** | URN | `urn:mediator:np-fhir-intake` |
| `MEDIATOR_ROUTE_HOST` | no (`fhir-intake-mediator`) | compose service name | `fhir-intake-mediator` |
| `NODE_ENV` | no (`development`) | mode | `production` |
| `OPENHIM_API_URL` | **yes** | Core API | `https://openhim-core:8080` |
| `OPENHIM_USERNAME` / `OPENHIM_PASSWORD` | **yes** | OpenHIM root creds | `root@openhim.org` / `<pw>` |
| `OPENHIM_TRUST_SELF_SIGNED` | no (false) | trust self-signed API cert | `true` |
| `OPENHIM_CHANNEL_ROLE` | no (`np-fhir-intake-clients`) | role for `^/ingest/?$` — set to `np-fhir-clients` to reuse hospital clients | `np-fhir-clients` |
| `FHIR_ORCHESTRATOR_BASE_URL` | **yes** (URL) | the `mediator` service | `http://mediator:4000` |
| `FHIR_ORCHESTRATOR_TIMEOUT_MS` | no (20000) | axios timeout | `20000` |

There is **no facility registry** — identity is the request's
`X-OpenHIM-ClientID` (`fhir-intake-mediator/src/handlers/ingest.js`).

---

## 5. `admin-mediator/.env`

Source: `admin-mediator/src/config.js`, `.env.example`.

| Name | Req | Purpose | Example |
|---|---|---|---|
| `MEDIATOR_PORT` | no (4002) | listen port | `4002` |
| `MEDIATOR_URN` | **yes** | URN | `urn:mediator:patient-admin-review` |
| `MEDIATOR_ROUTE_HOST` | no (`admin-mediator`) | service name | `admin-mediator` |
| `OPENHIM_API_URL` / `USERNAME` / `PASSWORD` | **yes** | OpenHIM root | `https://openhim-core:8080` / `root@openhim.org` / `<pw>` |
| `OPENHIM_TRUST_SELF_SIGNED` | no (`false`) | parsed **by value** (`'true'`/`'1'` only) | `true` |
| `OPENHIM_CHANNEL_ROLE` | no (`np-admin-clients`) | role for `^/admin/.*$` | `np-admin-clients` |
| `HAPI_FHIR_BASE_URL` | **yes** | HAPI base | `http://fhir:8080/fhir` |
| `HAPI_TIMEOUT_MS` | no (15000) | timeout | `15000` |
| `JEMPI_BASE_URL` | **yes** | JeMPI base | `http://202.51.71.81:50000/JeMPI` |
| `JEMPI_TIMEOUT_MS` | no (15000) | timeout | `15000` |
| `REVIEW_DB_HOST` | no (`hapi-db`) | Postgres host for the review queue | `hapi-db` |
| `REVIEW_DB_PORT` | no (5432) | Postgres port | `5432` |
| `REVIEW_DB_USER` | **yes** | Postgres user (reuses HAPI's `admin`) | `admin` |
| `REVIEW_DB_PASSWORD` | **yes** | Postgres password | `admin` |
| `REVIEW_DB_NAME` | no (`admin_review`) | database name (created at boot) | `admin_review` |
| `SCORING_CONFIG_PATH` | no (`/config/config-reference-link-dp.json`) | JeMPI link config for m/u weights (mounted read-only) | `/config/config-reference-link-dp.json` |
| `REVIEW_LOW_THRESHOLD` | no (0.65) | Score ≥ this → queued for review | `0.65` |
| `REVIEW_HIGH_THRESHOLD` | no (0.75) | Score ≥ this → band label `likely` (nothing auto-merges) | `0.75` |
| `PLACEHOLDER_PHONES` | no (`9800000000`) | CSV of phone values treated as blank when scoring | `9800000000,0000000000,9999999999` |
| `EXACT_MATCH_FIELDS` | no (`dob,national_id,phone_number`) | Fields compared with exact equality, not Jaro-Winkler | `dob,national_id,phone_number` |
| `DISCRIMINATING_FIELDS` | no (`dob,national_id,phone_number`) | A pair must agree on ≥1 of these to be queued | `dob,national_id,phone_number` |
| `MERGE_REFERENCING_TYPES` | no (`Encounter,Observation,DocumentReference`) | Resource types repointed on merge | `Encounter,Observation,DocumentReference,Condition,Procedure` |
| `SCAN_ON_BOOT` | no (`false`) | Run a duplicate scan at startup | `false` |
| `SCAN_PAGE_SIZE` | no (50) | Golden records per expandedGoldenRecords page | `50` |

Boot fails if `REVIEW_LOW_THRESHOLD > REVIEW_HIGH_THRESHOLD`.

---

## 6. `patient-portal-mediator/.env`

Source: `patient-portal-mediator/src/config.js`, `.env.example`.

| Name | Req | Purpose | Example |
|---|---|---|---|
| `MEDIATOR_PORT` | no (4001) | listen port | `4001` |
| `MEDIATOR_URN` | **yes** | URN | `urn:mediator:patient-portal` |
| `MEDIATOR_ROUTE_HOST` | no (`patient-portal-mediator`) | service name | `patient-portal-mediator` |
| `OPENHIM_API_URL` / `USERNAME` / `PASSWORD` | **yes** | OpenHIM root | as above |
| `OPENHIM_TRUST_SELF_SIGNED` | no (false) | trust self-signed API cert | `true` |
| `OPENHIM_PORTAL_CHANNEL_ROLE` | no (`patient-portal-clients`) | role for `^/patient-portal/.*$` | `patient-portal-clients` |
| `HAPI_FHIR_BASE_URL` | **yes** | HAPI base (read directly) | `http://fhir:8080/fhir` |
| `HAPI_TIMEOUT_MS` | no (15000) | timeout | `15000` |
| `PORTAL_PATIENT_JWKS_URL` | one of these two **required** | Prod: verify Keycloak RS256 patient tokens via JWKS | `https://keycloak.<domain>/realms/openhie/protocol/openid-connect/certs` |
| `PORTAL_PATIENT_SHARED_SECRET` | one of these two | Dev: HS256 verify with the BFF's `SESSION_JWT_SECRET` (must match exactly) | `<same-as-bff-SESSION_JWT_SECRET>` |
| `PORTAL_PATIENT_TOKEN_ISSUER` | no | Expected `iss` on the patient token | `nepal-patient-portal` |
| `PORTAL_GID_CLAIM` | no (`gid`) | Claim carrying the JeMPI golden UID | `gid` |

`.env.example` ships `PORTAL_PATIENT_SHARED_SECRET=change-me-same-as-bff-SESSION_JWT_SECRET`
— **placeholder, must be replaced.**

---

## 7. `hapi-config/application.yaml`

| Key | Value | Meaning |
|---|---|---|
| `server.port` | `8080` | container port |
| `spring.datasource.url` | `jdbc:postgresql://hapi-db:5432/hapi` | HAPI DB |
| `spring.datasource.username` / `password` | `admin` / `admin` | HAPI DB creds — **change for prod** |
| `spring.datasource.hikari.maximum-pool-size` | `10` | JDBC pool |
| `hapi.fhir.default_encoding` | `json` | — |
| `hapi.fhir.server_id_strategy` | `uuid` | server-assigned resource ids are UUIDs |
| `hapi.fhir.client_id_strategy` | `ANY` | **allows client-assigned ids** incl. purely numeric — required for the conditional-update pattern |
| `hapi.fhir.implementationguides.np_core` | `np.core` `0.1.0` from `file:/app/config/np.core-0.1.0.tgz` | loads NP Core profiles/valuesets/naming systems |
| `hapi.fhir.validation` | **commented out** | Profile validation is OFF (mediators do not yet emit fully NP-Core-conformant resources) |
| `hapi.fhir.subscription.resthook_enabled` | `true` | REST-hook subscriptions enabled |
| `hapi.fhir.tester` | `home` → `http://fhir:8080/fhir` | the Tester UI |

---

## 8. `jempi-config/config-reference-link-dp.json` (applied on the JeMPI host)

Not consumed by this compose stack directly — but **read read-only by
`admin-mediator`** for its m/u scoring weights (mounted at `/config`).

| Aspect | Value (per `jempi-config/README.md`) |
|---|---|
| Deterministic rules | `eq(national_id)` **or** `eq(given_name)+eq(family_name)+eq(dob)+eq(phone_number)+eq(gender)` |
| Probabilistic blocking | name+name, name+dob, family+dob, phone, national_id |
| `dob` index | added `@index(exact,trigram)` on golden + interaction (schema change — needs Dgraph schema regen) |
| Scoring fields | all `demographicFields` with `linkMetaData` (`m`, `u`, `comparisonLevels`) |
| Linker threshold (env, **not** in this file) | `LINKER_MATCH_THRESHOLD=0.75`, `LINKER_MATCH_THRESHOLD_MARGIN=0.10` on the linker service |

---

## 9. Identifier system URIs (code constants)

Source: `mediator/src/fhir/identifiers.js`, `fhir-intake-mediator/src/mappers/cdrsEncounter.js`,
`keycloak/create-org.sh`.

| Constant | URI |
|---|---|
| `NEPAL_HEALTH_ID` | `http://mohp.gov.np/fhir/NamingSystem/nepal-health-id` |
| `JEMPI_GOLDEN_UID` | `http://mohp.gov.np/fhir/NamingSystem/jempi-golden-uid` |
| `NATIONAL_ID` | `http://mohp.gov.np/fhir/NamingSystem/national-id` |
| `INSURANCE_NUMBER` (BIMA) | `http://mohp.gov.np/fhir/NamingSystem/bima-insurance-number` |
| `JEMPI_INTERACTION_UID` | `http://mohp.gov.np/fhir/NamingSystem/jempi-interaction-uid` |
| `SOURCE_FACILITY` | `http://mohp.gov.np/fhir/NamingSystem/source-facility` |
| `ENCOUNTER_NUMBER` | `http://mohp.gov.np/fhir/NamingSystem/encounter-number` |
| `REGISTRATION_NUMBER` | `http://mohp.gov.np/fhir/NamingSystem/registration-number` |
| `HOSPITAL_MRN` | `http://mohp.gov.np/fhir/NamingSystem/hospital-mrn` |
| NHFR (facility) | `http://mohp.gov.np/fhir/NamingSystem/nhfr` (NP Core canonical: `https://nhfr.mohp.gov.np`) |
| Practitioner councils | `.../nepal-medical-council`, `.../nepal-nursing-council`, `.../nepal-ayurveda-medical-council`, `.../nepal-health-professional-council`, `.../nepal-pharmacy-council` |

The Practitioner council system URLs are marked in
`FHIR_MEDIATOR_IMPLEMENTATION.md` §0.4 as **placeholders pending the exact
np-core IG URLs** — **Requires confirmation**.

---

## 10. Feature flags / toggles

| Toggle | Where | Effect |
|---|---|---|
| Compose profile `vps` / `vps-ip` / none | `docker compose --profile ...` | Starts Caddy / caddy-ip / neither |
| `SCAN_ON_BOOT` | `admin-mediator/.env` | Run duplicate scan at startup |
| `hapi.fhir.validation` | `hapi-config/application.yaml` | NP Core profile validation (currently off) |
| `--import-realm` | `keycloak` command in compose | Auto-create realm from `realm-export.json` if missing |
| `NODE_ENV` | each mediator `.env` | log verbosity + pretty printing |
