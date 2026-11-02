# Architecture and Data Flows

Current architecture of the platform (release `74c064e`, 2 November 2026). Diagram sources are in [docs/diagrams](docs/diagrams/README.md).

## Architecture Overview

The platform is an OpenHIE-style health information exchange. Hospital systems and the administration portal call a single front door, OpenHIM Core, using FHIR R4 over HTTPS. OpenHIM authenticates every caller, routes the request by channel, and records every request and every downstream call as a transaction. Patient writes go to the identity mediator, which resolves identity in JeMPI, issues the Health ID and writes the Patient. CDRS rows and FHIR Bundles go to the transform mediator, which maps and validates them, sends Patients to the identity mediator and the clinical entries to HAPI. All other FHIR reads and writes go straight to HAPI FHIR, which stores the clinical records, validates them against NP Core 1.0.0, and enforces the access rules itself through a plugin. Keycloak issues client tokens that carry SMART v2 scopes; the client's own token travels with every hop that writes on its behalf, so a client's rights are the same whichever route it uses. JeMPI, deployed as its own Docker Swarm stack, is the Master Patient Index (MPI).

![Component architecture of the platform](docs/diagrams/components.png)

*Component architecture of the platform*

"Component architecture of the platform" shows the components. "Context data flow diagram (DFD Level 0)" shows the platform as a single process with its external entities (DFD Level 0).

> Note: In "Context data flow diagram (DFD Level 0)" the label "CDRS dump script" refers to the hospital-side adapter (`FHIR_mediator`) described in the identity and matching reference (`docs/11-mpi-jempi.md`).

![Context data flow diagram (DFD Level 0)](docs/diagrams/dfd-level-0.png)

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

## Data Flows

### Obtaining a Token and Calling OpenHIM

"Token request and authenticated call through OpenHIM" shows how a client obtains a DPoP-bound token and calls a channel. The details are specified in the API reference (`docs/16-api-reference.md`).

![Token request and authenticated call through OpenHIM](docs/diagrams/flow1-token.png)

*Token request and authenticated call through OpenHIM*

### CDRS Rows

"CDRS rows through the transform mediator, identity mediator, JeMPI and HAPI" shows a CDRS request. The adapter posts an array of up to 100 rows to `/transform/cdrs`. Each row is validated, mapped and written on its own, so one bad row fails alone and the adapter resends only that row; the response carries one result per row. The steps are idempotent:

- The Patient goes to the identity mediator ("Single Patient"). A repeat registration resolves to the same golden record and the same Health ID, and updates the same resource with a version check (`If-Match`), so concurrent registrations of one person cannot overwrite each other.
- The Encounter is a conditional create keyed on `http://nhfr.digitalhealth.gov.np/<NHFR>|<encounter number>`, written to HAPI with the hospital's own token. A repeat send answers `200 OK` for the existing Encounter (`evidence/16`).
- The same person arriving from another hospital resolves to the same golden record. The Patient keeps both hospitals' MRNs, each under its own facility-scoped system (`evidence/18`). `managingOrganization` stays the first registering facility.

![CDRS rows through the transform mediator, identity mediator, JeMPI and HAPI](docs/diagrams/flow2-cdrs-ingest.png)

*CDRS rows through the transform mediator, identity mediator, JeMPI and HAPI*

### FHIR Bundles

A client-built `batch` or `transaction` Bundle posted to `/fhir` follows the same path without the mapping step. The transform mediator validates it against NP Core, sends each Patient entry to the identity mediator, rewrites references to those Patients to their Health ID, and posts the remaining entries to HAPI with the client's token. The response is the `batch-response` or `transaction-response` Bundle (`evidence/25`).

### Single Patient

`POST /fhir/Patient` or `PUT /fhir/Patient/<id>` goes to the identity mediator:

1. MRNs sent on the shared `hospital-mrn` system are moved to the caller's system `…/hospital-mrn/<NHFR>` with type `MR`; another facility's namespace is refused (`403`, `evidence/37`).
2. A Health ID candidate is reserved in the `health_ids` table and sent to JeMPI `/crRegister` as the `auxId`. A new golden record binds the reservation; an existing golden record keeps its Health ID and the reservation is released.
3. An existing Patient is updated with `PUT Patient/<id>` and `If-Match`; other hospitals' MRNs are kept. A new Patient is created with `If-None-Exist` on the Health ID. A concurrent change answers `409` (resend). The response is `201` for a new person and `200` for an existing one (`evidence/35`, `36`).

The identity mediator writes to HAPI with its own client token; HAPI accepts Patient writes from no other client.

Every hop is recorded by OpenHIM as an orchestration of the client's transaction. "OpenHIM Console trace of a new patient registration (verification run, synthetic data)" shows the trace of a new patient's registration from the verification run: the JeMPI registration and candidate lookup, the HAPI search by Health ID, and the HAPI create.

![OpenHIM Console trace of a new patient registration (verification run, synthetic data)](docs/screenshots/openhim-console-tx-patient-new.png)

*OpenHIM Console trace of a new patient registration (verification run, synthetic data)*

### Clinical Writes and Reads

All other FHIR requests go from OpenHIM straight to HAPI with the client's token. "HAPI access rules" summarises the access rules the plugin enforces.

**HAPI access rules**

| Request | Rule |
| --- | --- |
| Any request except `GET /metadata` | Requires a valid token from the realm (RS256, JWKS, issuer, expiry); otherwise `401` |
| Any read or write | Requires the SMART scope for the resource type and action; every Bundle entry is checked on its own; otherwise `403` |
| Patient create or update | Only from the identity mediator's client; otherwise `403` |
| Create | The resource gets the caller's `source-facility` tag; an Encounter gets the caller's Organization as `serviceProvider` (`evidence/38`) |
| Update | Only the facility in the stored resource's `source-facility` tag may update it (`403`, `evidence/39`) |
| Identifier or conditional URL in another facility's NHFR namespace | `403` (`evidence/40`) |
| Conditional reference on the shared `hospital-mrn` system | `400`; use the facility-scoped MRN system or the Health ID (`evidence/41`) |
| Conditional reference whose identifier system has no path and is not URL-encoded | `400`; HAPI 8.12's validator would otherwise fail with `500` (`evidence/48`) |
| Conditional reference matching several Patients | Refused by HAPI (`412`) |
| Literal reference to a retired (merged) Patient | Rewritten to the survivor before storage |
| Organization or Practitioner write | No facility scope allows it (`403`, `evidence/42`); the onboarding client writes them (`evidence/43`) |
| Patient search | Needs `identifier` or `_id` |
| Clinical search | Needs `patient` or `subject` (`400` otherwise, `evidence/32`, `33`) |
| Chained or modified parameters, wildcard `_include`, Binary search, type or system history | `400` `not-supported` (`evidence/34`) |
| `_count` | Capped at 100 |

### Duplicate Review and Merge

"Duplicate review and merge" shows the duplicate review and merge flow, run by the identity mediator. The task is locked for the whole merge, so no second merge or dismissal of the same pair can run at the same time. JeMPI is updated first because it is the identity source of truth. Survivor and loser are written with `If-Match`. If HAPI then fails, the task is `MERGE_PARTIAL`, and retrying the merge completes it. After the losing Patient is retired, clinical records are moved once more, so records written during the merge also reach the survivor. The loser's Health ID is marked `retired` with `replaced_by` set to the survivor's, and is never reissued. Merge and dismiss require the `X-Admin-User` header (`400` without it, `evidence/52`).

![Duplicate review and merge](docs/diagrams/flow5-merge.png)

*Duplicate review and merge*

## Identity Architecture

### Health ID and Golden Record

JeMPI holds one golden record per person and links every hospital submission (an interaction) to it. The identity mediator is the only issuer of the Nepal Health ID. Its `health_ids` table keeps the ID one-to-one with the golden record, and the ID is stored in JeMPI as the golden record's `auxId`.

**Nepal Health ID properties**

| Property | Value |
| --- | --- |
| Format | 2 uppercase letters, 6 random digits and 1 Damm check digit, for example `FH9634402` |
| Check digit | Damm algorithm over the body with letters encoded `A=00` to `Z=25` (`FH963440` is encoded as `0507963440`) |
| Content | Random, from a cryptographically secure generator (`crypto.randomInt`); encodes no demographics |
| Legacy | 11-digit numeric IDs with a valid Damm check digit are still accepted |
| Uniqueness | Enforced by the database: `health_id` is the primary key and `golden_uid` is unique in `health_ids`. A colliding candidate is regenerated, up to 5 attempts; then the request is refused (`502`) and nothing is registered. A Health ID sent by a client must be one the register issued (`422`) and belong to the person JeMPI matches (`409`). Retired IDs are never reissued. |
| FHIR identifier | `http://fhir.digitalhealth.gov.np/core/NamingSystem/nepal-health-id`, `use: official`, `type` = `np-core-identifier-type#health-id` |

### Patient Identity Lifecycle

"Patient identity lifecycle" shows the states of a patient identity. No split operation exists, which is why every merge requires human review.

> Note: "Patient identity lifecycle" is rendered from `docs/diagrams/patient-lifecycle.mmd`. Its transitions agree with the verified behaviour. Its reference to "re-register same demographics" describes the deterministic JeMPI rules given in the identity and matching reference (`docs/11-mpi-jempi.md`).

![Patient identity lifecycle](docs/diagrams/patient-lifecycle.png)

*Patient identity lifecycle*

## Data Architecture

### Data Stores

**Data stores**

| Engine | Container | Database or namespace | Owner |
| --- | --- | --- | --- |
| PostgreSQL 16 | `hapi-db` | `hapi` | HAPI FHIR (JPA, Hibernate-managed schema) |
| PostgreSQL 16 | `hapi-db` | `identity` | Identity mediator: Health ID register and review queue (schema created by the application at start-up) |
| PostgreSQL 16 | `hapi-db` | `keycloak` | Keycloak (realm `openhie`, clients, keys) |
| MongoDB 4.0 | `mongo-db` | `openhim-development` | OpenHIM Core (clients, channels, mediators, transactions) |
| Dgraph with PostgreSQL and Kafka | JeMPI Swarm stack (`jempi_*` services) | Golden records and interactions | JeMPI |

### Identity Database Schema

The application-owned relational schema is the identity mediator's database: the Health ID register `health_ids` and the review queue `review_tasks`, shown in "Identity database entity relationship diagram". The columns `golden_uid`, `golden_a` and `golden_b` are logical references to JeMPI golden records in a different data store; there is no foreign key.

![Identity database entity relationship diagram](docs/diagrams/database-erd.png)

*Identity database entity relationship diagram*

Behavioural rules in the repository layer:

- A rescan refreshes an `OPEN` pair's score but never resurrects a `DISMISSED` or `MERGED` pair (`INSERT ... ON CONFLICT (pair_key) DO UPDATE ... WHERE status = 'OPEN'`).
- A merge or dismissal holds a row lock on the task (`SELECT ... WHERE status IN ('OPEN','MERGE_PARTIAL') FOR UPDATE NOWAIT`) until its result is committed, so two administrators cannot resolve the same pair. A crashed request releases the lock with its connection.
- After a merge, open tasks naming the deleted losing golden record are purged.

### FHIR Profiles and Identifier Systems

The platform stores and exchanges data under the NP Core FHIR Implementation Guide 1.0.0 (package `np.core#1.0.0`, canonical `http://fhir.digitalhealth.gov.np/core`, FHIR R4 4.0.1). HAPI loads the package and validates every write against the profiles a resource declares. A non-conforming resource is rejected with `422` and never stored.

**NP Core profiles used**

| Resource | Profile | Produced by |
| --- | --- | --- |
| Patient | `…/StructureDefinition/np-core-patient` | Transform mediator (CDRS rows), hospital adapter, any `/fhir` client; written by the identity mediator |
| Encounter | `…/StructureDefinition/np-core-encounter` | Transform mediator, hospital adapter, `/fhir` clients |
| Organization (hospital, laboratory) | `…/StructureDefinition/np-core-organization` | `onboard-facility.sh` |
| Practitioner | `…/StructureDefinition/np-core-practitioner` | Onboarding client, from the national health workforce registry (NHWR) |
| Observation | `…/StructureDefinition/np-core-body-weight-observation` and the other vital-sign and laboratory profiles | `/fhir` clients |
| DocumentReference | `…/StructureDefinition/np-core-clinical-documentreference` | `/fhir` clients |

In "Compose profiles", `…` stands for `http://fhir.digitalhealth.gov.np/core`. Hospitals are stored as `np-core-organization`, not `np-core-health-facility`. The facility profile requires five `Organization.type` codings that onboarding does not collect yet.

**Identifier systems**

| Identifier | System | Source | Required shape |
| --- | --- | --- | --- |
| Nepal Health ID | `http://fhir.digitalhealth.gov.np/core/NamingSystem/nepal-health-id` | NP Core | `use: official`, `type` = `np-core-identifier-type#health-id`. Assigned by the identity mediator only. |
| Health insurance (HIB) | `http://hib.gov.np` | NP Core | `use: official`, `type` = `np-core-identifier-type#health-insurance-id` |
| National ID | `http://donidcr.gov.np` | NP Core | `use: official`, `type` = `v2-0203#NI` |
| Citizenship, passport, SSF | `http://moha.gov.np`, `http://nepalpassport.gov.np`, `http://ssf.gov.np` | NP Core | Per the IG's identifier profiles |
| Facility (NHFR) | `http://nhfr.digitalhealth.gov.np` | NP Core | `use: official`, `type` = `v2-0203#FI` |
| Encounter number | `http://nhfr.digitalhealth.gov.np/<facility NHFR code>` | NP Core rule `np-enc-1` | At least one Encounter identifier under the facility's NHFR namespace |
| Council registration | `http://nmc.org.np`, `http://nnc.org.np`, `http://namc.org.np`, `http://nhpc.org.np`, `http://nepalpharmacycouncil.org.np`, `http://nhwr.digitalhealth.gov.np` | NP Core rule `np-prac-1` | At least one on every Practitioner |
| Hospital MRN | `http://mohp.gov.np/fhir/NamingSystem/hospital-mrn/<facility NHFR code>` | Platform | Scoped to the facility, so equal MRN values at two hospitals never collide. `type` = `v2-0203#MR`, `assigner` = the hospital. One per facility, all kept. An MRN received with the bare system `…/hospital-mrn` is scoped to the submitting facility by the identity mediator; a conditional reference on the bare system is refused. |
| Registration number | `http://mohp.gov.np/fhir/NamingSystem/registration-number` | Platform | Secondary Encounter identifier |
| JeMPI golden record | `http://mohp.gov.np/fhir/NamingSystem/jempi-golden-uid` | Platform | Set by the identity mediator |
| Source facility (tag) | `http://mohp.gov.np/fhir/NamingSystem/source-facility` | Platform | `meta.tag` on every stored resource; holds the facility that created it, which alone may update it; never changed |
| Department | `http://mohp.gov.np/fhir/CodeSystem/<NHFR>/department` | Platform | Encounter.type coding for the hospital's own department codes |

### HAPI Configuration Required for NP Core 1.0.0

**Required HAPI settings**

| Setting | Reason |
| --- | --- |
| `implementationguides.np_core.installMode: STORE_AND_INSTALL` | Stores the IG's CodeSystems and ValueSets as resources. With the default mode they sit only in the package cache. |
| `spring.jpa.properties.hibernate.search.*` (Lucene, `/home/nonroot/lucene`, volume `hapi-lucene-data`) | The province, district and local-level ValueSets filter `nepal-administrative-location` on its `level` property. HAPI evaluates such filters only from an indexed database; in memory it fails with `HAPI-3004`. |
| `validation.requests_enabled: true` | Enforces the declared profiles on every write |
| `reuse_cached_search_results_millis: 0` | The identity mediator searches by identifier right after writing and relies on a fresh result for the version check |
| `custom-interceptor-classes: np.openhie.hapi.AccessInterceptor`, `max_page_size: 100` | Loads the access-rules module; caps search pages |
| `NP_AUTH_ISSUER`, `NP_AUTH_JWKS_URI`, `NP_IDENTITY_CLIENT_ID` (environment) | The realm whose tokens HAPI accepts, and the identity mediator's client |

## Deployment Architecture

### Deployment Topology

The platform runs as one Docker Compose project named `openhim` on a single host, on one bridge network also named `openhim`. JeMPI runs as its own Docker Swarm stack, either on a separate host reached through a WireGuard tunnel (production layout, shown in the figure) or on the platform host, where the identity mediator reaches it through `host.docker.internal:50000` (the layout of the verification run). When co-located, JeMPI's Dgraph HTTP port is moved from 8081 to 6081 so that it does not collide with HAPI. "Deployment architecture on a single VPS" shows the VPS deployment view.

> Note: "Deployment architecture on a single VPS" is rendered from `docs/diagrams/deployment-architecture.mmd`, redrawn for the restructured deployment: the three earlier mediators are replaced by the identity and transform mediators, the JeMPI host IP address is removed, the OpenHIM API and Console ports are bound to loopback, JeMPI is reached only through the WireGuard tunnel, Keycloak stores its data in PostgreSQL, and the volume list includes `hapi-lucene-data`. The diagram is rendered left to right with the ELK layout engine so that it fits the page. The OpenHIM "mounts" edge refers to its MongoDB volume; OpenHIM reads the realm JWKS over the network ("Security Architecture").

![Deployment architecture on a single VPS](docs/diagrams/deployment-architecture.png)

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

## Security Architecture

### Security Controls in Place

**Implemented security controls**

| Area | Control |
| --- | --- |
| Client authentication | Keycloak `private_key_jwt`; RS256 access tokens verified by OpenHIM against the realm JWKS (fetched live and cached; refetched on an unknown `kid`) |
| Sender constraint | DPoP (RFC 9449) proof on every request: a realm client policy (`dpop-bind-enforcer`, all clients) binds every token to a key; single-use `jti`; `htu` bound to `PUBLIC_BASE_URL` |
| Authorization | SMART v2 scopes in the token ("Client types and SMART v2 scopes"), checked by HAPI for every request and every Bundle entry and by the identity mediator for Patient writes; OpenHIM channel roles `hospital`, `laboratory`, `np-admin-clients` select the route |
| Facility identity | Taken from the verified token's client (the NHFR code), never from a header or the payload; enforced on every write (Encounter namespace, `serviceProvider`, MRN system, `source-facility` tag and ownership); facilities cannot write Organizations or Practitioners |
| Network isolation | HAPI refuses requests without a valid token; databases and mediators publish no host port; Keycloak, HAPI, the OpenHIM API, OpenHIM port 5001 and the Console bind to loopback; the Keycloak administration console is not published by Caddy; JeMPI is reached only through a WireGuard tunnel |
| Transport | Caddy terminates Let's Encrypt TLS on port 443 in domain mode; OpenHIM ports 5000 and 8080 use self-signed certificates |
| Input validation | Strict CDRS row validation in the transform mediator; NP Core profile validation in HAPI; DocumentReference content-type allow list; conditional references must match exactly one Patient and may not use the shared MRN system |
| Data access | Searches must name one patient or one directory entry; chained searches, wildcard includes and pages above 100 are refused |
| Audit | Every routed request and orchestration is recorded in the OpenHIM transaction log; merges and dismissals require `X-Admin-User`, set by the portal BFF from the verified session, and `np-admin-clients` is granted only to the portal client |
| Secrets | Database and Keycloak administrator passwords are required values in `.env`, with no defaults; each database owner has its own role; mediators log in to OpenHIM with a dedicated non-root user; `.env`, `env/*.env` and `keys/` are ignored by Git |

### Trust Boundaries

Requests cross four boundaries: the public edge (Caddy and host firewall), the authentication boundary (OpenHIM Core), the internal Docker network (mediators, HAPI, databases), and the external JeMPI host. No internal hop is trusted because of where it comes from: the mediators and HAPI verify the client's token themselves. DPoP is checked once, at OpenHIM; inside the network the token signature, issuer and expiry are checked. HAPI is also bound to loopback. JeMPI is reached through a WireGuard tunnel; the JeMPI firewall accepts port 50000 only on the tunnel interface from the platform host, so the MPI traffic is encrypted and not reachable from any other network.

### Operational Security Constraints

- **OpenHIM passwords.** The mediators log in as the dedicated user `mediators@openhim.local`, whose role allows only mediator registration, heartbeats and channel updates. The root password is used only by operators and the onboarding script. OpenHIM keeps separate password records for API login and for the token login the mediators use; change a password in the Console, which updates both.
- **Key rotation.** OpenHIM caches the realm JWKS and refetches it on an unknown `kid`, so a Keycloak key rotation needs no restart.
- **Replay cache.** The DPoP `jti` cache is in-process. Run one OpenHIM Core instance, or move the cache to a shared store before scaling out.

## DFD Level 1

![DFD level 1](docs/diagrams/dfd-level-1.png)

## Trust Boundaries

![Trust boundaries](docs/diagrams/trust-boundaries.png)
