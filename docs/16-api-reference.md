# 16 — API Reference

All client traffic goes through **OpenHIM** on the transaction port:

| Deployment | Base URL |
|---|---|
| local / raw-IP | `https://<host>:5000` (self-signed → `-k`) or `http://127.0.0.1:5001` |
| VPS domain | `https://openhim.<DOMAIN>` (real cert) |

Auth header on every request: `Authorization: Bearer <RS256 JWT>` (hospitals /
CDRS) or `Authorization: Basic <base64 clientID:password>` (admin / portal BFF).
`Content-Type: application/fhir+json` for FHIR, `application/json` for a raw CDRS
row.

All examples use **synthetic data only**.

---

## 1. Channels → mediators

| Channel | URL pattern | Methods | Role | Mediator |
|---|---|---|---|---|
| NP FHIR Orchestrator | `^/fhir(/.*)?$` | GET POST PUT DELETE | `np-fhir-clients` | `mediator` |
| NP FHIR Intake | `^/ingest/?$` | POST | `np-fhir-intake-clients` (or `np-fhir-clients`) | `fhir-intake-mediator` |
| NP Patient Admin Review | `^/admin/.*$` | GET POST | `np-admin-clients` | `admin-mediator` |
| NP Patient Portal | `^/patient-portal/.*$` | GET | `patient-portal-clients` | `patient-portal-mediator` |

Transaction-port status codes (`keycloak/SETUP.md` §5):

| Code | Meaning |
|---|---|
| 401 | token missing / bad signature / `iss` or `aud` mismatch |
| 403 | Client mapped but lacks the channel role |
| 404 | no channel matched the URL |

---

## 2. `mediator` — `/fhir/*`

### 2.1 `POST /fhir/Patient`

Resolve identity via JeMPI, mint/reuse the Nepal Health ID, upsert to HAPI.

**Request**

```bash
curl -k -sS -X POST https://localhost:5000/fhir/Patient \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/fhir+json' \
  -d '{
    "resourceType":"Patient",
    "name":[{"use":"official","family":"SHRESTHA","given":["KAMANA"]}],
    "gender":"female","birthDate":"2001-06-25",
    "telecom":[{"system":"phone","value":"9800000000"}],
    "address":[{"city":"Bharatpur"}]
  }'
```

Optional identifiers the mediator uses: `national-id` and/or
`bima-insurance-number` (deterministic matching input, NID preferred),
`nepal-health-id` (reused if Damm-valid), `hospital-mrn` (carried per facility).
`managingOrganization` in the body is **ignored** for facility attribution.

**Response 201/200** — the HAPI Patient, with:

```json
{
  "resourceType":"Patient",
  "id":"3a7c1e2f-...-uuid",
  "identifier":[
    {"system":"http://mohp.gov.np/fhir/NamingSystem/jempi-golden-uid","value":"0x51"},
    {"system":"http://mohp.gov.np/fhir/NamingSystem/nepal-health-id","value":"61173077335"}
  ],
  "meta":{"tag":[
    {"system":"http://mohp.gov.np/fhir/NamingSystem/source-facility","code":"3130400221"},
    {"system":"http://mohp.gov.np/fhir/NamingSystem/jempi-interaction-uid","code":"..."}
  ]},
  "name":[{"use":"official","family":"SHRESTHA","given":["KAMANA"]}],
  "gender":"female","birthDate":"2001-06-25"
}
```

**Errors**

| Code | Body | Cause |
|---|---|---|
| 502 | `OperationOutcome` `JeMPI register failed: <msg>` | JeMPI unreachable / no golden UID |
| 502 | `OperationOutcome` `HAPI write failed (<status>): <slice>` | HAPI conditional update failed / 412 |
| 400 | (Bundle route) `Expected resourceType=Bundle` etc. | wrong shape |

Idempotent: re-POSTing the same demographics returns the **same** `id`,
`nepal-health-id`, and `jempi-golden-uid` (no duplicate) — `DEMO.md` §7.

### 2.2 `POST /fhir` (transaction / batch Bundle)

Body: `Bundle` with `type` `transaction` or `batch`. Each `Patient` entry is run
through `resolvePatientIdentity()` and rewritten to
`request: { method:'PUT', url:'Patient?identifier=nepal-health-id|<id>' }`; the
whole Bundle is then POSTed to HAPI as one transaction. Clinical entries are
provenance-stamped **only if the Bundle contains exactly one Patient**.

```bash
curl -k -sS -X POST https://localhost:5000/fhir \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/fhir+json' \
  -d @bundle.json
```

Response: `Bundle` `type=transaction-response`. Errors: `400` non-Bundle / bad
type; `502` JeMPI failure on any Patient entry (nothing written).

### 2.3 `POST /fhir/Encounter`, `/fhir/Observation`, `/fhir/DocumentReference`

Pass-through to HAPI, with:

- **Conditional subject resolution:** if `subject.reference` (or Observation
  `patient.reference`) starts with `Patient?`, the mediator runs
  `GET /Patient?<query>&_count=1` and rewrites it to `Patient/<uuid>`; `404` if
  nothing matches.
- **DocumentReference only:** `content[0].attachment` required;
  `contentType` must match
  `application/pdf|image/(png|jpe?g)|application/fhir+json|text/plain` (else
  `400`); if `attachment.data` (base64) is present it is uploaded as a `Binary`
  and replaced with `attachment.url = Binary/<id>`.

No JeMPI involvement.

### 2.4 `POST /fhir/Organization`

Straight pass-through to HAPI (`POST /Organization`). No dedup in the mediator —
use `keycloak/create-org.sh` for the conditional-update-by-NHFR behaviour.

### 2.5 `POST /fhir/Practitioner`

**Mediator-side identifier dedup.** For each identifier whose system is one of
the council systems (`PRACTITIONER_DEDUP_SYSTEMS`: NMC/NNC/NAMC/NHPC/NPC), the
mediator does `GET /Practitioner?identifier=<system>|<value>&_count=1`. On a hit
it merges (`existing.id` kept, identifiers unioned, incoming name/telecom
preferred) and `PUT`s; otherwise it `POST`s a new Practitioner.

### 2.6 `GET /fhir/:resourceType` and `GET /fhir/:resourceType/:id`

Forwarded verbatim to HAPI (query string preserved). Allowlist: `Patient`,
`Encounter`, `Observation`, `Organization`, `Practitioner`, `DocumentReference`,
`Binary` — anything else → `404` `Resource type <x> not supported`. No JeMPI
call; at read time the Health ID **is** the lookup key.

```bash
curl -k -sS "https://localhost:5000/fhir/Patient?identifier=http://mohp.gov.np/fhir/NamingSystem/nepal-health-id|61173077335" \
  -H "Authorization: Bearer $TOKEN"
```

---

## 3. `fhir-intake-mediator` — `POST /ingest`

`X-OpenHIM-ClientID` (the caller's NHFR code) is required — the mediator forwards
**only** that downstream and ignores any inbound `X-NHFR-ID` / `organization_id`.

### 3.1 Raw CDRS row — `Content-Type: application/json`

Required fields: `hospital_patient_number`, `encounter_number`, one of
`first_name`/`last_name`, `sex` (`male|female|other|unknown`, case-insensitive),
`department_type` (`C`|`E`|`N`), `department_id`, `department_name`,
`visit_date_ad_time` (`YYYY-MM-DD HH:MM:SS.mmm`).
Optional: `imis_id` (9 digits, not all-zero → BIMA), `dob` (`YYYY-MM-DD`),
`phone_number` (10 digits). `""`, `"  "`, `"None"` treated as absent.

```bash
curl -k -sS -X POST https://localhost:5000/ingest \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"imis_id":"771929535","hospital_patient_number":"2405078",
       "encounter_number":"2110732","first_name":"CHANDRIKA","last_name":"KANDEL",
       "sex":"Female","dob":"1986-07-28","phone_number":"9864437500",
       "department_type":"C","department_id":"22","department_name":"Family Medicine",
       "visit_date_ad_time":"2026-07-28 00:02:00.000"}'
```

Mapping: `imis_id`→`Patient.identifier[bima-insurance-number]`;
`hospital_patient_number`→`Patient.identifier[hospital-mrn]` with `assigner` =
resolved `Organization/<uuid>`; `department_type` C→`AMB` / E→`EMER` / N→`IMP`
on `Encounter.class`; `visit_date_ad_time`→`Encounter.period.start` with `+05:45`;
`Encounter` entry carries `ifNoneExist=identifier=<encounter-number>` so a replay
does not duplicate.

### 3.2 FHIR pass-through — `Content-Type: application/fhir+json`

Body: a supported resource (`Patient`, `Encounter`, `Observation`,
`Organization`, `Practitioner`, `DocumentReference`) or a `transaction`/`batch`
Bundle → forwarded **unmutated** to the matching `/fhir` path.

### 3.3 Status codes

| Code | Meaning |
|---|---|
| 201/200 | forwarded; body is the orchestrator's FHIR result |
| 403 | no `X-OpenHIM-ClientID` |
| 415 | Content-Type not `application/json` / `application/fhir+json` (one optional `; charset=` allowed) |
| 422 | 0 or >1 `Organization` with `identifier=nhfr|<clientID>` — nothing written |
| 400 | raw row failed validation, or unsupported resource / Bundle type (`collection` → 400) |
| 502 | orchestrator unreachable / returned a non-envelope response (downstream 4xx/5xx *inside* a valid envelope are passed through, not turned into 502) |

One request → **one** OpenHIM transaction; the raw path's orchestrations are:
intake→orchestrator `GET Organization?identifier=…`, the orchestrator's nested
HAPI Organization read, intake→orchestrator Bundle POST, then the orchestrator's
nested JeMPI + HAPI writes.

---

## 4. `admin-mediator` — `/admin/review/*`

Auth: Basic, role `np-admin-clients`. The BFF forwards `X-Admin-User` (recorded
as `resolved_by`).

| Method | Path | Body | Response |
|---|---|---|---|
| GET | `/admin/review/tasks?status=OPEN&limit=50&offset=0` | — | `{ tasks[], counts{status:n}, thresholds{low,high}, fields[] }`. `status` also `MERGED`/`DISMISSED`/`MERGE_PARTIAL`/`ALL` |
| GET | `/admin/review/tasks/:id` | — | `{ task, sides:{a,b}, thresholds }`. Each side: `goldenUid`, `exists`, `healthId`, `demographics`, `interactions`, `facilities`, `patient{id,active,name,identifiers,link}`, `clinical{type:count}` |
| POST | `/admin/review/tasks/:id/merge` | `{ "survivorUid": "<goldenA or goldenB>" }` | `200 { task, result, purgedStaleTasks }`; `400` bad survivor / `INVALID`; `409` already resolved; `500 { status:"MERGE_PARTIAL", detail:"...retry..." }` |
| POST | `/admin/review/tasks/:id/dismiss` | `{ "reason": "twins" }` | `200 { task }` (status `DISMISSED`); `409` already resolved |
| POST | `/admin/review/scan` | — | `200 { scanned, pairsConsidered, queued, skipped, skippedCommonOnly, errors[] }` |
| GET | `/admin/review/golden/:gid/audit` | — | `200 { goldenUid, entries[] }` (JeMPI `goldenRecordAuditTrail`) |

`GET /health` (not under `/admin`, plain JSON): `{ "status": "ok" }`.

---

## 5. `patient-portal-mediator` — `/patient-portal/*`

Auth: Basic, role `patient-portal-clients` (the portal BFF system client).

### 5.1 `GET /patient-portal/resolve?healthId=<id>` **or** `?phone=<number>`

System-authed identity lookup for sending an OTP. No `X-Patient-Token`. No
clinical data.

```json
{ "found": true, "goldenUid": "0x51", "phone": "98########", "displayName": "K. S." }
```

`{ "found": false }` when nothing matches; `400` if neither param; `502` on
lookup failure.

### 5.2 `GET /patient-portal/summary`

Requires header `X-Patient-Token` (RS256 verified against
`PORTAL_PATIENT_JWKS_URL`, or HS256 against `PORTAL_PATIENT_SHARED_SECRET` in
dev). The token's `PORTAL_GID_CLAIM` (`gid`) pins the request to one golden UID.

```json
{
  "profile": { "name":"...", "gender":"...", "birthDate":"...", "phone":"...",
               "email":"...", "address":"...", "healthId":"...", "linkedRecords":2 },
  "hospitals": [ { "name": "Bharatpur Hospital" } ],
  "encounters": [ { "id":"...", "visitNumber":"2110732", "class":"...", "type":"...",
                    "start":"...", "hospital":"...", "reports":[ ... ] } ],
  "reports": [ { "id":"...", "code":"...", "conclusion":"...", "issued":"...",
                 "results":[ { "name":"...", "value":..., "unit":"...",
                               "interpretation":"...", "referenceRange":"..." } ] } ],
  "documents": [ { "id":"...", "title":"...", "contentType":"...", "url":"...", "date":"..." } ]
}
```

- Fans out over **every** Patient with `identifier=jempi-golden-uid|<gid>`.
- `id` fields are internal keys for the UI to link a report to its visit — **no
  resource id is a user-facing label**; hospitals are shown by name or "Unknown
  facility".
- `401` OperationOutcome `security` if `X-Patient-Token` missing/invalid; `502`
  `could not load records` on HAPI failure.

---

## 6. Mediator health endpoints (internal only)

`GET /health` → `{"status":"ok"}` on every mediator (`:4000`/`:4001`/`:4002`/
`:4003`). Not exposed through OpenHIM or a host port — reachable only from inside
the `openhim` Docker network (used by container healthchecks / `docker exec`).

---

## 7. OpenHIM Core API (control plane)

`https://<host>:8080` (self-signed) or `https://api.<DOMAIN>`. Used by the
Console and the mediators (`openhim-mediator-utils` salted-token auth with the
root user). Key resources: `GET/POST/PUT /clients`, `GET/POST/PUT /channels`,
`GET /mediators`, `GET /transactions`. `GET /heartbeat` is unauthenticated (used
by healthchecks and for cert-trust).
