# 09. Configuration Reference

## Configuration

### Root Environment File (.env)

**Root .env variables**

| Variable | Default (`.env.example`) | Meaning |
| --- | --- | --- |
| `DOMAIN` | Empty | Bare DNS zone for the `vps` profile (no scheme, no subdomain) |
| `VPS_IP` | Empty | Public IP for the `vps-ip` profile |
| `KEYCLOAK_PUBLIC_URL` | `http://localhost:8083` | Becomes Keycloak's `KC_HOSTNAME`, the `iss` of every token |
| `KEYCLOAK_ISSUER` | `http://localhost:8083/realms/openhie` | OpenHIM `authentication_jwt_issuer`; must equal `KEYCLOAK_PUBLIC_URL` plus `/realms/openhie` |
| `KEYCLOAK_JWKS_URI` | `http://keycloak:8080/realms/openhie/protocol/openid-connect/certs` | Where OpenHIM fetches signing keys; must be reachable from inside `openhim-core` |
| `PUBLIC_BASE_URL` | `https://localhost:5000` | URL clients use to call OpenHIM; DPoP proofs must name it. In domain mode: `https://openhim.<DOMAIN>` |
| `HAPI_DB_PASSWORD` | None (required) | Password of the PostgreSQL superuser; used by HAPI |
| `KEYCLOAK_DB_PASSWORD` | None (required) | Password of the PostgreSQL role `keycloak` |
| `KEYCLOAK_ADMIN_PASSWORD` | None (required) | Password of the Keycloak bootstrap administrator `admin` |
| `IDENTITY_DB_PASSWORD` | None (required) | Password of the PostgreSQL role `identity`, created at first start |
| `OPENHIM_SESSION_KEY` | None (required) | OpenHIM Core session signing key |
| `OPENHIE_IMAGE_TAG` | None (required) | Tag (commit SHA) of `openhie-hapi`, `openhie-identity-mediator` and `fhir-transform-mediator` |

The required values have no defaults: `docker compose` refuses to start while any of them is empty.

> Important: A mismatch between the token `iss` and `KEYCLOAK_ISSUER` makes every transaction fail with `401`. A mismatch between the URL clients call and `PUBLIC_BASE_URL` makes every DPoP proof fail (`htu mismatch`).

### Mediator Environment Files (env/*.env)

Each mediator reads its own file under `env/`, created from the matching `.env.example`. "Values that must be set in every mediator environment file" lists the variables that must be set; "env/identity-mediator.env" and "env/transform-mediator.env" give the full shipped templates.

**Values that must be set in every mediator environment file**

| Variable | Required action |
| --- | --- |
| `OPENHIM_PASSWORD` | Set to the password of the OpenHIM mediator user `mediators@openhim.local` ("Step 5: First OpenHIM Login and Mediator User"). The templates leave it empty. |
| `JEMPI_BASE_URL` | Identity mediator: set to the JeMPI API base, `http://<JEMPI_TUNNEL_IP>:50000/JeMPI` on the WireGuard tunnel, or `http://host.docker.internal:50000/JeMPI` for a JeMPI on the same host |

`IDENTITY_DB_PASSWORD` and `KEYCLOAK_ISSUER` are passed to the mediators from `.env` by the Compose file.

**env/identity-mediator.env**

| Variable | Template value | Meaning |
| --- | --- | --- |
| `MEDIATOR_PORT` | `4002` | Container port |
| `MEDIATOR_URN` | `urn:mediator:np-identity` | OpenHIM registration URN |
| `NODE_ENV` | `production` | Runtime mode |
| `MEDIATOR_ROUTE_HOST` | `identity-mediator` | Host OpenHIM routes to |
| `OPENHIM_API_URL` | `https://openhim-core:8080` | OpenHIM Core API |
| `OPENHIM_USERNAME` | `mediators@openhim.local` | Dedicated OpenHIM mediator user (not root) |
| `OPENHIM_PASSWORD` | Empty | See "Values that must be set in every mediator environment file" |
| `OPENHIM_TRUST_SELF_SIGNED` | `true` | Trust OpenHIM's self-signed API certificate |
| `OPENHIM_PATIENT_ROLES` | `hospital,laboratory` | Roles allowed on the `/fhir/Patient` channel |
| `OPENHIM_ADMIN_ROLE` | `np-admin-clients` | Role allowed on the `/admin` channel |
| `KEYCLOAK_JWKS_URI` | `http://keycloak:8080/realms/openhie/protocol/openid-connect/certs` | Verifies the forwarded client tokens |
| `ADMIN_CLIENT_IDS` | `admin-portal` | Clients accepted on `/admin` |
| `KEYCLOAK_TOKEN_URL` | `http://keycloak:8080/realms/openhie/protocol/openid-connect/token` | Token endpoint for the mediator's own client |
| `IDENTITY_CLIENT_ID` | `identity-mediator` | The mediator's own Keycloak client, the only one HAPI accepts Patient writes from |
| `IDENTITY_CLIENT_KEY_PATH` | `/run/secrets/identity-mediator.key.pem` | Its private key, mounted from `keys/` |
| `HAPI_FHIR_BASE_URL` | `http://fhir:8080/fhir` | HAPI base URL |
| `HAPI_TIMEOUT_MS` | `15000` | HAPI timeout |
| `JEMPI_BASE_URL` | `http://10.60.0.2:50000/JeMPI` | JeMPI API base on the WireGuard tunnel (`http://host.docker.internal:50000/JeMPI` when co-located) |
| `JEMPI_TIMEOUT_MS` | `15000` | JeMPI timeout |
| `IDENTITY_DB_HOST`, `IDENTITY_DB_PORT` | `hapi-db`, `5432` | Identity database server |
| `IDENTITY_DB_USER`, `IDENTITY_DB_NAME` | `identity`, `identity` | Role and database (Health ID register and review queue) |
| `SCORING_CONFIG_PATH` | `/config/config-reference-link-dp.json` | JeMPI link configuration for scoring weights |
| `REVIEW_LOW_THRESHOLD` | `0.65` | Queue threshold |
| `REVIEW_HIGH_THRESHOLD` | `0.75` | `likely` band threshold |
| `PLACEHOLDER_PHONES` | `9800000000,0000000000,9999999999` | Phones treated as blank |
| `EXACT_MATCH_FIELDS` | `dob,national_id,phone_number` | Exact-comparison fields |
| `DISCRIMINATING_FIELDS` | `dob,national_id,phone_number` | At least one must agree |
| `SCAN_ON_BOOT` | `false` | Scan at start-up |
| `SCAN_PAGE_SIZE` | `50` | Golden records per page |

**env/transform-mediator.env**

| Variable | Template value | Meaning |
| --- | --- | --- |
| `MEDIATOR_PORT` | `4005` | Container port |
| `MEDIATOR_URN` | `urn:mediator:fhir-transform` | OpenHIM registration URN |
| `MEDIATOR_ROUTE_HOST` | `transform-mediator` | Host OpenHIM routes to |
| `CONFIG_DIR` | `/app/config` | Apps, channels and mappings (`mediator-config/transform`) |
| `FHIR_VALIDATOR_IG` | `/config/np.core-1.0.0.tgz` | NP Core package for the built-in validator |
| `VALIDATOR_URL` | `http://127.0.0.1:8081/validateResource` | Built-in validator |
| `OPENHIM_API_URL` | `https://openhim-core:8080` | OpenHIM Core API |
| `OPENHIM_USERNAME` | `mediators@openhim.local` | Dedicated OpenHIM mediator user (not root) |
| `OPENHIM_PASSWORD` | Empty | See "Values that must be set in every mediator environment file" |
| `OPENHIM_TRUST_SELF_SIGNED` | `true` | Trust self-signed API certificate |
| `KEYCLOAK_JWKS_URI` | `http://keycloak:8080/realms/openhie/protocol/openid-connect/certs` | Verifies the forwarded client tokens |
| `IDENTITY_PATIENT_URL` | `http://identity-mediator:4002/fhir/Patient` | Where Patients go |
| `HAPI_FHIR_URL` | `http://fhir:8080/fhir` | Where the other entries go |

The transform mediator's apps (`cdrs-v1`, `fhir-bundle-v1`) are configuration files in `mediator-config/transform/`. A change takes effect with `docker compose up -d --force-recreate transform-mediator`; no image rebuild is needed. The validator loads terminology from `tx.fhir.org` at start-up, so the container needs outbound DNS and HTTPS.

### HAPI FHIR Configuration

`hapi-config/application.yaml` is mounted into the `fhir` container, together with `hapi-config/np.core-1.0.0.tgz`. The settings in "Required HAPI settings" are required.

**Required HAPI settings**

| Setting | Reason |
| --- | --- |
| `implementationguides.np_core.installMode: STORE_AND_INSTALL` | Stores the IG's CodeSystems and ValueSets as resources |
| `spring.jpa.properties.hibernate.search.*` (Lucene on volume `hapi-lucene-data`) | Needed to expand NP Core address ValueSets; without it every Nepal address is rejected (`HAPI-3004`) |
| `validation.requests_enabled: true` | Enforces NP Core profiles on every write |
| `reuse_cached_search_results_millis: 0` | Prevents a cached search from dropping other hospitals' MRNs |
| `custom-bean-packages: np.openhie.hapi`, `custom-interceptor-classes: np.openhie.hapi.AccessInterceptor` | Loads the access-rules module |
| `max_page_size: 100` | Caps search pages |

### Credentials

**Credentials and where they are maintained**

| Credential | Location | Action at handover |
| --- | --- | --- |
| OpenHIM root password | OpenHIM (MongoDB) | Change from the vendor default at first login ("Step 5: First OpenHIM Login and Mediator User"); used only by operators and `onboard-client.sh` |
| OpenHIM mediator user `mediators@openhim.local` | OpenHIM (MongoDB); `OPENHIM_PASSWORD` in `env/identity-mediator.env` and `env/transform-mediator.env` | Created at first login with a strong password ("Step 5: First OpenHIM Login and Mediator User") |
| Keycloak bootstrap administrator | `KEYCLOAK_ADMIN_PASSWORD` in `.env` | Required value, no default; set before the first start |
| Keycloak client administrator (`hie-client-admin`) | Keycloak realm `openhie` | Create with a strong password ("Step 7: Keycloak Realm and Client Administrator") |
| PostgreSQL roles | `HAPI_DB_PASSWORD`, `KEYCLOAK_DB_PASSWORD`, `IDENTITY_DB_PASSWORD` in `.env` | Required values, no defaults; set before the first start |
| Client private keys | `keys/<client-id>.key.pem` on the operator host | Facility keys: transfer to the client securely, then delete locally. `identity-mediator` and `onboarding` keys stay on the host; the `admin-portal` key goes to the portal BFF. |

> Important: `.env`, `env/*.env` and `keys/` contain secrets. They are ignored by Git and must never be committed or copied into tickets or chat.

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

![Identity database entity relationship diagram](diagrams/database-erd.png)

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
