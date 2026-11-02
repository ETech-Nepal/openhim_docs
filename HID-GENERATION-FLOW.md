# Nepal Health ID: Generation and Identity Resolution

## Introduction

### Purpose

This specification defines the Nepal Health ID used by the Patient Record System (PRS): its format, check-digit algorithm, generation and validation, its relationship to the Master Patient Index (MPI) golden record, the matching rules that decide whether two submissions are the same person, and the effect of a duplicate merge. It addresses the ToR milestone "Health ID Algorithm and Matching Rules Design", whose acceptance criterion is a Health ID design specification.

### Basis

The specification describes the behaviour of the identity mediator after the restructure of October 2026. The algorithm is implemented in `services/identity-mediator/src/patient/healthId.ts`, the Health ID register in `services/identity-mediator/src/db/healthIds.ts`, and identity resolution in `services/identity-mediator/src/patient/register.ts` (repository `openhie`; release commit to be confirmed). Earlier documents in `openhim_docs` describe a superseded 10-digit format and older identifier systems; this specification supersedes them.

## Identifiers

Every registered person carries two platform identifiers, kept one-to-one.

**Platform patient identifiers**

| Identifier | FHIR system | Created by | Role |
| --- | --- | --- | --- |
| Nepal Health ID | `http://fhir.digitalhealth.gov.np/core/NamingSystem/nepal-health-id` | Identity mediator (`health_ids` register) | Human-facing lifetime number; key for the Patient in HAPI |
| JeMPI golden UID | `http://mohp.gov.np/fhir/NamingSystem/jempi-golden-uid` | JeMPI (`/crRegister` response) | Machine-side identity key, for example `0x218` |

The identity mediator is the only issuer of Health IDs. It keeps every ID it has issued in its `health_ids` table, and JeMPI stores the ID as the golden record's `auxId`, so that it is returned when the same person is registered again. The one-to-one mapping is a database constraint: `health_id` is the primary key and `golden_uid` is unique. Every Patient write in the platform goes through the identity mediator; HAPI FHIR refuses Patient writes from any other client, so JeMPI, the register and HAPI cannot drift apart. Client-supplied values for either identifier are discarded. A Health ID sent by a client is checked: it must be one the register issued (`422` otherwise), it must belong to the person JeMPI matches (`409` otherwise), and a retired one is refused with `409` naming its replacement.

**FHIR representation of the Health ID**

| Element | Value |
| --- | --- |
| `use` | `official` |
| `type.coding` | `http://fhir.digitalhealth.gov.np/core/CodeSystem/np-core-identifier-type`, code `health-id`, display `Nepal Health ID` |
| `system` | `http://fhir.digitalhealth.gov.np/core/NamingSystem/nepal-health-id` |
| `value` | The Health ID, for example `FH9634402` |

## Health ID Format and Algorithm

### Format

**Health ID format**

| Property | Value |
| --- | --- |
| Pattern | `LLDDDDDDC`: 2 uppercase letters, 6 digits, 1 check digit; regular expression `^[A-Z]{2}\d{7}$` |
| Length | 9 characters |
| Content | Random, from a cryptographically secure generator (`crypto.randomInt`); encodes no demographics, facility or date |
| Capacity | 26 x 26 x 10^6 = 676,000,000 bodies (derived from the format) |
| Legacy format | 11 digits (`^\d{11}$`) with a valid Damm check digit over all 11 digits; still accepted on input |
| Example | `FH9634402` |

### Check Digit

The check digit is computed with the Damm algorithm, which uses a 10 x 10 totally anti-symmetric quasigroup table with a zero diagonal ("Damm operation table T (row = interim, column = digit)"). Before the calculation, each letter of the body is encoded as two decimal digits, `A=00` to `Z=25`. For example, the body `FH963440` is encoded as `0507963440`.

Calculation:

1. Encode the 8-character body as 10 digits (two per letter, then the six digits).
2. Set `interim = 0`. For each digit `d` in order, set `interim = T[interim][d]`.
3. The check digit is the final `interim`.

Validation repeats the calculation over the encoded body followed by the check digit; the Health ID is valid when the result is `0`.

**Damm operation table T (row = interim, column = digit)**

| T | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 3 | 1 | 7 | 5 | 9 | 8 | 6 | 4 | 2 |
| 1 | 7 | 0 | 9 | 2 | 1 | 5 | 4 | 8 | 6 | 3 |
| 2 | 4 | 2 | 0 | 6 | 8 | 7 | 1 | 3 | 5 | 9 |
| 3 | 1 | 7 | 5 | 0 | 9 | 8 | 3 | 4 | 2 | 6 |
| 4 | 6 | 1 | 2 | 3 | 0 | 4 | 5 | 9 | 7 | 8 |
| 5 | 3 | 6 | 7 | 4 | 2 | 0 | 9 | 5 | 8 | 1 |
| 6 | 5 | 8 | 6 | 9 | 7 | 2 | 0 | 1 | 3 | 4 |
| 7 | 8 | 9 | 4 | 5 | 3 | 6 | 2 | 0 | 1 | 7 |
| 8 | 9 | 4 | 3 | 8 | 6 | 1 | 7 | 2 | 0 | 5 |
| 9 | 2 | 5 | 8 | 1 | 4 | 3 | 6 | 7 | 9 | 0 |

Reasons for choosing Damm, as recorded in the source design documents: over a digit string it detects every single-digit error and every adjacent transposition with one table, and a mistyped Health ID can be rejected without a database lookup.

> Note: These detection guarantees apply to the encoded digit string. A mistyped letter changes a two-digit pair in the encoding, which is not covered by the single-digit guarantee. The detection rate for letter errors has not been assessed in the supplied sources.

### Generation

1. Draw 2 random letters (A to Z) and 6 random digits with `crypto.randomInt`.
2. Append the Damm check digit.
3. Reserve it: `INSERT INTO health_ids (health_id, status) VALUES (<candidate>, 'reserved') ON CONFLICT DO NOTHING`. If the ID already exists, repeat from step 1, up to 5 attempts.
4. If all 5 attempts collide, allocation fails: the request is refused with `502`, and nothing is registered in JeMPI or written to HAPI. An unchecked Health ID is never issued.

**Health ID register (`health_ids`, database `identity`)**

| Column | Rule |
| --- | --- |
| `health_id` | Primary key: one ID can never go to two people |
| `golden_uid` | Unique: one ID per JeMPI golden record |
| `status` | `reserved` (registration in progress), `active`, `retired` |
| `replaced_by` | On a retired ID, the survivor's ID after a merge |
| `created_at` | Time of issue |

A reservation that is not used (the person already has a Health ID, or the registration fails) is released. Retired IDs stay in the table and are never reissued. Before go-live on a stack that already holds Patients, every Health ID already in HAPI is loaded into the register (`backfill-health-ids.js`).

> Note: With 676 million possible bodies, the chance that a new candidate collides grows with the registered population (about 4.5% per attempt at 30 million people). Regeneration absorbs this; the capacity should be reviewed if the population approaches a large fraction of the space.

### Verified Test Vectors

**Unit test vectors (`test/healthId.test.ts`)**

| Input | Expected |
| --- | --- |
| Encode `AA481242` | `0000481242` |
| Encode `BZ000000` | `0125000000` |
| Check digit of `AA481242` | `3`, so `AA4812423` is valid |
| `AA4812424` | Invalid (wrong check digit) |
| `Aa4812423`, `A14812423`, `AA481242` | Invalid (format) |
| `1234567890` plus its Damm digit | Valid legacy Health ID |

## Identity Resolution

For every Patient received through `POST /fhir/Patient`, a Patient entry in a `POST /fhir` Bundle, or a CDRS row on `/transform/cdrs`:

1. **Scope MRNs.** An MRN on the shared `hospital-mrn` system is moved to the caller's system `…/hospital-mrn/<NHFR>` with type `MR`; another facility's MRN system is refused (`403`). The caller is the verified token's client.
2. **Check a client-supplied Health ID** against the register, as described in "Identifiers".
3. **Reserve a candidate Health ID** in the register ("Health ID Format and Algorithm").
4. **Register with JeMPI.** `POST /crRegister` with `candidateThreshold: 0.9`, the demographics in "FHIR to JeMPI demographic mapping", and the candidate as `auxId`. JeMPI's demographics are updated with the incoming values. The response gives the golden record: new, linked probabilistically, or matched deterministically.
5. **Bind the Health ID.** A golden record that already has an active Health ID keeps it, and the reservation is released (a returning person keeps the Health ID). A new golden record binds the reservation (`reserved` becomes `active`). If two hospitals register the same new person at the same moment, the unique `golden_uid` lets only one bind; the other reuses that ID.
6. **Stamp the Patient** with `nepal-health-id`, `jempi-golden-uid` and the `source-facility` tag.
7. **Store.** The existing Patient is read by Health ID; if the read fails, stop with `502`. An existing Patient keeps every other hospital's MRN and its first `managingOrganization`, and is written with `PUT Patient/<id>` and `If-Match` on the version read, so a concurrent change is answered `409` instead of being overwritten. A new person is created with `If-None-Exist` on the Health ID. The identity mediator writes with its own client token; the caller's token must carry `system/Patient.c` (new person) or `system/Patient.u` (existing person).

**FHIR to JeMPI demographic mapping**

| JeMPI field | FHIR source |
| --- | --- |
| `givenName`, `familyName` | `name` (official, else first) |
| `gender` | `gender` |
| `dob` | `birthDate` without dashes |
| `phoneNumber` | First `telecom` of system `phone` |
| `city` | `address[0].city` |
| `nationalId` | National ID (`http://donidcr.gov.np`), else HIB insurance number (`http://hib.gov.np`) |
| `sourceId.facility` | Authenticated client (NHFR code) |

**Failure behaviour**

| Failure | Result |
| --- | --- |
| JeMPI unreachable or timed out | `502` OperationOutcome; nothing written to HAPI |
| No golden UID returned | `502` `no goldenUid returned` |
| No unique Health ID after 5 attempts | `502` `Could not allocate a unique Health ID after 5 attempts`; nothing registered or written |
| Existing Patient cannot be read | `502`; nothing written |
| Health ID in JeMPI registered to another person | `409`; nothing written |
| Same new person registered concurrently and binding lost twice | `409`; resend |
| Patient changed by a concurrent request | `409`; resend |
| Client-supplied Health ID not issued by the register | `422` |
| Client-supplied Health ID retired, or belonging to another person | `409`, naming the replacement or the matched Health ID |
| HAPI write fails | `502` with the HAPI status |

## Matching Rules

### Registration (JeMPI)

A new submission joins an existing golden record without scoring when either deterministic rule holds:

1. `eq(national_id)`
2. `eq(given_name) and eq(family_name) and eq(dob) and eq(phone_number) and eq(gender)`

Otherwise JeMPI links probabilistically when the best candidate scores at least 0.9 (`JEMPI_CANDIDATE_THRESHOLD`), or creates a new golden record. The rules and the m and u weights are in `jempi-config/config-reference-link-dp.json`.

> Important: An exact name and phone match with no date of birth or national ID scores about 0.6 to 0.7, below 0.9, so each such visit creates a new golden record and a new Health ID. The duplicate review ("Reviewing Duplicate Patients") finds these pairs. Send the date of birth whenever the source has it.

### Duplicate Review (Identity Mediator)

**Duplicate review scoring**

| Aspect | Rule |
| --- | --- |
| Blocking | JeMPI `/customSearch/golden` with the configured blocking rule: given and family name, given name and date of birth, family name and date of birth, phone, or national ID |
| Scoring | Fellegi-Sunter with the deployed JeMPI m and u weights; agreement adds `log2(m/u)`, disagreement adds `log2((1-m)/(1-u))`; normalised over compared fields |
| Comparison | `dob`, `national_id`, `phone_number` exact; names, gender and city Jaro-Winkler (agreement at 0.92 or above) |
| Missing values | Skipped, not scored as disagreement; placeholder phones count as missing |
| Discriminating field | A pair must agree on at least one of `dob`, `national_id`, `phone_number` |
| Bands | Below 0.65 not queued; 0.65 to below 0.75 `possible`; 0.75 and above `likely` |
| Decision | Always human; nothing is merged automatically |

## Effect of a Merge on the Health ID

When an administrator merges two golden records:

1. The review task is locked (`SELECT … FOR UPDATE NOWAIT`) for the whole merge, so no second merge or dismissal of the pair can run. Both Health IDs are read before any change, because JeMPI deletes the losing golden record when its last interaction leaves.
2. JeMPI relinks each of the loser's interactions to the survivor.
3. In HAPI, clinical records move to the surviving Patient; the loser's other-hospital MRNs are copied to it; the survivor gets `link: replaces`. Both Patients are written with `If-Match`.
4. The losing Patient is kept with `active: false` and `link: replaced-by`. Its Health ID and golden UID are not copied to the survivor, so a search on the retired Health ID returns only the retired record, which forwards to the survivor. Clinical records are moved once more, so records written during the merge also reach the survivor.
5. In the register, the loser's Health ID becomes `retired` with `replaced_by` set to the survivor's ID. It is never reissued, and a client that sends it is told the replacement.
6. New clinical records that still name the retired Patient are rewritten to the survivor by HAPI before storage.

The survivor keeps exactly one Health ID. No split operation exists; a wrong merge must be corrected by hand.

## Verification

**Verified Health ID outcomes**

| Case | Result | Evidence |
| --- | --- | --- |
| New person | New golden record and Health ID `FH9634402` | 15, 27 |
| Same visit re-sent | Same Patient and Health ID | 16 |
| Same person at another hospital | Same golden record and Health ID; both MRNs kept | 18 |
| Same national ID re-registered | Same Patient id and Health ID (`200`) | 35, 36 |
| Merge | Loser's Health ID retired, survivor's Health ID kept | 54 |
