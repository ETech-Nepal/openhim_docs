# 14. System Architecture

## Architecture Overview

The platform is an OpenHIE-style health information exchange. Hospital systems and the administration portal call a single front door, OpenHIM Core, using FHIR R4 over HTTPS. OpenHIM authenticates every caller, routes the request by channel, and records every request and every downstream call as a transaction. Patient writes go to the identity mediator, which resolves identity in JeMPI, issues the Health ID and writes the Patient. CDRS rows and FHIR Bundles go to the transform mediator, which maps and validates them, sends Patients to the identity mediator and the clinical entries to HAPI. All other FHIR reads and writes go straight to HAPI FHIR, which stores the clinical records, validates them against NP Core 1.0.0, and enforces the access rules itself through a plugin. Keycloak issues client tokens that carry SMART v2 scopes; the client's own token travels with every hop that writes on its behalf, so a client's rights are the same whichever route it uses. JeMPI, deployed as its own Docker Swarm stack, is the Master Patient Index (MPI).

![Component architecture of the platform](diagrams/components.png)

*Component architecture of the platform*

"Component architecture of the platform" shows the components. "Context data flow diagram (DFD Level 0)" shows the platform as a single process with its external entities (DFD Level 0).

> Note: In "Context data flow diagram (DFD Level 0)" the label "CDRS dump script" refers to the hospital-side adapter (`FHIR_mediator`) described in the identity and matching reference (`docs/11-mpi-jempi.md`).

![Context data flow diagram (DFD Level 0)](diagrams/dfd-level-0.png)

*Context data flow diagram (DFD Level 0)*

## Components

### Component Catalogue

**Platform components**

| Component | Purpose | Technology | Interfaces | Responsibility |
| --- | --- | --- | --- | --- |
| OpenHIM Core | Interoperability layer | OpenHIM 8.5.1, ETech-Nepal build `ghcr.io/etech-nepal/openhim-core:master` with JWKS and DPoP verification | 5000 HTTPS transactions; 5001 HTTP (loopback); 8080 API (loopback) | Authentication, channel routing, transaction log |
| OpenHIM Console | Administration user interface | Console 1.18.2, ETech-Nepal build `ghcr.io/etech-nepal/openhim-console:master` (Government of Nepal branding) | 9000 (loopback) | Clients, channels, mediators, transactions |
| Keycloak | Identity provider | Keycloak 26.7.2 in production mode (`start`), PostgreSQL database `keycloak`, realm `openhie`, feature `dpop` | 8083 (loopback); token and JWKS endpoints | Issues RS256, DPoP-bound access tokens |
| HAPI FHIR JPA server with access rules | Clinical record store and access control | HAPI FHIR 8.12.0 (FHIR 4.0.1), PostgreSQL 16, Java interceptor module `hapi-interceptors` built into image `openhie-hapi` | 8081 `/fhir` (loopback) | Stores FHIR resources; validates writes against NP Core 1.0.0; verifies the token on every request; SMART scopes, facility ownership, read limits, Patient-write lock, retired-Patient redirect |
| Identity mediator | Patient identity | Node.js 24 LTS mediator `openhie-identity-mediator` | `/fhir/Patient` and `/admin` channels, port 4002 | JeMPI match, Health ID issuing (`health_ids`), HAPI Patient upsert, duplicate scan, merge and dismiss |
| Transform mediator | Non-FHIR input and Bundles | Node.js 24 LTS mediator `fhir-transform-mediator`, configuration-driven apps | `/transform/cdrs` and `/fhir` Bundle channels, port 4005 | Validates CDRS rows and Bundles, maps rows to NP Core, Patients to the identity mediator, clinical entries to HAPI with the client's token |
| JeMPI | Master Patient Index | Separate Docker Swarm stack (JeMPI 1.1.0 line, Dgraph 23.1, Kafka 3.7, PostgreSQL 15) at `JEMPI_BASE_URL`: on its own host through a WireGuard tunnel, or on the platform host through `host.docker.internal` | API `/crRegister`, `/crCandidates`, `/relink`, `/customSearch/golden` and related on port 50000; JeMPI web interface on port 3000 | Golden records and interactions; deterministic and probabilistic linking |
| MongoDB | OpenHIM data store | MongoDB 4.0 | Internal only | OpenHIM configuration and transaction store |
| PostgreSQL | Relational store | PostgreSQL 16 | Internal only | HAPI database `hapi`; identity database `identity` (Health ID register and review queue); Keycloak database `keycloak`; one database role per owner |
| Caddy (VPS only) | Reverse proxy and TLS | `caddy:2-alpine`, Compose profile `vps` | 80, 443 | Let's Encrypt certificates; proxies four subdomains |
| Patient portal mediator (optional) | Read-only patient view | Node.js 24 LTS mediator `openhie-patient-portal-mediator` | `/patient-portal` channel, port 4001 | Resolves a Health ID; returns a patient-scoped summary for a verified patient session |
| Hospital-side adapter | EMR integration | Python 3.10 or later (`FHIR_mediator`) | Calls OpenHIM `/transform/cdrs` | Reads the hospital CDRS export and submits encounters |

### Network Exposure

**Listening ports and persistent data**

| Component | Listens on | Reached by | Persistent data |
| --- | --- | --- | --- |
| OpenHIM Core | 5000 (HTTPS), 5001 (HTTP, loopback only), 8080 (API, loopback only) | Clients, Console, mediators | MongoDB `mongo-data` |
| OpenHIM Console | 9000 (loopback only) | Administrators | None |
| Keycloak | 8083 (loopback only) | Clients (token endpoint), OpenHIM (JWKS) | PostgreSQL database `keycloak` |
| HAPI FHIR | 8081 (loopback only) | OpenHIM and the mediators inside the Docker network; onboarding script on the host | PostgreSQL `hapi-db-data`, Lucene index `hapi-lucene-data` |
| Mediators | 4002 and 4005, Docker network only | OpenHIM routes only | Health ID register and review queue in PostgreSQL `identity` |
| JeMPI | Port 50000 (API) and 3000 (web interface): on the WireGuard interface only when on its own host; on the host when co-located | Identity mediator; MPI operators (web interface) | JeMPI's own stores (Dgraph, PostgreSQL, Kafka) |

The mediators publish no host port. OpenHIM authenticates the caller (token and DPoP proof), checks the channel role and forwards the client's `Authorization` header. The mediators and HAPI verify that token again against the realm JWKS and take the caller's facility from it, never from a header or the payload. HAPI refuses every request without a valid token except `GET /metadata`, so a request that reaches port 8081 without passing OpenHIM still fails. Port 8081 is also bound to the host loopback interface, where the onboarding script uses it with the onboarding client's token to create Organizations and Practitioners. The OpenHIM API (8080) and Console (9000) are also bound to loopback; in domain mode Caddy reaches them on the Docker network.

### OpenHIM Channels

**OpenHIM channel configuration**

| Channel | Path | Methods | Role | Route |
| --- | --- | --- | --- | --- |
| NP Patient Identity (priority 1) | `^/fhir/Patient(/[^/]+)?$` | POST, PUT | `hospital`, `laboratory` | `identity-mediator:4002` |
| FHIR Middleware: fhir-bundle-v1 (priority 1) | `^/fhir/?$` | POST | `hospital`, `laboratory` | `transform-mediator:4005` |
| FHIR Middleware: cdrs-v1 (priority 1) | `^/transform/cdrs/?$` | POST | `hospital` | `transform-mediator:4005` |
| NP Patient Admin Review (priority 1) | `^/admin/.*$` | GET, POST | `np-admin-clients` | `identity-mediator:4002` |
| NP Patient Portal (priority 1, optional) | `^/patient-portal/.*$` | GET | `patient-portal-clients` | `patient-portal-mediator:4001` |
| NP FHIR write (priority 2) | `^/fhir/<Type>(/<id>)?$` | POST, PUT | `hospital`, `laboratory` | `fhir:8080` (HAPI) |
| NP FHIR read (priority 2) | `^/fhir(/metadata\|/<Type>(/<id>)?(/_history…)?)?$` | GET, HEAD | `hospital`, `laboratory` | `fhir:8080` (HAPI) |

OpenHIM matches the lower priority number first, so a Patient write or a Bundle never reaches the general HAPI channels. No channel allows DELETE. Every channel forwards the client's token. The channel role only selects the route; what a client may read and write is decided by the SMART scopes in its token ("Client types and SMART v2 scopes"), checked by HAPI and the identity mediator. The mediators create or update their own channels and send heartbeats when they start; the two HAPI channels are applied by `scripts/apply-hapi-channels.sh`. The deployed export is `evidence/openhim-channels.json`.

**Client types and SMART v2 scopes**

| Client type | Scopes |
| --- | --- |
| hospital | `system/Patient.crus`, `system/Encounter.crus`, `system/Observation.crus`, `system/DocumentReference.crus`, `system/Condition.crus`, `system/Procedure.crus`, `system/AllergyIntolerance.crus`, `system/Immunization.crus`, `system/MedicationRequest.crus`, `system/ServiceRequest.crus`, `system/DiagnosticReport.rs`, `system/Specimen.rs`, `system/Practitioner.rs`, `system/Organization.rs`, `system/Binary.r` |
| laboratory | `system/Patient.crus`, `system/ServiceRequest.rs`, `system/Specimen.crus`, `system/Observation.crus`, `system/DiagnosticReport.crus`, `system/Organization.rs`, `system/Practitioner.rs` |
| identity mediator | `system/Patient.crus`, `system/*.rus` (the only client HAPI accepts Patient writes from) |
| onboarding (operators) | `system/Organization.crus`, `system/Practitioner.crus` |
| admin portal | No FHIR scope; OpenHIM role `np-admin-clients` for `/admin` only |

The types and scopes are kept in `keycloak/client-types.json`. Adding a client type or changing its scopes is a Keycloak change; no code changes. No client has a delete scope.

## Deployment Architecture

### Deployment Topology

The platform runs as one Docker Compose project named `openhim` on a single host, on one bridge network also named `openhim`. JeMPI runs as its own Docker Swarm stack, either on a separate host reached through a WireGuard tunnel (production layout, shown in the figure) or on the platform host, where the identity mediator reaches it through `host.docker.internal:50000` (the layout of the verification run). When co-located, JeMPI's Dgraph HTTP port is moved from 8081 to 6081 so that it does not collide with HAPI. "Deployment architecture on a single VPS" shows the VPS deployment view.

> Note: "Deployment architecture on a single VPS" is rendered from `docs/diagrams/deployment-architecture.mmd`, redrawn for the restructured deployment: the three earlier mediators are replaced by the identity and transform mediators, the JeMPI host IP address is removed, the OpenHIM API and Console ports are bound to loopback, JeMPI is reached only through the WireGuard tunnel, Keycloak stores its data in PostgreSQL, and the volume list includes `hapi-lucene-data`. The diagram is rendered left to right with the ELK layout engine so that it fits the page. The OpenHIM "mounts" edge refers to its MongoDB volume; OpenHIM reads the realm JWKS over the network ("Security Architecture").

![Deployment architecture on a single VPS](diagrams/deployment-architecture.png)

*Deployment architecture on a single VPS*

### Deployment Modes

**Compose deployment modes**

| Mode | Compose profile | Front door | Use |
| --- | --- | --- | --- |
| Domain and HTTPS | `vps` (`caddy`) | Port 443 on four subdomains of `$DOMAIN` | Real deployment |
| Raw-IP test | `vps-ip` (`caddy-ip`) | Port 80 HTTP, Keycloak only | Short test on a trusted network or VPN |
| Local | None | Direct host ports | Development and verification |

**Caddy subdomains in domain mode**

| Host | Proxies to (internal) | Purpose |
| --- | --- | --- |
| `keycloak.<DOMAIN>` | `keycloak:8080` | Token endpoint and administration console |
| `openhim.<DOMAIN>` | `openhim-core:5001` | Client transaction traffic: `/fhir`, `/transform/cdrs`, `/admin` |
| `api.<DOMAIN>` | `openhim-core:8080` (self-signed, verification skipped inside) | OpenHIM Core API for the Console |
| `console.<DOMAIN>` | `openhim-console:80` | Console user interface |

### Container Images

**Deployed container images**

| Service | Image |
| --- | --- |
| `identity-mediator` | `ghcr.io/etech-nepal/openhie-identity-mediator:<OPENHIE_IMAGE_TAG>` |
| `transform-mediator` | `ghcr.io/etech-nepal/fhir-transform-mediator:<OPENHIE_IMAGE_TAG>` |
| `openhim-core` | `ghcr.io/etech-nepal/openhim-core:master` |
| `openhim-console` | `ghcr.io/etech-nepal/openhim-console:master` |
| `keycloak` | `quay.io/keycloak/keycloak:26.7.2` |
| `fhir` | `ghcr.io/etech-nepal/openhie-hapi:<OPENHIE_IMAGE_TAG>` (built on `hapiproject/hapi:v8.12.0-1`) |
| `hapi-db` | `postgres:16-alpine` |
| `mongo-db` | `mongo:4.0` |
| `caddy`, `caddy-ip` | `caddy:2-alpine` |

`OPENHIE_IMAGE_TAG` in `.env` is the `openhie` commit of the release, set at deployment. The release verified on 2 November 2026 is `74c064e72afd15fbc62f834ca44a1669c47776d7`. The mediator images run on `node:24.22.1-alpine` (Node.js 24 LTS; 24.22.1 or later is required by security advisory NCSC-1146-115-05).
