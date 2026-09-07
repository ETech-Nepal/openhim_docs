# 12 — Patient ID Generation (Nepal Health ID)

The "patient ID" in this system is the **Nepal Health ID** — an 11-digit opaque
number a patient carries for life. It is the human-facing identifier and also the
key the mediator uses for the idempotent HAPI upsert.

> Terminology: this document and [13 — HID generation](13-hid-generation.md)
> describe the **same** identifier from two angles. "Health ID", "Nepal Health
> ID", "NHID" and (informally) "HID" all mean the value produced by
> `generateHealthId()`. The distinct second identifier is the **JeMPI golden
> UID** — see doc 13 §5.

## 1. What it is

Source: `mediator/src/fhir/healthId.js` (header + code).

- **10 random digits**, first digit 1–9 (fixed length, no leading zero).
- **+1 Damm check digit** (total length 11).
- Encodes **nothing** about the patient — no DOB, gender, or facility. Privacy by
  design: leaking the number alone reveals nothing.
- FHIR: `Patient.identifier` with system
  `http://mohp.gov.np/fhir/NamingSystem/nepal-health-id`. `Patient.id` stays a
  HAPI-assigned UUID (`server_id_strategy: uuid`).

## 2. Algorithm

### 2.1 Random base — `randomBase()`

```
first digit  = 1 + floor(random()*9)        # 1..9
next 9 digits = floor(random()*10)           # 0..9
```

`BASE_DIGITS = 10`. Uses `Math.random()` — **not** a CSPRNG. See §7.

### 2.2 Damm check digit — `dammCheck(body)`

Totally anti-symmetric quasigroup, 10×10 table `T` (diagonal all zero), from Damm
(2004):

```js
let interim = 0;
for (const ch of String(body)) interim = T[interim][Number(ch)];
return interim;                       // the check digit 0..9
```

`generateHealthId()` returns `base + String(dammCheck(base))`.

### 2.3 Validation — `dammValid(num)` / `isValidHealthId(value)`

```
dammValid(num):  run the same fold over body+checkdigit → true iff interim === 0
isValidHealthId(value):  string, matches ^\d{11}$, and dammValid(value)
```

### 2.4 Why Damm, not Luhn

Damm catches **every** single-digit error and **every** adjacent transposition
(e.g. `07`↔`70`, twin-digit errors like `11`↔`22`) with one table, no
permutations, no inverse. Luhn misses twin-digit swaps
(`healthId.js` header comment). A mistyped ID is rejected client-side with no DB
lookup.

## 3. Trigger → response (full trace)

| Step | Code | Detail |
|---|---|---|
| **Request** | — | `POST /fhir/Patient` (or a Bundle with Patient entries) to OpenHIM `:5000`, `Authorization: Bearer <JWT>` |
| **Auth + route** | OpenHIM Core | verify JWT vs `realm-public.pem`; map `sub`→Client; match channel `^/fhir(/.*)?$`; inject `X-OpenHIM-ClientID` |
| **Handler** | `mediator/src/handlers/patient.js` `patientHandler` | reads `req.body`, `clientId = req.headers['x-openhim-clientid']` |
| **Identity resolve** | `mediator/src/fhir/patientIdentity.js` `resolvePatientIdentity()` | ↓ |
| 1. candidate Health ID | `patientIdentity.js:22-25` | if the incoming Patient already carries a **valid** `nepal-health-id` identifier (`isValidHealthId`), reuse it; else `mintUniqueHealthId()` |
| 2. mint unique | `patientIdentity.js` `mintUniqueHealthId()` | up to 5 attempts: `generateHealthId()` → `GET /Patient?identifier=nepal-health-id|<candidate>&_count=1`; accept the first with no match. On search error, accept the candidate (the conditional update would 412 on a real dup anyway) |
| 3. JeMPI register | `providers/jempiProvider.js` `registerInteraction(patient, candidateHealthId, clientId)` | `POST /crRegister` with `auxId = candidateHealthId`; on dup, `crCandidates` reads back the golden's stored `auxId` |
| 4. choose Health ID | `patientIdentity.js:33` | `healthId = isValidHealthId(link.healthAux) ? link.healthAux : candidateHealthId` — **reuse JeMPI's stored Health ID** for a returning person |
| 5. stamp identifiers | `patientIdentity.js:34-38` | drop any existing `nepal-health-id` / `jempi-golden-uid`; append `jempi-golden-uid = link.goldenUid`; append `nepal-health-id = healthId`; `delete patient.id` |
| 6. provenance | `patientIdentity.js:40-41`, `fhir/provenance.js` | `meta.tag`: `jempi-interaction-uid` (if any) + `source-facility` (resolved facility) |
| 7. read-before-merge | `patientIdentity.js:43-53` | `GET /Patient?identifier=nepal-health-id|<healthId>` → if a record exists, union its identifiers into the incoming Patient (`mergeIdentifiers`): other facilities' hospital-MRNs are carried forward; for every other system the incoming payload is authoritative |
| **Upsert** | `patient.js:31`, `fhir/hapiClient.js` `conditionalUpdate()` | `PUT /Patient?identifier=<sys>|<healthId>` with the id stripped. HAPI: create with a new UUID if nothing matches, update the single match in place, or 412 if two match — race-safe, keeps `Patient.id` opaque |
| **Response** | `patient.js:44-46`, `lib/orchestration.js` | OpenHIM envelope wrapping the HAPI Patient body + the orchestration list; content type `application/json+openhim` so OpenHIM unwraps it |

Bundle path: `mediator/src/handlers/bundle.js` calls the **same**
`resolvePatientIdentity()` per Patient entry, then rewrites each Patient entry's
`request` to `{ method: 'PUT', url: 'Patient?identifier=nepal-health-id|<id>' }`
and posts the whole Bundle to HAPI as one transaction. Clinical entries are
stamped with the Patient's provenance **only when the Bundle has exactly one
Patient** (otherwise attribution is ambiguous).

## 4. Uniqueness & collision handling

| Mechanism | Where |
|---|---|
| Pre-check | `mintUniqueHealthId`: `GET /Patient?identifier=nepal-health-id|<candidate>` up to 5× |
| Authoritative guard | `conditionalUpdate` `PUT /Patient?identifier=...`: HAPI 412 if two records already carry the id; a first-time collision just updates the existing one (idempotent) |
| Reuse over collision | a returning person gets their **existing** Health ID back from JeMPI's `auxId` — no new mint |
| Probability | 10 random digits ⇒ ~9×10⁹ space; a collision across a national population is "vanishingly rare" (`DEMO.md`), and even then the conditional update is safe |

No explicit DB transaction is used — the conditional `PUT` is the atomic unit.

## 5. Failure behaviour

| Failure | Result |
|---|---|
| JeMPI register fails / no golden UID | `502` OperationOutcome, **no HAPI write**, Health ID not persisted |
| Uniqueness search errors | candidate accepted (conditional update still protects) |
| Conditional update fails (e.g. 412, HAPI down) | `502` with the HAPI status + body slice; orchestration recorded |
| Incoming Patient carries an invalid `nepal-health-id` | ignored; a fresh one is minted |

## 6. Standalone demo

```bash
docker exec mediator node -e "
import('./src/fhir/healthId.js').then(m => {
  const id = m.generateHealthId();
  console.log(id, '| Damm-valid:', m.isValidHealthId(id));
});"
```

`DEMO.md` "Show it standalone".

## 6a. Planned change — alphanumeric format (NOT yet implemented)

`docs/superpowers/plans/2026-08-28-alphanumeric-health-id-damm-plan.md` proposes
issuing new IDs as `AA481242 3` (two uppercase letters + six digits + a Damm
check digit computed over an `A→00 … Z→25` numeric mapping), while still
accepting legacy 11-digit numeric IDs. **As of this documentation the code in
`mediator/src/fhir/healthId.js` is still purely numeric 11-digit** — everything
in this document describes the current behaviour. The plan also flags an open
MoHP decision (deployed Damm table gives check digit `3`, not the brief's `6`).

## 7. Notes & call-outs

- **`Math.random()`, not a CSPRNG** (`healthId.js` `randomBase()`). The value is
  opaque and Damm-checked, but it is not cryptographically unpredictable.
  **Recommended production:** switch to `crypto.randomInt`. **Requires
  confirmation** whether unpredictability is a requirement here.
- The Health ID is **minted by the mediator**, not by JeMPI. JeMPI only *stores*
  it (as `auxId`) so it round-trips on re-registration. The 1:1 Health ID ↔
  golden UID mapping is maintained by the mediator, not enforced by either store.
- HAPI `client_id_strategy: ANY` exists so an all-numeric client id is legal;
  the current code uses a conditional update rather than `PUT /Patient/{id}`,
  keeping `Patient.id` a UUID.

## 8. Flow diagram

```mermaid
flowchart TD
    A[POST /fhir/Patient via OpenHIM] --> B{incoming nepal-health-id valid?}
    B -- yes --> C[reuse it as candidate]
    B -- no --> D[mintUniqueHealthId: generateHealthId + up to 5x HAPI existence check]
    C --> E[JeMPI POST /crRegister  auxId = candidate]
    D --> E
    E --> F{golden UID resolved?}
    F -- no --> G[502 OperationOutcome, no write]
    F -- yes --> H{JeMPI has stored auxId healthAux valid?}
    H -- yes --> I[healthId = healthAux  reuse existing]
    H -- no --> J[healthId = candidate  new person]
    I --> K[stamp identifiers: jempi-golden-uid + nepal-health-id; delete Patient.id]
    J --> K
    K --> L[stamp meta.tag: jempi-interaction-uid + source-facility]
    L --> M[GET /Patient?identifier=nepal-health-id|healthId  read-before-merge]
    M --> N[union prior facilities' hospital-MRNs into incoming Patient]
    N --> O[PUT /Patient?identifier=nepal-health-id|healthId  conditional update]
    O --> P{HAPI ok?}
    P -- no --> Q[502 with HAPI status + body]
    P -- yes --> R[OpenHIM envelope: HAPI Patient + orchestrations → caller]
```
