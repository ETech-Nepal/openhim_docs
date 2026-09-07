# 11 — MPI (Master Patient Index) — JeMPI

## 1. Purpose

Give every person **one** cross-source identity regardless of how many hospitals
register them or how their demographics vary. JeMPI holds **golden records**
(one per person) and **interactions** (one per submission). The mediator resolves
a golden UID for every Patient write *before* persisting to HAPI, and mints /
reuses the Nepal Health ID off the golden record's `auxId`.

JeMPI is **external** to this compose stack — it runs on `202.51.71.81`, reached
at `http://10.8.0.1:50000/JeMPI` (WireGuard) or `http://202.51.71.81:50000/JeMPI`
(public). `:50000` is open (no Keycloak); `:50001` is Keycloak-protected and
**not yet wired** (`FHIR_MEDIATOR_IMPLEMENTATION.md` §0.2, §9).

## 2. Components

| Component | Where | Role |
|---|---|---|
| JeMPI API | external VPS | `crRegister`, `crCandidates`, `expandedGoldenRecord(s)`, `customSearch/golden`, `relink`, `gidsAll`, `goldenRecordAuditTrail`, `countRecords`, `configuration` |
| JeMPI Linker | external | probabilistic linking on the **async Kafka path only** (`LINKER_MATCH_THRESHOLD*`) |
| `mediator` | this repo | write path: `POST /crRegister` per Patient (deterministic find-or-create) |
| `admin-mediator` | this repo | duplicate review + merge (`customSearch/golden` + local scoring + `relink`) |
| `jempi-config/config-reference-link-dp.json` | this repo | the linker rules + m/u weights to deploy on the JeMPI host |

## 3. Entry points into the MPI (from this stack)

| Caller | JeMPI call | When |
|---|---|---|
| `mediator/src/providers/jempiProvider.js` `registerInteraction()` | `POST /crRegister` | every Patient write (single + each Patient in a Bundle) |
| same | `POST /crCandidates` | when `crRegister` reports a deterministic duplicate (409 / `exists` body) with no golden UID |
| same | `POST /expandedGoldenRecord` (`{gid}`) | `getGoldenRecord()` (used by tooling) |
| `admin-mediator/src/providers/jempiProvider.js` | `GET /gidsAll` | scan: list all golden UIDs |
| same | `POST /expandedGoldenRecords` (`{uidList}`) | scan: page through golden records |
| same | `POST /customSearch/golden` (`{$or:[...]}`) | scan: fuzzy candidate discovery mirroring the config's probabilistic blocking rule |
| same | `POST /relink` | merge: move an interaction onto the survivor golden |
| same | `POST /goldenRecordAuditTrail` (`{gid}`) | `/admin/review/golden/:gid/audit` |
| same | `GET /countRecords` | health/verification |

## 4. Matching strategy (write path)

Source: `mediator/src/providers/jempiProvider.js` `mapFhirPatientToJempi()`,
`jempi-config/README.md`.

### 4a. FHIR Patient → JeMPI `demographicData`

| JeMPI field | From FHIR | Transform |
|---|---|---|
| `givenName` | `name[official].given` joined by space | — |
| `familyName` | `name[official].family` | — |
| `gender` | `Patient.gender` | — |
| `dob` | `Patient.birthDate` | `YYYY-MM-DD` → `YYYYMMDD` (`normalizeDob`) |
| `city` | `address[0].city` | — |
| `phoneNumber` | `telecom[system=phone].value` | — |
| `nationalId` | `identifier[national-id]` **or** `identifier[bima-insurance-number]` (NID preferred) | — |

`sourceId.facility` = the **server-derived** facility (see §6). `auxId` =
the Nepal Health ID (falls back to `nationalId`, then `<family>-<dob>`).

> **Important (bug history):** the JeMPI `nationalId` must carry a *real
> government-issued* identifier (NID or BIMA), **not** the mediator's own Health
> ID. Feeding the Health ID there made matching silently degrade to
> demographics-only (`identifiers.js` + `jempiProvider.js` comments; memory
> `jempi-linking-rules`).

### 4b. Deterministic rules (JeMPI config — `jempi-config/README.md`)

A registration deterministically links to an existing golden if **either**:

1. `eq(national_id)`, **or**
2. `eq(given_name)` AND `eq(family_name)` AND `eq(dob)` AND `eq(phone_number)`
   AND `eq(gender)`.

Rule 2 is deliberately strict (vs stock JeMPI's `eq(name)+eq(phone)`) because the
phone is very often the placeholder `9800000000` — name+placeholder-phone would
falsely auto-merge strangers. When both records carry the placeholder,
`eq(phone_number)` is trivially true and rule 2 reduces to name+dob+gender.

National ID is **optional** — JeMPI skips a rule clause whose field is blank on
the incoming record, so a patient with no NID still links via name/dob/phone.

### 4c. `crRegister` outcomes (`registerInteraction()`)

| JeMPI response | Meaning | Mediator action |
|---|---|---|
| body has `linkInfo.goldenUID` / `goldenUID` | new golden or probabilistic link | use that UID; call `crCandidates` to read back the golden's stored `auxId` (Health ID) for consistent reuse |
| 200 with `exists: [...]` | deterministic dup (some versions) | `crCandidates` to resolve the golden UID + `auxId` |
| HTTP 409 with `exists: [...]`, no `goldenUID` | deterministic dup | `crCandidates`; if it still yields no UID → hard error `"deterministic dup could not be resolved to a golden UID"` |
| no UID, no `exists` | failure | `{ ok:false }` → mediator returns 502 |

`crCandidates` is a consistent Dgraph read (unlike a lagging HAPI search), which
is why it — not a HAPI query — resolves the reused Health ID
(`patientIdentity.js` comment).

### 4d. Re-registration (dedup proof)

Re-POST the same demographics (optionally from a different hospital token): the
response carries the **same** Health ID and golden UID, no new record
(`DEMO.md` §7). The golden record's `auxId` = the person's Health ID, read back
via `crCandidates`.

## 5. Patient lifecycle

```mermaid
stateDiagram-v2
    [*] --> Registered: first crRegister → new golden UID, new Health ID
    Registered --> Registered: re-register same demographics → same golden UID / Health ID (dedup)
    Registered --> Updated: PUT Patient (conditional update on nepal-health-id) → merged demographics + carried-forward MRNs
    Registered --> UnderReview: admin scan finds a near-miss duplicate (score ≥ REVIEW_LOW)
    UnderReview --> Merged: admin resolves "same person" → JeMPI /relink + HAPI reconcile; losing golden deleted, losing Patient retired (active:false, replaced-by)
    UnderReview --> Dismissed: admin resolves "not the same person" → never re-raised
    Merged --> MergePartial: JeMPI relinked but HAPI reconcile failed → retryable
    MergePartial --> Merged: retry (HAPI steps are idempotent)
    Merged --> [*]
```

There is **no split** operation. A wrong merge is effectively irreversible — this
is why provenance is stamped on every write (`provenance.js`) and why the admin
scoring is deliberately stricter than stock JeMPI (§6c below).

## 6. Facility attribution (anti-spoofing)

Source: `mediator/src/providers/jempiProvider.js` `resolveFacility()`,
`mediator/src/fhir/patientIdentity.js`, `patient.js`.

1. `patient.js` reads `req.headers['x-openhim-clientid']` — **set by OpenHIM
   after auth, stripped from any inbound copy, not forgeable**.
2. `resolveFacility(patient, clientId)`:
   - `clientId` present and in `FACILITY_REGISTRY_JSON` → the mapped NHFR code;
   - `clientId` present, not in registry → `clientId` itself (it *is* the NHFR
     code after `onboard-hospital.sh`);
   - no `clientId` (local scripts, bulk tooling) → payload
     `managingOrganization`, then `JEMPI_DEFAULT_FACILITY`.
3. The resolved facility becomes `sourceId.facility` in JeMPI **and** a
   `source-facility` `meta.tag` on the HAPI resource (`stampProvenance`).

Result: a hospital is stamped as its own NHFR code regardless of what its payload
`managingOrganization` claims (`DEMO.md` §8 "Prove the facility lock").

> **Known cosmetic quirk:** on dedup of the same person by two facilities, HAPI's
> PUT *unions* `meta.tag`, so the merged record ends up with **two**
> `source-facility` tags. The lock itself still works on every write
> (`DEMO.md` §9 "Known quirk"). Not fixed.

## 7. Duplicate review & merge (admin-mediator)

### 7a. Why it exists

JeMPI's own review queue (`POST /notifications`) is **permanently empty** for
this deployment: the write path uses `crRegister` (deterministic find-or-create),
which never scores and never emits notifications. The `LINKER_MATCH_THRESHOLD`
hold band only feeds the async Kafka path (`admin-mediator/README.md`, verified:
"24 golden records / 24 interactions, `POST /notifications` count 0"). Three
findings make the workaround possible:

1. `/relink` does **not** validate `notificationId` — a UUID the mediator
   generates is accepted and the merge is performed.
2. `/customSearch/golden` with `distance` finds near-misses (`crCandidates`
   cannot — it is deterministic-only, even at `candidateThreshold: 0.3`).
3. `/calculateScores` is 404 here — the mediator scores itself.

### 7b. Scan (`admin-mediator/src/services/scanner.js`)

```
GET /gidsAll  →  page (SCAN_PAGE_SIZE) via POST /expandedGoldenRecords
  for each golden:
    POST /customSearch/golden  ($or mirroring the config's probabilistic blocking:
       match(given,3)&match(family,3) | match(given,3)&match(dob,3)
       | match(family,3)&match(dob,3) | match(phone,2) | match(national_id,3))
    for each candidate pair (dedup via pairKey):
      score = scorePair(demoA, demoB)
      skip if score === null (nothing comparable)
      skip if !discriminating (no rare field agreed — name/city/gender only)
      band = bandFor(score); skip if 'below'
      upsertTask(...)   # ON CONFLICT keeps DISMISSED/MERGED final
```

### 7c. Scoring (`admin-mediator/src/lib/scoring.js`)

Fellegi-Sunter using the **m/u probabilities from the deployed JeMPI link
config** (`jempi-config/config-reference-link-dp.json`, mounted read-only at
`/config`). Per field:

- agree → `weight = log2(m/u)`; disagree → `weight = log2((1-m)/(1-u))`.
- Score normalised min-max over **only the fields that were comparable**, so the
  0.65–0.75 hold band means something on sparse records.

Two rules that matter:

- **Blank on either side → skipped, not scored as disagreement.** Most records
  have an empty `national_id`; counting it against every pair sinks real
  duplicates.
- **Placeholder phone (`9800000000`, `PLACEHOLDER_PHONES`) counts as blank.**
  Phone `u = 4e-07` → an agreement is ~21 bits, more than every other field
  combined; two strangers sharing the placeholder would otherwise look like a
  near-certain match.

**`EXACT_MATCH_FIELDS` (`dob`, `national_id`, `phone_number`) — deliberate
deviation from the JeMPI config**, which specifies Jaro-Winkler for every field.
`dob 19900101` vs `19900102` scores JW 0.95 (> the 0.92 agreement level) → a full
+14-bit agreement → twins/siblings present as near-certain duplicates.
`national_id` one digit apart scores JW 0.97, +22 bits, saturating the score
alone. Dates and ID numbers have no edit-distance semantics for identity, so they
are compared **exactly** — stricter than stock JeMPI, which is correct because
merge ships **without split**.

`bandFor()`: `>= REVIEW_HIGH_THRESHOLD` → `likely`; `>= REVIEW_LOW_THRESHOLD` →
`possible`; else `below`. **Nothing auto-merges** — a human resolves every pair.

### 7d. Merge (`admin-mediator/src/services/mergeService.js`)

**JeMPI first, then HAPI** — JeMPI is the identity source of truth; a JeMPI-only
success with HAPI failure is a knowable, retryable `MERGE_PARTIAL` with identity
already correct. The reverse order would leave JeMPI issuing a golden UID HAPI
already retired.

```
mergeGoldenRecords({ survivorUid, loserUid, score }):
  read survivor + loser Health IDs (auxId) FIRST  # JeMPI deletes the losing golden
                                                  # once its last interaction leaves,
                                                  # taking its auxId with it
  JeMPI: for each of the loser's interactions → POST /relink onto the survivor
         (loser absent on retry = already merged, treated as success)
  HAPI reconcile:
    2a. move MERGE_REFERENCING_TYPES (Encounter/Observation/DocumentReference/...)
        from Patient/<loserHealthId> to Patient/<survivorHealthId>
        (walk the whole resource, repoint every reference == Patient/<loser>)
    2b. copy the loser's FOREIGN identifiers (other facilities' MRNs) to the survivor
        (NOT nepal-health-id, NOT jempi-golden-uid — that would break the 1:1
         invariant and leave a dangling pointer)
    2c. survivor.link += {replaces → loser};  PUT survivor
    2d. loser.active = false;  loser.link += {replaced-by → survivor};  PUT loser
        (the retired Patient is KEPT — it is the only thing left that resolves the
         old Health ID; replaced-by is the FHIR-standard forward)
  status: MERGED | MERGE_PARTIAL (JeMPI ok, HAPI not) | FAILED | INVALID
```

`review_tasks` is updated: `MERGED` / `MERGE_PARTIAL` / `DISMISSED`, with
`resolved_by` = the forwarded `X-Admin-User`. After a merge,
`purgeOpenTasksForGolden(loserUid)` drops other OPEN pairs naming the dead
golden. `claimOpenTask` prevents two admins merging the same pair.

### 7e. Endpoints

| Method | Path | Body | Effect |
|---|---|---|---|
| GET | `/admin/review/tasks?status=OPEN` | — | queue + counts + thresholds + scoring fields |
| GET | `/admin/review/tasks/:id` | — | pair detail: scored evidence + HAPI context (encounter counts per side) |
| POST | `/admin/review/tasks/:id/merge` | `{ survivorUid }` | JeMPI + HAPI merge |
| POST | `/admin/review/tasks/:id/dismiss` | `{ reason }` | mark "not the same person" |
| POST | `/admin/review/scan` | — | sweep for duplicates |
| GET | `/admin/review/golden/:gid/audit` | — | JeMPI audit trail for a golden |

The admin UI (`../../admin_portal`) is **not in this repo**.

## 8. Deploying the JeMPI linker config (on the JeMPI host)

From `jempi-config/README.md`:

1. `cp config-reference-link-dp.json config-reference-link-dp.json.bak` then copy
   this repo's `jempi-config/config-reference-link-dp.json` over it in JeMPI's
   `data-config` dir.
2. `./use.sh config-reference-link-dp.json` (recreates the `config.json` /
   `config-api.json` symlinks).
3. Set `LINKER_MATCH_THRESHOLD=0.75`, `LINKER_MATCH_THRESHOLD_MARGIN=0.10` on the
   **linker** service (stock is `0.65`/`0.1`), then redeploy the linker.
4. **Regenerate the Dgraph schema** — the config adds a `dob` index; a plain
   linker restart does **not** apply it, and `eq(dob)` / `match(dob,3)` would
   fail. With an empty DB the clean path is to tear the JeMPI stack down and
   bring it back up so the bootstrapper re-applies the schema from
   `config-api.json`.

Verify:

```bash
BASE=http://10.8.0.1:50000/JeMPI
curl -s $BASE/configuration | jq '.rules.link'    # 2 deterministic clauses + dob (not city) in probabilistic
curl -s $BASE/configuration | jq '.demographicFields[] | select(.fieldName=="dob")'  # now indexed
curl -s $BASE/countRecords | jq
```

## 9. Data validation & error handling on the write path

| Failure | Where | Response to caller |
|---|---|---|
| JeMPI unreachable / timeout | `registerInteraction` catch | `502` + OperationOutcome `JeMPI register failed: <msg>` |
| JeMPI returns no golden UID and no `exists` | `resolvePatientIdentity` | `502` `no goldenUid returned` |
| deterministic dup unresolvable | `registerInteraction` | `502` `deterministic dup could not be resolved to a golden UID` |
| HAPI conditional update fails | `patient.js` catch | `502` `HAPI write failed (<status>): <body slice>` |
| HAPI read-before-merge fails | `patientIdentity.js` | logged `warn`, proceeds (non-fatal) |

Every downstream call is recorded as an orchestration on the OpenHIM transaction
regardless of success (`orch()` in each provider).
