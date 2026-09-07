# 14 — System Architecture

Two views: **logical architecture** (components + protocols) and **deployment
architecture** (containers, networks, ports). Both are derived from
`docker-compose.yml` and the mediator source.

---

## 1. Logical architecture

```mermaid
flowchart TB
    subgraph clients["Client systems"]
      EMR["Hospital EMR"]
      DUMP["CDRS dump script<br/>(FHIR_mediator/ — not in this repo)"]
      BFF_A["Admin portal BFF<br/>(admin_portal — not in this repo)"]
      BFF_P["Patient portal BFF<br/>(not in this repo)"]
    end

    KC["Keycloak<br/>realm openhie<br/>RS256 JWT issuer"]

    subgraph him_boundary["Interoperability layer (trust boundary)"]
      HIM["OpenHIM Core<br/>JWT verify (offline, realm-public.pem)<br/>sub→Client, channel routing,<br/>transaction log"]
      MONGO["MongoDB<br/>clients / channels / transactions"]
      HIM --- MONGO
    end

    subgraph mediators["Mediators (Node/Express, no host ports)"]
      MED["mediator :4000<br/>/fhir — Patient→JeMPI→HAPI"]
      INTAKE["fhir-intake-mediator :4003<br/>/ingest — CDRS→Bundle"]
      ADMIN["admin-mediator :4002<br/>/admin — dup review + merge"]
      PORTAL["patient-portal-mediator :4001<br/>/patient-portal — read-only"]
      RDB[("admin_review<br/>Postgres")]
      ADMIN --- RDB
    end

    JEMPI["JeMPI (external VPS)<br/>golden records / interactions<br/>:50000 open / :50001 Keycloak"]

    subgraph clinical["Clinical store"]
      HAPI["HAPI FHIR R4<br/>:8080 (host 127.0.0.1:8081)"]
      PGDB[("PostgreSQL 16<br/>hapi")]
      HAPI --- PGDB
    end

    CADDY["Caddy (VPS only)<br/>TLS termination :443"]

    EMR -->|"1. client_credentials + private_key_jwt"| KC
    EMR -->|"2. Bearer JWT: POST /fhir/*"| CADDY
    DUMP -->|"POST /ingest"| CADDY
    BFF_A -->|"Basic: /admin/review/*"| CADDY
    BFF_P -->|"Basic + X-Patient-Token: /patient-portal/*"| CADDY
    CADDY --> HIM
    HIM -.->|"verify sig vs"| KC
    HIM -->|"X-OpenHIM-ClientID"| MED
    HIM --> INTAKE
    HIM --> ADMIN
    HIM --> PORTAL
    INTAKE -->|"HTTP :4000"| MED
    MED -->|"crRegister / crCandidates"| JEMPI
    ADMIN -->|"gidsAll / customSearch / relink"| JEMPI
    MED -->|"PUT/GET FHIR"| HAPI
    ADMIN -->|"reconcile FHIR"| HAPI
    PORTAL -->|"GET FHIR"| HAPI
```

### Boundaries

| Boundary | Enforced by | Notes |
|---|---|---|
| Internet ↔ stack | Caddy (VPS) + host firewall | Only `80`/`443` public in `vps` mode; `5000/8080/9000` must be closed at the firewall (`SETUP-WINDOWS.md` §10g) |
| Client ↔ mediator | **OpenHIM only** | Mediators have no auth of their own; they trust `X-OpenHIM-ClientID` and the channel/role check. No mediator publishes a host port. |
| Auth verification | OpenHIM ↔ `realm-public.pem` | Offline RS256 verify; no request-time call to Keycloak |
| Facility identity | OpenHIM-set `X-OpenHIM-ClientID` | Not forgeable by the caller; = the NHFR code |
| Patient scoping (portal) | `patient-portal-mediator` `patientContext` | Verifies the forwarded `X-Patient-Token` (RS256 JWKS or HS256 dev) and pins the request to one golden UID |
| Identity plane ↔ clinical plane | mediator orchestration | JeMPI resolves *who*; HAPI stores *what*. Reads never touch JeMPI. |

### Protocols & ports (logical)

| Link | Protocol | Port |
|---|---|---|
| EMR → Keycloak | HTTPS (VPS) / HTTP (local) | 443 / 8083 |
| EMR → OpenHIM tx | HTTPS | 443 (Caddy→5001) / 5000 (self-signed) |
| OpenHIM → mediator | HTTP | 4000/4001/4002/4003 (internal) |
| mediator → JeMPI | HTTP | 50000 (WireGuard `10.8.0.1` or public `202.51.71.81`) |
| mediator → HAPI | HTTP | 8080 (internal `fhir:8080`) |
| mediator → OpenHIM API | HTTPS (self-signed) | 8080 |
| admin-mediator → Postgres | TCP | 5432 (internal `hapi-db`) |
| OpenHIM → Mongo | TCP | 27017 (internal) |

---

## 2. Deployment architecture

```mermaid
flowchart TB
    subgraph host["VPS host (Ubuntu/Debian) — Docker Compose project 'openhim'"]
      subgraph net["Docker network: openhim (bridge)"]
        CADDY["caddy / caddy-ip<br/>:80 :443 (host)"]
        HIM["openhim-core<br/>:8080 :5000 (host)<br/>127.0.0.1:5001"]
        CONSOLE["openhim-console<br/>:9000 (host)"]
        MONGO["mongo-db<br/>(no host port)"]
        KC["keycloak<br/>127.0.0.1:8083"]
        HAPI["fhir (HAPI)<br/>127.0.0.1:8081"]
        HDB["hapi-db (Postgres 16)<br/>(no host port)"]
        MED["mediator (no host port)"]
        INTAKE["fhir-intake-mediator (no host port)"]
        ADMIN["admin-mediator (no host port)"]
        PORTAL["patient-portal-mediator (no host port)"]
      end
      VOLS[("volumes:<br/>mongo-data, hapi-db-data,<br/>keycloak-data, caddy-data, caddy-config")]
      WG["wg0 (optional)<br/>WireGuard tunnel"]
    end

    JEMPI["JeMPI VPS 202.51.71.81<br/>:50000 / :50001"]
    LE["Let's Encrypt (ACME)"]
    DNS["DNS: keycloak. openhim. api. console.<DOMAIN>"]

    CADDY --> HIM
    CADDY --> KC
    CADDY --> CONSOLE
    HIM --> MONGO
    HAPI --> HDB
    ADMIN --> HDB
    MED --> HAPI
    ADMIN --> HAPI
    PORTAL --> HAPI
    INTAKE --> MED
    MED --> WG --> JEMPI
    MED -. "or public" .-> JEMPI
    CADDY -. ACME .-> LE
    DNS -. A records .-> CADDY
    HIM -. mounts .-> VOLS
    KC -. mounts .-> VOLS
```

### Notes

- **Single host, single Compose project** (`name: openhim`). No orchestrator, no
  replicas. Every service has `restart: unless-stopped`.
- **Bind mounts** (host → container): `openhim-config/realm-public.pem` →
  openhim-core; `hapi-config/application.yaml` + `np.core-0.1.0.tgz` → fhir;
  `keycloak/realm-export.json` → keycloak; `jempi-config/` → admin-mediator
  (read-only `/config`); each mediator's whole source dir → its container (dev
  bind mount, `node --watch`).
- **Dev-mode runtime:** mediators run `npm install && npm run dev` (`node
  --watch`) in the container, not a production build. **Recommended production:**
  `CMD ["npm","start"]` (the Dockerfile default) with no source bind mount and
  `NODE_ENV=production`.
- **Caddy** is profile-gated (`vps` / `vps-ip`); absent in local runs.

---

## 3. Written explanation

A client obtains an RS256 JWT from Keycloak (hospitals via `private_key_jwt`
client-credentials; the demo user via password grant; BFFs via Basic auth
directly to OpenHIM). It sends the JWT as `Authorization: Bearer` on every
request to OpenHIM Core's transaction port. OpenHIM verifies the signature
against `realm-public.pem` (extracted from the Keycloak realm — no live call),
checks `iss`/`aud`, maps the token `sub` to a registered OpenHIM **Client**,
matches the URL against a **channel**, checks the Client's role against the
channel's `allow` list, and forwards to the channel's route — a mediator on the
internal Docker network — injecting `X-OpenHIM-ClientID`.

Each mediator owns one URL space:

- `mediator` (`/fhir`): for a Patient write it resolves identity through JeMPI
  (mint/reuse the Damm-checked Nepal Health ID, get the golden UID), stamps
  identifiers + provenance, read-merges any existing HAPI record, and does an
  idempotent conditional `PUT` to HAPI. Other resources pass through with light
  enrichment (conditional-reference resolution, Practitioner identifier dedup,
  DocumentReference Binary upload). GET searches are forwarded to HAPI unchanged.
- `fhir-intake-mediator` (`/ingest`): converts one raw CDRS encounter row to a
  Patient+Encounter transaction Bundle (resolving the facility Organization by
  the trusted `X-OpenHIM-ClientID` NHFR code), or passes supported FHIR JSON
  through; then forwards to `mediator:4000` and merges the downstream
  orchestrations into one OpenHIM transaction.
- `admin-mediator` (`/admin`): scans JeMPI golden records for near-miss
  duplicates JeMPI never flagged, scores them with Fellegi-Sunter weights read
  from the deployed JeMPI link config, queues them in its own Postgres DB, and —
  on an admin decision — merges a pair in JeMPI (`/relink`) then reconciles HAPI
  (repoint clinical records, retire the loser).
- `patient-portal-mediator` (`/patient-portal`): read-only. After OpenHIM
  authenticates the portal BFF (system client), it independently verifies the
  forwarded per-patient `X-Patient-Token`, pins the request to that patient's
  golden UID, fans out across every linked HAPI Patient, and returns a merged,
  id-free summary.

Every mediator reply is an OpenHIM response envelope
(`application/json+openhim`), so OpenHIM logs every downstream call as an
orchestration and returns only the inner body to the client.
