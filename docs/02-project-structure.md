# 02 — Project Structure & Component Inventory

## 1. Directory tree (relevant paths only)

```
openhie/
├── docker-compose.yml              # the whole stack (name: openhim)
├── Caddyfile                       # VPS reverse proxy, subdomains of $DOMAIN (profile: vps)
├── Caddyfile.ip                    # VPS raw-IP test proxy, Keycloak only (profile: vps-ip)
├── README.md                       # quick start (older; Basic-auth flow)
├── DEMO.md                         # cold-start demo runbook (Keycloak→OpenHIM→mediator→JeMPI→HAPI)
├── SETUP-WINDOWS.md                # Windows (PowerShell) bring-up + VPS/Caddy
├── FHIR_MEDIATOR_IMPLEMENTATION.md # design + phase plan for the write mediator
│
├── openhim-config/
│   └── realm-public.pem            # gitignored; Keycloak realm public key, mounted into openhim-core
│
├── hapi-config/
│   ├── application.yaml            # HAPI Spring config (datasource, id strategy, IG)
│   └── np.core-0.1.0.tgz           # NP Core FHIR ImplementationGuide package (binary)
│
├── jempi-config/
│   ├── README.md                  # what to change on the JeMPI host + how to deploy it
│   └── config-reference-link-dp.json  # JeMPI linker config (m/u weights, rules) — source of truth
│
├── keycloak/
│   ├── SETUP.md                    # Linux/single-host bring-up (canonical)
│   ├── SETUP-windows.md            # short Windows notes (see also top-level SETUP-WINDOWS.md)
│   ├── README.md                   # keycloak service notes
│   ├── realm-export.json           # auto-imported on boot (--import-realm): realm + demo-client/demo
│   ├── setup.sh / setup.ps1        # create realm openhie + demo-client + demo user
│   ├── extract-realm-pubkey.sh/.ps1# write openhim-config/realm-public.pem from the running realm
│   ├── create-org.sh / .ps1        # conditional-update an Organization keyed on NHFR identifier
│   ├── create-jwt-client.sh / .ps1 # RSA keypair + Keycloak private_key_jwt client
│   ├── onboard-hospital.sh / .ps1  # one command: Org + keypair + client + sub-mapper + OpenHIM Client
│   ├── get-jwt-client-token.sh/.ps1# build client_assertion, do client_credentials grant
│   ├── deploy-vps.sh               # VPS bootstrap: install deps, clone, seed .env, print manual steps
│   ├── token-server.mjs            # local :4099 helper so Postman never signs a JWT itself
│   ├── _common.ps1                 # shared PowerShell helpers (dot-sourced)
│   └── keys/                       # gitignored; <client>.key.pem / .pub.pem per hospital
│
├── mediator/                       # FHIR MPI Orchestrator — urn:mediator:fhir-mpi-orchestrator
│   ├── Dockerfile  package.json  .env.example
│   ├── src/
│   │   ├── index.js               # Express app + routes + startup
│   │   ├── config.js              # zod env schema + FACILITY_REGISTRY_JSON
│   │   ├── openhim.js             # registerMediator + syncChannels (upsert on every boot)
│   │   ├── providers/jempiProvider.js   # crRegister / crCandidates / expandedGoldenRecord + FHIR→JeMPI mapping
│   │   ├── handlers/             # patient, bundle, encounter, observation, organization, practitioner, documentReference, search
│   │   ├── fhir/
│   │   │   ├── healthId.js        # Nepal Health ID: random base + Damm check digit
│   │   │   ├── patientIdentity.js # resolvePatientIdentity(): mint/reuse Health ID, stamp identifiers, read-merge
│   │   │   ├── identifiers.js     # SYS.* identifier system URIs + helpers
│   │   │   ├── provenance.js      # meta.tag stamping (jempi-interaction-uid, source-facility)
│   │   │   └── hapiClient.js      # axios wrapper: postResource, conditionalUpdate, searchByIdentifier, postBundle
│   │   └── lib/                   # orchestration.js (OpenHIM envelope), logger.js
│   └── scripts/
│       ├── create-hip-client.js   # register a Keycloak sub as an OpenHIM Client (role np-fhir-clients)
│       ├── test-jempi.js  e2e.sh  test-handler.sh  sample-bundle.json
│
├── fhir-intake-mediator/           # urn:mediator:np-fhir-intake — POST /ingest
│   ├── src/app.js  src/config.js (parseConfig(env))  src/openhim.js (factory)
│   ├── src/handlers/ingest.js
│   ├── src/mappers/cdrsEncounter.js       # raw CDRS row → 2-entry transaction Bundle
│   ├── src/validators/                    # cdrsEncounter.js (zod), contentType.js, fhirInput.js
│   ├── src/clients/fhirOrchestrator.js    # calls mediator:4000, unwraps OpenHIM envelope
│   └── test/*.test.js                     # unit tests (node --test), no network
│
├── admin-mediator/                 # urn:mediator:patient-admin-review — /admin/review/*
│   ├── src/index.js (migrate() then register)  src/config.js
│   ├── src/services/scanner.js     # sweep golden records, score pairs, enqueue
│   ├── src/services/mergeService.js# JeMPI /relink then HAPI reconcile
│   ├── src/lib/scoring.js          # Fellegi-Sunter from jempi-config m/u weights
│   ├── src/lib/jaroWinkler.js
│   ├── src/providers/jempiProvider.js  # gidsAll, expandedGoldenRecord(s), customSearch/golden, relink, goldenRecordAuditTrail
│   ├── src/db/pool.js              # creates admin_review DB at boot + review_tasks schema
│   ├── src/db/reviewRepo.js        # review_tasks CRUD (upsert, claim, resolve, purge)
│   ├── src/handlers/review.js      # list / detail / scan / merge / dismiss / audit
│   └── scripts/create-admin-client.js
│
└── patient-portal-mediator/        # urn:mediator:patient-portal — GET /patient-portal/*
    ├── src/index.js  src/config.js
    ├── src/handlers/patientPortal.js  # /resolve (system-authed) + /summary (patient-scoped)
    ├── src/lib/patientToken.js        # verify forwarded X-Patient-Token (RS256 JWKS or HS256 dev)
    ├── src/middleware/patientContext.js
    └── scripts/create-portal-client.js
```

`.gitignore`: `node_modules`, `package-lock.json`, `.env`, `*.pem`, `*.db`,
`keycloak/keys/`, `docs`. **Note:** `docs/` itself is gitignored — this
documentation set is a local working artifact unless `.gitignore` is amended.

## 2. Component inventory

### mediator (FHIR MPI Orchestrator)

| Field | Value |
|---|---|
| Purpose | Resolve Patient identity via JeMPI, mint/reuse Nepal Health ID, upsert to HAPI; pass other resources through with light enrichment |
| Tech | Node 20 (alpine), Express 4, axios, zod, pino, `openhim-mediator-utils` |
| Source dir | `mediator/` |
| Config files | `mediator/.env` (from `.env.example`) |
| Key env vars | `MEDIATOR_PORT=4000`, `MEDIATOR_URN`, `MEDIATOR_ROUTE_HOST=mediator`, `OPENHIM_API_URL`, `OPENHIM_PASSWORD`, `OPENHIM_CHANNEL_ROLE=np-fhir-clients`, `HAPI_FHIR_BASE_URL`, `JEMPI_BASE_URL`, `JEMPI_*_ROUTE`, `JEMPI_CANDIDATE_THRESHOLD=0.9`, `JEMPI_DEFAULT_FACILITY`, `FACILITY_REGISTRY_JSON` |
| Ports | Container `4000`; **no host port** |
| DB deps | none directly (writes via HAPI) |
| External deps | OpenHIM Core, HAPI FHIR, JeMPI |
| Channel | `NP FHIR Orchestrator` — `^/fhir(/.*)?$` — GET/POST/PUT/DELETE — role `np-fhir-clients` |
| Startup | compose: `sh -c "npm install && npm run dev"` (`node --watch src/index.js`) |
| Restart | `docker compose up -d --force-recreate mediator` (reloads `.env`); `restart` does **not** |
| Logs | `docker compose logs -f mediator` (pino, pretty in dev) |
| Setup scripts | `scripts/create-hip-client.js` |

### fhir-intake-mediator

| Field | Value |
|---|---|
| Purpose | `POST /ingest`: convert one raw CDRS encounter row to a Patient+Encounter transaction Bundle and forward to the orchestrator; pass supported FHIR JSON through unmutated |
| Tech | Node 20, Express 4, axios, zod, pino; unit tests via `node --test` |
| Source dir | `fhir-intake-mediator/` |
| Config | `fhir-intake-mediator/.env` |
| Key env vars | `MEDIATOR_PORT=4003`, `MEDIATOR_URN=urn:mediator:np-fhir-intake`, `OPENHIM_CHANNEL_ROLE=np-fhir-intake-clients`, `FHIR_ORCHESTRATOR_BASE_URL=http://mediator:4000`, `FHIR_ORCHESTRATOR_TIMEOUT_MS` |
| Ports | Container `4003`; no host port |
| Channel | `NP FHIR Intake` — `^/ingest/?$` — POST only — role `np-fhir-intake-clients` |
| External deps | OpenHIM Core, `mediator` (orchestrator) |

### admin-mediator (Admin Review)

| Field | Value |
|---|---|
| Purpose | Find near-miss duplicate patients JeMPI never flagged; resolve a pair by merging it in **both** JeMPI and HAPI |
| Tech | Node 20, Express 4, axios, `pg`, zod, pino |
| Source dir | `admin-mediator/` |
| Config | `admin-mediator/.env`; scoring reads `jempi-config/config-reference-link-dp.json` mounted read-only at `/config` |
| Key env vars | `MEDIATOR_PORT=4002`, `OPENHIM_CHANNEL_ROLE=np-admin-clients`, `HAPI_FHIR_BASE_URL`, `JEMPI_BASE_URL`, `REVIEW_DB_*` (host `hapi-db`, db `admin_review`), `SCORING_CONFIG_PATH=/config/config-reference-link-dp.json`, `REVIEW_LOW_THRESHOLD=0.65`, `REVIEW_HIGH_THRESHOLD=0.75`, `PLACEHOLDER_PHONES`, `EXACT_MATCH_FIELDS`, `DISCRIMINATING_FIELDS`, `MERGE_REFERENCING_TYPES`, `SCAN_ON_BOOT=false`, `SCAN_PAGE_SIZE=50` |
| Ports | Container `4002`; no host port |
| DB deps | Postgres database `admin_review` on the `hapi-db` container (created at boot by `src/db/pool.js`) |
| Channel | `NP Patient Admin Review` — `^/admin/.*$` — GET/POST — role `np-admin-clients` |
| Startup | `migrate()` (ensure DB + `review_tasks` schema) then register |
| Setup scripts | `scripts/create-admin-client.js` |

### patient-portal-mediator

| Field | Value |
|---|---|
| Purpose | Read-only patient-scoped aggregate over HAPI for a patient portal BFF |
| Tech | Node 20, Express 4, axios, `jose`, zod, pino |
| Source dir | `patient-portal-mediator/` |
| Config | `patient-portal-mediator/.env` |
| Key env vars | `MEDIATOR_PORT=4001`, `MEDIATOR_URN=urn:mediator:patient-portal`, `OPENHIM_PORTAL_CHANNEL_ROLE=patient-portal-clients`, `HAPI_FHIR_BASE_URL`, `PORTAL_PATIENT_JWKS_URL` **or** `PORTAL_PATIENT_SHARED_SECRET`, `PORTAL_PATIENT_TOKEN_ISSUER`, `PORTAL_GID_CLAIM=gid` |
| Ports | Container `4001`; no host port |
| Channel | `NP Patient Portal` — `^/patient-portal/.*$` — GET only — role `patient-portal-clients` |
| Setup scripts | `scripts/create-portal-client.js` |

### Infrastructure services

| Service | Image | Port(s) | Volume | Config |
|---|---|---|---|---|
| openhim-core | `jembi/openhim-core:latest` | `8080`, `5000`, `127.0.0.1:5001` | — | env in `docker-compose.yml`; entrypoint injects `authentication_jwt_secretOrPublicKey` from mounted `openhim-config/realm-public.pem` |
| openhim-console | `organsushi/medisha-him:latest` | `9000:80` | — | env (VPS only, §10e of `SETUP-WINDOWS.md`) |
| mongo-db | `mongo:4.0` | none | `mongo-data` | — |
| fhir (HAPI) | `hapiproject/hapi:latest` | `127.0.0.1:8081:8080` | mounts `hapi-config/application.yaml`, `np.core-0.1.0.tgz` | `hapi-config/application.yaml` |
| hapi-db | `postgres:16-alpine` | none | `hapi-db-data` | `POSTGRES_DB=hapi`, `POSTGRES_USER=admin`, `POSTGRES_PASSWORD=admin` |
| keycloak | `quay.io/keycloak/keycloak:26.7.2` | `127.0.0.1:8083:8080` | `keycloak-data` | `start-dev --import-realm`; realm from `keycloak/realm-export.json` |
| caddy | `caddy:2-alpine` | `80`, `443` | `caddy-data`, `caddy-config` | `Caddyfile`, needs `DOMAIN` in root `.env`; profile `vps` |
| caddy-ip | `caddy:2-alpine` | `80` | `caddy-data`, `caddy-config` | `Caddyfile.ip`, needs `VPS_IP`; profile `vps-ip` |

## 3. Named Docker volumes

`mongo-data`, `hapi-db-data`, `keycloak-data`, `caddy-data`, `caddy-config`.
The `admin_review` database lives inside the existing `hapi-db-data` volume.
