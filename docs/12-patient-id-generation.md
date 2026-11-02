# 12. Nepal Health ID Generation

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

## Effect of a Merge on the Health ID

When an administrator merges two golden records:

1. The review task is locked (`SELECT … FOR UPDATE NOWAIT`) for the whole merge, so no second merge or dismissal of the pair can run. Both Health IDs are read before any change, because JeMPI deletes the losing golden record when its last interaction leaves.
2. JeMPI relinks each of the loser's interactions to the survivor.
3. In HAPI, clinical records move to the surviving Patient; the loser's other-hospital MRNs are copied to it; the survivor gets `link: replaces`. Both Patients are written with `If-Match`.
4. The losing Patient is kept with `active: false` and `link: replaced-by`. Its Health ID and golden UID are not copied to the survivor, so a search on the retired Health ID returns only the retired record, which forwards to the survivor. Clinical records are moved once more, so records written during the merge also reach the survivor.
5. In the register, the loser's Health ID becomes `retired` with `replaced_by` set to the survivor's ID. It is never reissued, and a client that sends it is told the replacement.
6. New clinical records that still name the retired Patient are rewritten to the survivor by HAPI before storage.

The survivor keeps exactly one Health ID. No split operation exists; a wrong merge must be corrected by hand.

## F5 Nepal Health ID Generation and Register

**Function record F5**

| Field | Value |
| --- | --- |
| Function name | Nepal Health ID generation and register |
| Purpose | Produce a unique, opaque, typo-resistant national patient identifier, and keep the record of every ID issued |
| Actors or users | Identity mediator (F4, F8) |
| Preconditions | PostgreSQL database `identity` |
| Inputs | None (generation); a client-supplied Health ID (check) |
| Processing or behaviour | Generate 2 random uppercase letters and 6 random digits with `crypto.randomInt` and append the Damm check digit; reserve the candidate in `health_ids` (`INSERT … ON CONFLICT DO NOTHING`); on a collision regenerate, up to 5 attempts. Bind the reservation to the golden record, or release it when the person already has an ID. On a merge, retire the loser's ID with `replaced_by`. |
| Outputs | A Health ID such as `FH9634402`, stored in the register, as the Patient identifier and as JeMPI `auxId` |
| Business rules | The Health ID encodes no demographics. Only the identity mediator issues it; the register is the only issuer. `health_id` is the primary key and `golden_uid` is unique, so one ID never goes to two people and one person never gets two IDs, even under concurrent registration. Retired IDs are never reissued. A client-supplied Health ID must be one the register issued (`422`), belong to the matched person (`409`), and not be retired (`409` with the replacement). |
| Validation rules | Current format: 2 letters, 6 digits, 1 Damm check digit over the body with letters encoded `A=00` to `Z=25` (`FH963440` is encoded as `0507963440`). Legacy format: 11 digits with a valid Damm check digit. |
| Dependencies | PostgreSQL `identity` |
| Exceptions | Allocation fails closed: if all 5 candidates collide, the request is refused with `502` and nothing is registered in JeMPI or HAPI. An unchecked Health ID is never issued. |
| Related APIs | `POST /fhir/Patient`; indirectly `POST /fhir`, `POST /transform/cdrs` |
| Status | Implemented and verified (identity mediator tests: forced collisions, 5 collisions give `502` with no JeMPI or HAPI write, concurrent registrations of one golden record get one ID) |
| Source | `services/identity-mediator/src/patient/healthId.ts`, `src/db/healthIds.ts` |

FHIR representation: system `http://fhir.digitalhealth.gov.np/core/NamingSystem/nepal-health-id`, `use: official`, `type` = `np-core-identifier-type#health-id`.

> Note: Before go-live on a stack that already holds Patients, `backfill-health-ids.js` loads every Health ID already in HAPI into the register, so no existing ID can be issued again.
