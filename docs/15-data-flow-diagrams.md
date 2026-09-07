# 15 — Data Flow Diagrams

DFD notation (not architecture notation): **external entities** = squared nodes,
**processes** = rounded, **data stores** = `[( )]`. Arrows are labelled data
flows.

---

## Level 0 — Context

```mermaid
flowchart LR
    EMR["Hospital EMR"]
    CDRS["CDRS dump script"]
    ADMINU["Data-quality admin"]
    PATIENT["Patient (via portal BFF)"]
    KC["Keycloak IdP"]
    JEMPI["JeMPI MPI (external)"]

    SYS(("OpenHIE Exchange<br/>(OpenHIM + mediators + HAPI)"))

    EMR -->|"FHIR Patient/Encounter/... + JWT"| SYS
    SYS -->|"persisted resource + Health ID + golden UID"| EMR
    CDRS -->|"raw CDRS encounter row + JWT"| SYS
    SYS -->|"Bundle result"| CDRS
    ADMINU -->|"review / merge / dismiss decision"| SYS
    SYS -->|"duplicate queue + scored evidence"| ADMINU
    PATIENT -->|"X-Patient-Token"| SYS
    SYS -->|"aggregate clinical summary (no ids)"| PATIENT
    KC -->|"RS256 public key / tokens"| SYS
    SYS <-->|"crRegister / crCandidates / relink / customSearch"| JEMPI
```

---

## Level 1 — Major processes

```mermaid
flowchart TB
    EMR["Hospital EMR"]
    CDRS["CDRS dump script"]
    ADMINU["Admin"]
    PATIENT["Patient portal BFF"]
    KC["Keycloak"]
    JEMPI["JeMPI"]

    P1(("1.0 Authenticate & route<br/>(OpenHIM Core)"))
    P2(("2.0 Convert intake<br/>(fhir-intake-mediator)"))
    P3(("3.0 Resolve identity & persist<br/>(mediator)"))
    P4(("4.0 Pass-through resource<br/>(mediator)"))
    P5(("5.0 Duplicate review & merge<br/>(admin-mediator)"))
    P6(("6.0 Patient summary<br/>(patient-portal-mediator)"))

    DS1[("D1 OpenHIM Mongo<br/>clients/channels/transactions")]
    DS2[("D2 HAPI Postgres<br/>FHIR resources")]
    DS3[("D3 admin_review Postgres<br/>review_tasks")]
    DS4[("D4 JeMPI Dgraph<br/>golden records/interactions")]

    EMR -->|"JWT + FHIR"| P1
    CDRS -->|"JWT + raw row"| P1
    ADMINU -->|"JWT/Basic + decision"| P1
    PATIENT -->|"Basic + X-Patient-Token"| P1
    KC -->|"realm public key"| P1
    P1 -->|"transaction + orchestrations"| DS1
    P1 -->|"raw row + X-OpenHIM-ClientID"| P2
    P1 -->|"Patient write"| P3
    P1 -->|"other resource / GET"| P4
    P1 -->|"review request"| P5
    P1 -->|"summary request"| P6

    P2 -->|"GET Organization?identifier=nhfr|.."| P4
    P2 -->|"Patient+Encounter Bundle"| P3

    P3 <-->|"crRegister / crCandidates"| DS4
    P3 -->|"mint/reuse Health ID"| P3
    P3 -->|"conditional PUT Patient / Bundle"| DS2
    P4 -->|"POST/GET FHIR"| DS2

    P5 <-->|"gidsAll / customSearch / expandedGolden / relink"| DS4
    P5 -->|"reconcile: move refs, retire loser"| DS2
    P5 <-->|"upsert / claim / resolve task"| DS3
    P5 -->|"queue + evidence"| ADMINU

    P6 -->|"GET Patient?identifier=jempi-golden-uid|.. + fan-out"| DS2
    P6 -->|"summary (no ids)"| PATIENT
    P3 -->|"result"| EMR
```

---

## Level 2 — Patient registration (process 3.0)

```mermaid
flowchart TB
    IN["Patient write (from OpenHIM)<br/>+ X-OpenHIM-ClientID"]
    JEMPI["JeMPI"]
    DS2[("HAPI Postgres")]

    A(("3.1 pick candidate Health ID<br/>reuse valid incoming id, else generateHealthId + Damm"))
    B(("3.2 uniqueness check<br/>GET /Patient?identifier=nepal-health-id|candidate x5"))
    C(("3.3 JeMPI register<br/>POST /crRegister  auxId=candidate"))
    D(("3.4 resolve golden on dup<br/>POST /crCandidates"))
    E(("3.5 choose Health ID<br/>reuse JeMPI auxId if valid, else candidate"))
    F(("3.6 stamp identifiers<br/>+jempi-golden-uid +nepal-health-id; delete id"))
    G(("3.7 resolve facility + stamp provenance<br/>meta.tag source-facility / jempi-interaction-uid"))
    H(("3.8 read-before-merge<br/>GET /Patient?identifier=nepal-health-id|healthId"))
    I(("3.9 union prior facilities' hospital-MRNs"))
    J(("3.10 conditional update<br/>PUT /Patient?identifier=nepal-health-id|healthId"))
    K["OpenHIM envelope + orchestrations → caller"]

    IN --> A --> B --> C
    C -->|"golden UID"| E
    C -->|"exists / 409, no UID"| D --> E
    E --> F --> G --> H
    B <--> DS2
    C <--> JEMPI
    D <--> JEMPI
    H <--> DS2
    H --> I --> J --> K
    J <--> DS2
    C -->|"no golden UID"| ERR["502 OperationOutcome (no write)"]
```

---

## Level 2 — CDRS intake (process 2.0)

```mermaid
flowchart TB
    IN["POST /ingest (from OpenHIM)<br/>Content-Type + X-OpenHIM-ClientID (NHFR code)"]
    P3["3.0 mediator (orchestrator)"]

    CT(("2.1 classify Content-Type<br/>application/json → raw; application/fhir+json → fhir; else 415"))
    G403(("2.2 require X-OpenHIM-ClientID<br/>else 403"))
    V(("2.3 validate CDRS row (zod)<br/>required fields, sex enum, dates, imis 9-digit; else 400"))
    ORG(("2.4 resolve facility<br/>GET /fhir/Organization?identifier=nhfr|clientID  (exactly 1, else 422)"))
    MAP(("2.5 map to transaction Bundle<br/>Patient (imis→BIMA, hospno→hospital-mrn+assigner) + Encounter (dept class C/E/N, +05:45, ifNoneExist=encounter-number)"))
    FV(("2.6 validate FHIR input<br/>resourceType allowlist / Bundle type transaction|batch; else 400"))
    FWD(("2.7 forward to mediator:4000<br/>unwrap OpenHIM envelope, merge orchestrations"))
    OUT["one OpenHIM transaction → caller"]

    IN --> CT
    CT -->|fhir| G403 --> FV --> FWD --> P3 --> OUT
    CT -->|raw| G403 --> V --> ORG --> MAP --> FWD
    CT -->|other| E415["415"]
    ORG -->|"0 or >1"| E422["422 (nothing written)"]
```

---

## Level 2 — Duplicate detection & merge (process 5.0)

```mermaid
flowchart TB
    ADMINU["Admin"]
    JEMPI["JeMPI"]
    DS2[("HAPI")]
    DS3[("admin_review")]

    S1(("5.1 list goldens<br/>GET /gidsAll"))
    S2(("5.2 page goldens<br/>POST /expandedGoldenRecords (SCAN_PAGE_SIZE)"))
    S3(("5.3 find candidates<br/>POST /customSearch/golden ($or blocking rule)"))
    S4(("5.4 score pair<br/>Fellegi-Sunter from jempi-config m/u; exact for dob/nid/phone; skip blanks + placeholder phone"))
    S5(("5.5 gate<br/>score!=null && discriminating && band!=below"))
    S6(("5.6 upsert task<br/>ON CONFLICT keeps DISMISSED/MERGED"))
    M1(("5.7 admin opens task<br/>GET /admin/review/tasks/:id — scored evidence + HAPI encounter counts"))
    M2(("5.8 claim task (conditional)"))
    M3(("5.9 read survivor+loser Health IDs FIRST"))
    M4(("5.10 JeMPI relink each loser interaction → survivor"))
    M5(("5.11 HAPI reconcile: move refs, copy foreign identifiers, replaces/replaced-by, loser active:false"))
    M6(("5.12 resolve task MERGED / MERGE_PARTIAL / DISMISSED; purge stale OPEN tasks"))

    S1 --> S2 --> S3 --> S4 --> S5 --> S6
    S1 <--> JEMPI
    S2 <--> JEMPI
    S3 <--> JEMPI
    S6 --> DS3
    ADMINU --> M1 --> M2 --> M3 --> M4 --> M5 --> M6
    M2 <--> DS3
    M3 <--> JEMPI
    M4 <--> JEMPI
    M5 <--> DS2
    M6 --> DS3
```

---

## Level 2 — Patient search / portal summary (process 6.0)

```mermaid
flowchart TB
    BFF["Patient portal BFF"]
    DS2[("HAPI")]

    R0(("6.0 OpenHIM: authenticate portal system client (Basic, role patient-portal-clients)"))
    R1(("6.1 patientContext: verify X-Patient-Token (RS256 JWKS or HS256 dev) → goldenUid"))
    R2(("6.2 GET /Patient?identifier=jempi-golden-uid|goldenUid  (_count 50)"))
    R3(("6.3 per linked Patient: GET Encounter / DiagnosticReport / DocumentReference / Observation by subject"))
    R4(("6.4 resolve Organization display names"))
    R5(("6.5 shape: encounters+reports+results, id-free, sorted; profile merged"))
    OUT["summary → BFF"]

    BFF --> R0 --> R1 --> R2 --> R3 --> R4 --> R5 --> OUT
    R2 <--> DS2
    R3 <--> DS2
    R4 <--> DS2
```

Also `GET /patient-portal/resolve?healthId=|phone=` (system-authed, no
`X-Patient-Token`): returns `{ goldenUid, phone, displayName }` for the BFF to
send an OTP — no clinical data.
