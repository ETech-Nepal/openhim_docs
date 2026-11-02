# 11. Master Patient Index (JeMPI)

## F4 Patient Registration and Identity Resolution

**Function record F4**

| Field | Value |
| --- | --- |
| Function name | Patient registration and identity resolution |
| Purpose | Link every submitted Patient to one JeMPI golden record and one Nepal Health ID, and store it idempotently in HAPI |
| Actors or users | Transform mediator (F2, F3); any client posting to `/fhir/Patient` |
| Preconditions | JeMPI reachable at `JEMPI_BASE_URL`; HAPI available |
| Inputs | A Patient resource and the caller's verified token (facility code and scopes) |
| Processing or behaviour | The seven steps listed after this table |
| Outputs | Stored Patient with `nepal-health-id`, `jempi-golden-uid` and `source-facility` tag; `201` for a new person, `200` for a known one |
| Business rules | Every Patient write in the platform goes through this function; HAPI refuses Patient writes from any other client. Client-supplied `id` and golden UID are discarded; a client-supplied Health ID is only checked. MRNs are scoped to the caller. Every other hospital's MRN on the existing Patient is kept. `managingOrganization` stays the first registering facility. An existing Patient is updated only if it has not changed since it was read (`If-Match`). The caller needs `system/Patient.c` for a new person and `system/Patient.u` for an existing one. |
| Validation rules | JeMPI `candidateThreshold` 0.9; NP Core profile validation in HAPI |
| Dependencies | JeMPI (`/crRegister`, `/crCandidates`); HAPI (with the identity mediator's own client token); F5 |
| Exceptions | `403` scope missing or another facility's MRN system (case 37); `409` the Patient changed concurrently (resend), or a client-supplied Health ID belongs to another person or is retired; `422` NP Core violation or a client-supplied Health ID the register never issued; `502` JeMPI registration failed, no Health ID could be allocated, or the HAPI read or write failed |
| Related screens | OpenHIM Console, Transactions: orchestrations `JeMPI register`, HAPI read, HAPI update or create |
| Related APIs | `POST /fhir/Patient`, `PUT /fhir/Patient/{id}`; indirectly `POST /fhir` and `POST /transform/cdrs` |
| Status | Implemented and verified (cases 15 to 18, 35 to 37) |

Processing steps:

1. **Scope MRNs.** An MRN on the shared `hospital-mrn` system is moved to the caller's system with type `MR` and the caller's Organization as `assigner`; another facility's MRN system is refused (`403`).
2. **Check a client-supplied Health ID** against the register (F5).
3. **Reserve a candidate Health ID** in the register (F5). If none can be allocated, the request stops with `502` before JeMPI is called.
4. **Register with JeMPI.** `POST /crRegister` with `candidateThreshold: 0.9` and the demographics in "FHIR to JeMPI field mapping". The candidate Health ID is sent as `auxId`. JeMPI returns the golden record: new, linked probabilistically, or matched deterministically.
5. **Bind the Health ID.** A golden record that already has an active Health ID keeps it and the reservation is released; a new golden record binds the reservation.
6. **Stamp the Patient** with `nepal-health-id`, `jempi-golden-uid` and the `source-facility` tag.
7. **Store.** Read the existing Patient by Health ID; if the read fails, stop with `502`. For an existing Patient, keep every other hospital's MRN and `PUT Patient/<id>` with `If-Match` on the version read; a concurrent change is answered `409`. For a new person, `POST Patient` with `If-None-Exist` on the Health ID.

JeMPI registration payload (`evidence/openhim-trace-patient-new-person.json`):

```json
{
  "candidateThreshold": 0.9,
  "sourceId": { "facility": "3130400222", "patient": "" },
  "uniqueInteractionData": { "auxDateCreated": "2026-09-29T08:02:31.664Z", "auxId": "RI9408076" },
  "demographicData": {
    "givenName": "PRAMILLA", "familyName": "SYNGURUNG", "gender": "female",
    "dob": "19751102", "city": "", "phoneNumber": "9841800002", "nationalId": ""
  }
}
```

**FHIR to JeMPI field mapping**

| JeMPI field | FHIR source |
| --- | --- |
| `givenName`, `familyName` | `name` (official, else first) |
| `gender` | `gender` |
| `dob` | `birthDate` without dashes |
| `phoneNumber` | First `telecom` of system `phone` |
| `city` | `address[0].city` |
| `nationalId` | National ID (`http://donidcr.gov.np`), else HIB insurance number (`http://hib.gov.np`) |
| `sourceId.facility` | Authenticated client (NHFR code) |

### Matching Rules

A new submission joins an existing golden record without scoring when either deterministic rule in the JeMPI link configuration holds:

1. `eq(national_id)`
2. `eq(given_name) and eq(family_name) and eq(dob) and eq(phone_number) and eq(gender)`

Otherwise JeMPI links probabilistically when the best candidate scores at least 0.9, or creates a new golden record.

**Verified identity outcomes**

| Case | Result | Evidence |
| --- | --- | --- |
| New person | New golden record and Health ID; Patient `201` | 15 |
| Same visit re-sent | Same Patient; Encounter not duplicated | 16 |
| Same person, second visit | Same Patient, new Encounter | 17 |
| Same person at another hospital (same insurance number) | Same golden record and Health ID; Patient keeps both MRNs | 18 |
| Same national ID re-registered via `/fhir/Patient` | Same Patient id and Health ID (`200`) | 35, 36 |
| Patient with another hospital's MRN system | Refused (`403`) | 37 |
| Re-registered under a new hospital patient number (adapter data) | Same Patient with both MRNs | `adapter-raw-run.log` |

> Important: JeMPI scores an exact name and phone match with no date of birth or national ID at about 0.6 to 0.7, below the 0.9 link threshold. Each such visit then creates a new golden record. The duplicate review scan (F7) finds these pairs, and an administrator merges them. Send `dob` whenever the source has it.

## F7 Duplicate Candidate Scan and Scoring

**Function record F7**

| Field | Value |
| --- | --- |
| Function name | Duplicate candidate scan and scoring |
| Purpose | Find pairs of golden records that may be the same person and queue them for human review with scored evidence |
| Actors or users | Data-quality administrator through the administration portal |
| Preconditions | Admin client `admin-portal` onboarded with role `np-admin-clients`; JeMPI reachable; scoring configuration mounted at `SCORING_CONFIG_PATH` |
| Inputs | `POST /admin/review/scan` with body `{}` |
| Processing or behaviour | The seven steps listed after this table |
| Outputs | Scan counts (`scanned`, `pairsConsidered`, `queued`, `skipped`, `skippedCommonOnly`, `errors`); new `OPEN` review tasks |
| Business rules | Nothing is merged automatically. A dismissed or merged pair is never re-queued. |
| Validation rules | `REVIEW_LOW_THRESHOLD` must not exceed `REVIEW_HIGH_THRESHOLD` (start-up check) |
| Dependencies | JeMPI `/customSearch/golden` and golden record reads; PostgreSQL `identity` |
| Exceptions | Per-pair errors are reported in `errors` |
| Related screens | Administration portal: scan and review queue |
| Related APIs | `POST /admin/review/scan`, `GET /admin/review/tasks`, `GET /admin/review/tasks/{id}` |
| Status | Implemented and verified (cases 49 to 51) |

Processing steps:

1. **Blocking.** For every golden record, find candidates with JeMPI's `/customSearch/golden`, mirroring the configured probabilistic blocking rule (given and family name, given name and date of birth, family name and date of birth, phone, or national ID).
2. **Scoring.** Fellegi-Sunter with the m and u probabilities from the deployed JeMPI configuration (`jempi-config/config-reference-link-dp.json`, mounted read-only). Per field, agreement adds `log2(m/u)` and disagreement adds `log2((1-m)/(1-u))`. The total is normalised over the fields actually compared.
3. **Comparison.** `dob`, `national_id` and `phone_number` compare exactly; names, gender and city use Jaro-Winkler (agreement at 0.92 or above).
4. **Missing values** on either side are skipped, not scored as disagreement. Placeholder phones (`9800000000`, `0000000000`, `9999999999`) count as missing.
5. **Discriminating field.** A pair must agree on at least one of `dob`, `national_id`, `phone_number`; pairs agreeing only on common fields are skipped (`skippedCommonOnly`).
6. **Bands.** The score places the pair in a band ("Review score bands").

**Review score bands**

| Score | Band | Queued |
| --- | --- | --- |
| Below 0.65 | Below threshold | No |
| 0.65 to below 0.75 | `possible` | Yes |
| 0.75 and above | `likely` | Yes |

**Verified scoring results**

| Pair | Score | Band | Decision |
| --- | --- | --- | --- |
| PRAMILA and PRAMILLA SYNGURUNG, same date of birth and phone, two hospitals | 1.0 (55.0 bits) | `likely` | Merged (case 54) |
| KIRAN SYNRAI twice, same date of birth, different phone | 0.66 | `possible` | Dismissed (case 57) |

**Scoring configuration (identity mediator environment)**

| Variable | Default | Meaning |
| --- | --- | --- |
| `REVIEW_LOW_THRESHOLD` | `0.65` | Score at or above this is queued |
| `REVIEW_HIGH_THRESHOLD` | `0.75` | Score at or above this is labelled `likely` |
| `PLACEHOLDER_PHONES` | `9800000000,0000000000,9999999999` (shipped example) | Phone values treated as blank |
| `EXACT_MATCH_FIELDS` | `dob,national_id,phone_number` | Fields compared with exact equality |
| `DISCRIMINATING_FIELDS` | `dob,national_id,phone_number` | A pair must agree on at least one |
| `SCAN_ON_BOOT` | `false` | Run a scan at start-up |
| `SCAN_PAGE_SIZE` | `50` | Golden records per page |

## F8 Duplicate Merge

**Function record F8**

| Field | Value |
| --- | --- |
| Function name | Duplicate merge |
| Purpose | Combine two golden records into one identity and one clinical history |
| Actors or users | Data-quality administrator through the administration portal |
| Preconditions | Task in status `OPEN` or `MERGE_PARTIAL`; administrator has reviewed the evidence |
| Inputs | `POST /admin/review/tasks/{id}/merge` with `{"survivorUid": "<golden UID>"}` |
| Processing or behaviour | The steps listed after this table |
| Outputs | Task `MERGED` with resolution (loser and survivor UIDs, retired and surviving Health IDs, relinked interactions, moved resources); stale open tasks purged |
| Business rules | JeMPI is updated first because it is the identity source of truth. The survivor keeps exactly one Health ID; the loser's Health ID is retired in the register with `replaced_by` and never reissued. The retired Patient is kept so the old Health ID still resolves. Two administrators cannot merge or dismiss the same pair: the task is held under a row lock (`SELECT … FOR UPDATE NOWAIT`) until the result is committed, and a second request is refused with `409`. The administrator is recorded from the required `X-Admin-User` header (`^[A-Za-z0-9._@-]{1,128}$`, set by the portal BFF from its session) as `resolved_by`. |
| Validation rules | `survivorUid` must be one of the task's two golden UIDs; `X-Admin-User` is required |
| Dependencies | JeMPI `/relink`; HAPI (with the identity mediator's own client token); PostgreSQL `identity` |
| Exceptions | `400` invalid survivor, missing `X-Admin-User`, or failure before any change (`FAILED`); `404` unknown task; `409` already resolved or being resolved by another administrator; `500` `MERGE_PARTIAL` (retry completes it) |
| Related screens | Administration portal: task detail, merge confirmation |
| Related APIs | `POST /admin/review/tasks/{id}/merge`, `GET /admin/review/golden/{gid}/audit` |
| Status | Implemented and verified (cases 52 to 56; the lock is covered by the identity mediator's concurrency test against PostgreSQL) |

Merge steps:

1. Read both golden records' Health IDs before anything changes (JeMPI deletes the losing golden record once it is empty).
2. **JeMPI:** `/relink` each of the loser's interactions to the survivor. The audit trail records `update GoldenID: old(<loser>) new(<survivor>)`.
3. **HAPI:** find both Patients by Health ID, then repoint Encounter, Observation, DocumentReference, Condition and Procedure references to the survivor; copy the loser's other-hospital MRNs to the survivor (the Health ID and golden UID are not copied); add `link: replaces` on the survivor; set `active: false` and `link: replaced-by` on the loser. Both Patients are written with `If-Match`, so a concurrent change stops the step instead of being overwritten. After the loser is retired, the clinical-record move runs once more, so records written during the merge also reach the survivor. Later writes that name the retired Patient are rewritten to the survivor by HAPI (F6).
4. **Register:** the loser's Health ID becomes `retired` with `replaced_by` set to the survivor's ID.
5. If HAPI fails after JeMPI has changed, the task becomes `MERGE_PARTIAL` (HTTP 500). Retrying completes it; a retry finds the loser through its `jempi-golden-uid` when JeMPI no longer knows the golden record.

![Duplicate detection and merge process (DFD Level 2, process 5.0)](diagrams/duplicate-merge-flow.png)

*Duplicate detection and merge process (DFD Level 2, process 5.0)*

> Note: "Duplicate detection and merge process (DFD Level 2, process 5.0)" is rendered from `docs/diagrams/duplicate-merge-flow.mmd`. Its step labels agree with the steps above. It was updated for the identity mediator; the current sources are listed in "Source locations (repository `openhim` unless stated)".

> Warning: There is no automated split. A wrong merge must be corrected by hand, which is why every merge requires review and an explicit confirmation.

The merge result (case 54) lists the moved resources and the retired and surviving Health IDs.

## F9 Dismissal and Audit Trail

**Function record F9**

| Field | Value |
| --- | --- |
| Function name | Dismissal and audit trail |
| Purpose | Record that a queued pair is two different people; show JeMPI's history for a golden record |
| Actors or users | Data-quality administrator |
| Preconditions | Task in status `OPEN` (dismiss); `X-Admin-User` header |
| Inputs | `POST /admin/review/tasks/{id}/dismiss` with `{"reason": "<text>"}`; `GET /admin/review/golden/{gid}/audit` |
| Processing or behaviour | Dismiss locks the task, sets it to `DISMISSED`, and stores the reason and the administrator; audit reads JeMPI's audit entries for the golden record |
| Outputs | Task `DISMISSED`; list of audit entries with interaction, golden ID, entry text, score, linking rule and timestamp |
| Business rules | A dismissed pair is never re-queued by later scans |
| Exceptions | `400` missing `X-Admin-User`; `404` unknown task; `409` already resolved or being resolved by another administrator |
| Related APIs | `POST /admin/review/tasks/{id}/dismiss`, `GET /admin/review/golden/{gid}/audit` |
| Status | Implemented and verified (cases 56, 57) |

## Step 3a: Connect to JeMPI over WireGuard

JeMPI's API has no authentication or TLS of its own, so it is reached only through an encrypted WireGuard tunnel between the platform host and the JeMPI host.

1. Install WireGuard on both hosts (`sudo apt-get install -y wireguard`) and generate a key pair on each (`wg genkey | tee private.key | wg pubkey > public.key`).
2. Configure `wg0` on each host with its own tunnel address (for example `10.60.0.1` on the platform host and `10.60.0.2` on the JeMPI host) and the other host as its only peer. Enable it with `sudo systemctl enable --now wg-quick@wg0`.
3. On the JeMPI host, accept TCP 50000 only on `wg0` from the platform host's tunnel address, and drop it on every other interface.
4. Set `JEMPI_BASE_URL=http://10.60.0.2:50000/JeMPI` in `env/identity-mediator.env`.

Verification: `curl http://10.60.0.2:50000/JeMPI/countRecords` returns JSON from the platform host, and the same request to the JeMPI host's public address fails.

## Step 3b: Alternative, JeMPI on the Same Host

For a demonstration or test host, JeMPI can run on the platform host as its own Docker Swarm stack. This is the layout of the verification run of 2 November 2026. JeMPI's own deployment scripts are in the JeMPI repository (`devops/linux/docker`); the platform's link configuration is `jempi-config/config-reference-link-dp.json` ("Applying configuration changes").

1. Initialise Docker Swarm on the host and deploy the JeMPI stack with its low-resource configuration (`conf-env-low-1-pc.template`), using the Nepal link configuration.
2. Move the Dgraph HTTP port from 8081 to another host port (the verification host used 6081), because HAPI holds 127.0.0.1:8081.
3. Set `JEMPI_BASE_URL=http://host.docker.internal:50000/JeMPI` in `env/identity-mediator.env`. The Compose file maps `host.docker.internal` to the host gateway for the identity mediator.
4. Do not publish JeMPI's ports 50000 (API), 3000 (web interface) and 5432 (PostgreSQL) beyond the host: block them in the `DOCKER-USER` chain, because Docker's published ports bypass `ufw`.

Verification: `docker compose exec identity-mediator wget -qO- http://host.docker.internal:50000/JeMPI/countRecords` returns `{"goldenRecords":N,"interactions":M}`, and `docker service ls` shows every `jempi_*` service at `1/1`.

> Warning: JeMPI's API has no authentication. A co-located JeMPI whose port 50000 is reachable from the network exposes every golden record.
