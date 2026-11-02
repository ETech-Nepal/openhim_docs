# 10. Databases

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
