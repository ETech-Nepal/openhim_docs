# 19 — Security

Two strictly separated categories:

- **Current implementation** — controls the code / compose file enforces today.
- **Recommended production hardening** — not in place; do not represent as
  existing.

---

## 1. Current implementation

### 1.1 Authentication

| Caller | Mechanism | Verified by |
|---|---|---|
| Hospital EMR / CDRS | Keycloak `private_key_jwt` (client-credentials), RS256 JWT as `Bearer` | OpenHIM Core, **offline** against `openhim-config/realm-public.pem`; checks `iss` (`authentication_jwt_issuer`), `aud` (`account`), `alg` (`RS256`) |
| Demo user | Keycloak password grant on `demo-client` | same |
| Admin portal BFF | OpenHIM Basic auth, client `admin-portal`, `bcrypt` password hash | OpenHIM Core |
| Patient portal BFF | OpenHIM Basic auth, client `patient-portal` | OpenHIM Core |
| Individual patient | `X-Patient-Token` forwarded by the BFF | `patient-portal-mediator` independently (`jose` — RS256 via JWKS, or HS256 via shared secret in dev) |

Mediators themselves have **no auth** — they trust OpenHIM's channel + role
check. This is why **no mediator publishes a host port** (`docker-compose.yml`
per-service comments).

### 1.2 Authorization

- OpenHIM **channels** gate by role: `np-fhir-clients` (`/fhir`, `/ingest`),
  `np-admin-clients` (`/admin`), `patient-portal-clients` (`/patient-portal`).
- The `/patient-portal` channel is **GET-only** — a portal credential can never
  write FHIR or reach the `/fhir` channel.
- The patient-portal mediator pins every `/summary` request to exactly one
  golden UID from the verified `X-Patient-Token` — a correctly authenticated
  portal can still only read the patient who logged in
  (`patient-portal-mediator/src/middleware/patientContext.js`).

### 1.3 Facility identity / anti-spoofing

`X-OpenHIM-ClientID` is set by OpenHIM after auth and stripped from any inbound
copy — not forgeable. It is the facility's NHFR code. The write mediator stamps
`sourceId.facility` (JeMPI) and the `source-facility` `meta.tag` from **who
authenticated**, never from the payload's `managingOrganization`
(`mediator/src/providers/jempiProvider.js` `resolveFacility()`; `DEMO.md` §8).
`fhir-intake-mediator` likewise forwards only the trusted clientID and ignores
inbound `X-NHFR-ID` / `organization_id`.

### 1.4 Network isolation

- `hapi-db` (5432), `mongo-db` (27017), every mediator port: **not published**.
- `keycloak` (8083), `openhim-core:5001`, `fhir` (8081): bound to
  `127.0.0.1` only.
- HAPI has **no auth of its own** — its safety is entirely the network isolation
  + the loopback bind. The Tester UI is unauthenticated read/write
  (`docker-compose.yml` comment: "REVERT after the demo").

### 1.5 Transport

- VPS `vps` profile: Caddy terminates real Let's Encrypt TLS on `:443`.
- OpenHIM `:5000` / `:8080`: container **self-signed** certs (clients use `-k`).
- JeMPI `:50000`: **plain HTTP, no auth** — WireGuard provides transport
  security in Option B; Option A crosses the internet in clear (test data only).

### 1.6 Secrets handling in the repo

- `.env`, `*.pem`, `keycloak/keys/`, `*.db` are gitignored.
- `openhim-config/realm-public.pem` is a **public** key — safe to expose.
- Hospital **private** keys land in `keycloak/keys/<nhfr>.key.pem`; the docs say
  to hand off and delete the local copy (`keycloak/SETUP.md` §6).
- IRREVERSIBLE merges (`admin-mediator`) are routed through OpenHIM specifically
  so every merge is in the transaction log (`admin-mediator/src/openhim.js`
  comment).

### 1.7 Input validation

- `fhir-intake-mediator`: strict zod schema on the raw CDRS row
  (`src/validators/cdrsEncounter.js`) — required fields, `sex` enum, real
  calendar dates, `imis_id` 9-digit non-zero, `phone_number` 10-digit; sentinel
  strings (`""`, `"None"`) rejected. Content-Type strictly classified
  (`src/validators/contentType.js`). Unsupported FHIR resource / Bundle type →
  `400`.
- `mediator`: DocumentReference `contentType` allowlist regex; resource-type
  allowlist on GET.
- `admin-mediator`: all SQL is parameterised (`reviewRepo.js`); the one
  non-parameterised identifier (`CREATE DATABASE`) comes from validated config.
- Health ID: Damm check digit rejects typos client-side without a DB call.

---

## 2. Shipped default credentials — CHANGE THESE

| Credential | Default | File | Exposure |
|---|---|---|---|
| OpenHIM root | `root@openhim.org` / `openhim-password` | first boot | Console + Core API; public via `console.`/`api.<DOMAIN>` in `vps` mode |
| Keycloak bootstrap admin | `admin` / `admin` | `docker-compose.yml` `KC_BOOTSTRAP_ADMIN_*` | admin console; public via `keycloak.<DOMAIN>` in `vps` mode |
| HAPI Postgres | `admin` / `admin` | `docker-compose.yml`, `hapi-config/application.yaml` | internal only, but shared with `admin_review` |
| Keycloak demo user | `demo` / `demo123` | `setup.sh` / `realm-export.json` | password-grant token |
| Portal shared secret | `change-me-same-as-bff-SESSION_JWT_SECRET` | `patient-portal-mediator/.env.example` | patient-token forgery if left as-is |
| `admin-mediator/.env.example` | `OPENHIM_PASSWORD=admin` (non-blank!) | `.env.example` | must be overwritten with the real root pw |

`SETUP-WINDOWS.md` §10c: change `KC_BOOTSTRAP_ADMIN_PASSWORD` and the OpenHIM
root password **before the first public start** in `vps` mode.

---

## 3. Recommended production hardening (NOT implemented)

| Area | Recommendation |
|---|---|
| Keycloak store | Run `KC_DB: postgres`, drop `--import-realm` / `start-dev` — H2 + `start-dev` is testing-grade; `down` wipes it (`SETUP-WINDOWS.md` §10j) |
| OpenHIM TLS | Replace the self-signed transaction/API certs; set `OPENHIM_TRUST_SELF_SIGNED=false` in every mediator once Caddy fronts the API |
| JeMPI transport | Move to the Keycloak-protected `:50001` endpoint (`FHIR_MEDIATOR_IMPLEMENTATION.md` §9); keep WireGuard, restrict `:50000` to the OpenHIM host IP on the JeMPI firewall |
| HAPI | Put HAPI behind OpenHIM/auth or keep it strictly loopback + firewalled; disable / lock down the Tester UI (`ports` comment already flags this); consider turning on NP Core validation once mediators emit conformant resources |
| DB credentials | Unique strong passwords for `hapi-db` and `mongo-db`; separate DB user for `admin_review` with least privilege (currently reuses HAPI's `admin` superuser) |
| Mediator runtime | `NODE_ENV=production`, `CMD npm start` (no `node --watch`, no source bind mount) |
| RNG for Health ID | `crypto.randomInt` instead of `Math.random()` (`healthId.js`) if unpredictability matters |
| Secrets at rest | `chmod 600` on all `*/.env` (docs 04/05 already do); consider a secrets manager / Docker secrets |
| Rate limiting / WAF | none today — add at Caddy or in front |
| Audit of admin merges | already in the OpenHIM tx log; consider retention + off-box shipping |
| Firewall | The `ufw` rules in doc 05 are the load-bearing control for `5000/8080/9000` in `vps` mode — verify them explicitly after every deploy |
| SSH | key-only, no root login (doc 04 §8) |
| Backups | encrypted, off-box (doc 21) |

---

## 4. Trust-boundary summary

```mermaid
flowchart LR
    subgraph untrusted["Untrusted"]
      C["clients / internet"]
    end
    subgraph edge["Edge (VPS)"]
      CADDY["Caddy TLS + ufw"]
    end
    subgraph authz["Auth boundary"]
      HIM["OpenHIM: JWT verify, sub→Client, role/channel, X-OpenHIM-ClientID"]
    end
    subgraph internal["Internal Docker network 'openhim' (no host ports)"]
      MEDS["mediators (trust OpenHIM only)"]
      HAPI["HAPI (no auth, loopback+isolation)"]
      DBS["Postgres / Mongo (no host ports)"]
    end
    subgraph external["External, HTTP (WireGuard or public)"]
      JEMPI["JeMPI :50000"]
    end
    C --> CADDY --> HIM --> MEDS --> HAPI --> DBS
    MEDS --> JEMPI
```
