# 16. API Reference

## Access and Authentication

### Base URL

All platform endpoints are served on the OpenHIM transaction port.

**Base URLs by deployment mode**

| Deployment mode | Base URL |
| --- | --- |
| Local single host | `https://localhost:5000` |
| Generic host | `https://<openhim host>:5000` |
| VPS behind Caddy (domain mode) | `https://openhim.<DOMAIN>` |

The token endpoint is served by Keycloak, realm `openhie`: `<Keycloak base URL>/realms/openhie/protocol/openid-connect/token`. Locally the Keycloak base URL is `http://localhost:8083`.

### Authentication Model

Every call passes three checks in OpenHIM Core before a mediator receives it:

1. **Token.** A Keycloak RS256 access token, verified against the realm JSON Web Key Set (JWKS).
2. **Sender constraint.** A DPoP proof (RFC 9449) showing that the caller holds the private key to which the token is bound.
3. **Route.** The token's `sub` claim is an OpenHIM client whose role is allowed on the requested channel and method.

The client's token then travels with the request. HAPI FHIR and the identity mediator verify it again and check its SMART v2 scopes ("Scopes") and the facility rules ("Facility Enforcement").

Each API client (hospital, laboratory, administration portal BFF) is a confidential Keycloak client in realm `openhie` that authenticates with a signed client assertion (`private_key_jwt`). No shared secret exists: the client holds an RSA private key, and Keycloak holds only the public key.

**Keycloak client settings for API clients**

| Keycloak client setting | Value |
| --- | --- |
| Client authentication | On, authenticator **Signed JWT** (`client-jwt`), algorithm RS256 |
| Service accounts | On (grant `client_credentials`) |
| Standard flow | Off |
| Keys | Imported public key (`use.jwks.url = false`) |
| `dpop.bound.access.tokens` | `true` |
| Mapper `sub-as-client-id` | Hardcoded claim `sub` = client ID (the NHFR code for hospitals) |

### Obtaining an Access Token

**Endpoint record: token request**

| Field | Value |
| --- | --- |
| Endpoint name | Access token (Keycloak) |
| Purpose | Obtain a DPoP-bound access token for calls to OpenHIM |
| HTTP method | POST |
| URL | `/realms/openhie/protocol/openid-connect/token` on the Keycloak host |
| Authentication | Signed client assertion (`private_key_jwt`) in the body |
| Headers | `Content-Type: application/x-www-form-urlencoded`; `DPoP: <proof>` with `htm=POST`, `htu=<token endpoint URL>` and no `ath` |
| Request body | `grant_type`, `client_id`, `client_assertion_type`, `client_assertion` |
| Response | `200` JSON with `access_token`, `token_type: DPoP`, `expires_in: 300` |
| Evidence | `evidence/01` (success), `evidence/02` (missing proof) |

Client assertion header and payload as sent (`evidence/01`):

```json
{ "alg": "RS256", "typ": "JWT" }
{
  "iss": "3130400221",
  "sub": "3130400221",
  "aud": "http://localhost:8083/realms/openhie/protocol/openid-connect/token",
  "iat": 1790668888, "nbf": 1790668888, "exp": 1790669248,
  "jti": "b6f41596-7b72-4b7a-a964-09442c7ac1bf"
}
```

Request example:

```http
POST /realms/openhie/protocol/openid-connect/token
Content-Type: application/x-www-form-urlencoded
DPoP: <proof: htm=POST, htu=<token endpoint URL>, no ath>

grant_type=client_credentials
&client_id=3130400221
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<signed assertion>
```

Response example (`200`):

```json
{
  "access_token": "<JWT>",
  "expires_in": 300,
  "refresh_expires_in": 0,
  "token_type": "DPoP",
  "not-before-policy": 0,
  "scope": "system/Patient.crus system/Encounter.crus …"
}
```

**Access-token claims**

| Claim | Example | Check |
| --- | --- | --- |
| `iss` | `http://localhost:8083/realms/openhie` | Must equal `KEYCLOAK_ISSUER` |
| `aud` | `account` | Must include `account` |
| `sub` | `3130400221` | Looked up as the OpenHIM client ID |
| `azp` | `3130400221` | The client; HAPI and the identity mediator take the caller's facility from it |
| `scope` | `system/Patient.crus …` | Not checked by OpenHIM; checked by HAPI and the identity mediator |
| `typ` | `DPoP` | Not checked |
| `cnf.jkt` | `4uqFo1iXqykvpbwo7SBWHJT6G0LTHREotVGG4_DqUOQ` | SHA-256 thumbprint (RFC 7638) of the DPoP key; every proof must use that key |
| `exp` | `iat + 300` | Tokens last 5 minutes; clients cache and refresh them |

Without a DPoP proof, Keycloak refuses the token request for a DPoP-bound client with `400 {"error":"invalid_request","error_description":"DPoP proof is missing"}` (`evidence/02`). Keycloak also rejects a token-endpoint proof whose `iat` is more than a few seconds old (`DPoP proof is not active`), so proofs must not be backdated.

### DPoP Proof per Request

Every request to OpenHIM carries a fresh proof signed by the DPoP key:

```http
GET /fhir/Organization?identifier=http://nhfr.digitalhealth.gov.np|3130400221
Authorization: DPoP <access token>
DPoP: <proof>
```

```json
{ "typ": "dpop+jwt", "alg": "RS256", "jwk": { "kty": "RSA", "e": "AQAB", "n": "…" } }
{
  "htm": "GET",
  "htu": "https://localhost:5000/fhir/Organization",
  "iat": 1790668950,
  "jti": "<unique per request>",
  "ath": "<base64url SHA-256 of the access token>"
}
```

A Keycloak client policy in realm `openhie` (executor `dpop-bind-enforcer`, applied to every client) binds every access token to a DPoP key, so every token carries `cnf.jkt` and OpenHIM verifies a proof on every request. "DPoP proof rules enforced by OpenHIM" lists the rules and the message OpenHIM logs when a rule fails.

**DPoP proof rules enforced by OpenHIM**

| Rule | Failure logged by OpenHIM |
| --- | --- |
| Proof present | `DPoP proof required` |
| Proof key thumbprint equals `cnf.jkt` | `DPoP key does not match token` |
| `htm` equals the request method | `DPoP htm mismatch` |
| `htu` equals `PUBLIC_BASE_URL` plus the request path (query ignored) | `DPoP htu mismatch` |
| `ath` equals the hash of the presented token | `DPoP ath mismatch` |
| `iat` within plus or minus 300 seconds | `DPoP proof expired` |
| `jti` not seen before (in-process replay cache) | `DPoP proof replayed` |

`PUBLIC_BASE_URL` must be exactly the scheme, host and port that clients call (`https://localhost:5000` locally, `https://openhim.<DOMAIN>` behind Caddy). The authorization scheme can be `DPoP` or `Bearer`; the proof is what is checked. A token with `cnf.jkt` sent without a proof is rejected with either scheme.

### Channel Authorization

OpenHIM maps `sub` to an OpenHIM client and allows the request only when one of the client's roles is on the channel's allow list and the method is in the channel's method list. Channels are matched in priority order, lowest number first.

**OpenHIM channels**

| Channel | Path pattern | Methods | Role | Route |
| --- | --- | --- | --- | --- |
| NP Patient Identity (1) | `^/fhir/Patient(/[^/]+)?$` | POST, PUT | `hospital`, `laboratory` | `identity-mediator:4002` |
| FHIR Middleware: fhir-bundle-v1 (1) | `^/fhir/?$` | POST | `hospital`, `laboratory` | `transform-mediator:4005` |
| FHIR Middleware: cdrs-v1 (1) | `^/transform/cdrs/?$` | POST | `hospital` | `transform-mediator:4005` |
| NP Patient Admin Review (1) | `^/admin/.*$` | GET, POST | `np-admin-clients` | `identity-mediator:4002` |
| NP FHIR write (2) | `^/fhir/<Type>(/<id>)?$` | POST, PUT | `hospital`, `laboratory` | HAPI FHIR |
| NP FHIR read (2) | `/fhir`, `/fhir/metadata`, `/fhir/<Type>[/<id>][/_history[/<vid>]]` | GET, HEAD | `hospital`, `laboratory` | HAPI FHIR |

No channel allows DELETE. Every channel forwards the client's `Authorization` header. The channel role only selects the route: what the client may read and write is decided by the SMART v2 scopes in its token ("Scopes"), which HAPI FHIR and the identity mediator verify themselves. A mediator that writes on a client's behalf forwards the client's own token, so a client has the same rights on every route.

### Scopes

Each client is created with the scopes of its type. Every access token carries them in its `scope` claim.

**Client types and SMART v2 scopes**

| Client type | Scopes |
| --- | --- |
| hospital | `system/Patient.crus`, `system/Encounter.crus`, `system/Observation.crus`, `system/DocumentReference.crus`, `system/Condition.crus`, `system/Procedure.crus`, `system/AllergyIntolerance.crus`, `system/Immunization.crus`, `system/MedicationRequest.crus`, `system/ServiceRequest.crus`, `system/DiagnosticReport.rs`, `system/Specimen.rs`, `system/Practitioner.rs`, `system/Organization.rs`, `system/Binary.r` |
| laboratory | `system/Patient.crus`, `system/ServiceRequest.rs`, `system/Specimen.crus`, `system/Observation.crus`, `system/DiagnosticReport.crus`, `system/Organization.rs`, `system/Practitioner.rs` |
| admin portal | None; role `np-admin-clients` for `/admin` only |

`c` create, `r` read, `u` update, `s` search. A request without the scope for its resource type and action is refused with `403` and the diagnostic `Client <id> lacks scope system/<Type>.<action>` (`evidence/42`, `46`). Every entry of a Bundle is checked on its own. No client has a delete scope.

### Facility Enforcement

The caller's facility is the verified token's client, which is the facility's NHFR code. Values in the payload or in headers never override it. "Facility rules enforced on every write" lists the rules, enforced by HAPI FHIR for every resource and every Bundle entry, and by the identity mediator for Patients.

**Facility rules enforced on every write**

| Element | Rule |
| --- | --- |
| Encounter identifier | An identifier under `http://nhfr.digitalhealth.gov.np/<NHFR>` must name the caller's own NHFR code; any other code is refused with `403` (`evidence/40`) |
| `Encounter.serviceProvider` | Set to the caller's Organization on create |
| `Patient.managingOrganization` | Set to the first registering facility; later registrations from other facilities do not change it |
| Hospital MRN | Stored under the caller's facility-scoped system `http://mohp.gov.np/fhir/NamingSystem/hospital-mrn/<NHFR>` with type `v2-0203#MR`; an MRN sent with the bare system `…/hospital-mrn` is scoped to the caller; another facility's MRN system is refused with `403` (`evidence/37`) |
| `meta.tag` `source-facility` | Set to the caller on create and never changed |
| Update | Only the facility in the stored resource's `source-facility` tag may update it; otherwise `403` (`evidence/39`) |
| Patient | Written only by the identity mediator; a Patient write reaching HAPI from any other client is refused with `403`. Other facilities' MRNs are kept, never removed. |
| Organization, Practitioner | Not writable by facilities (no scope); written by the operators' onboarding client |

The caller's Organization is the single HAPI Organization with identifier `http://nhfr.digitalhealth.gov.np|<NHFR>`. If none or more than one exists, the write is refused with `422`.

### Authentication Error Behaviour

OpenHIM answers an authorization failure with `401` and an empty body (`WWW-Authenticate: Basic`), whether the token was invalid or the role was wrong. The cause is recorded in the OpenHIM Core log, not in the response, so callers learn nothing about other clients or channels. A request whose path and method match no channel receives `404`. HAPI FHIR and the identity mediator answer a missing or invalid token with `401`, and a missing scope or a broken facility rule with `403` and an `OperationOutcome` that names the rule.

**Verified authentication and access-control outcomes**

| No. | Case | Expected | Actual |
| --- | --- | --- | --- |
| 01 | Token request with assertion and proof | 200, DPoP token | 200 |
| 02 | Token request without proof | 400 | 400 `DPoP proof is missing` |
| 03 | Valid token and proof | 200 | 200 |
| 04, 05 | Same proof used twice | First 200, second 401 | 200, 401 (replayed) |
| 06 | `Bearer` token, no proof | 401 | 401 (proof required) |
| 07 | Proof for another URL | 401 | 401 (htu mismatch) |
| 08 | Proof for another method | 401 | 401 (htm mismatch) |
| 09 | Proof signed by a different key | 401 | 401 (key does not match) |
| 10 | No credentials | 401 | 401 |
| 11 | Hospital token on `/admin` | Refused | 401 |
| 12 | Admin token on `/fhir` | Refused | 401 |
| 13 | `GET /transform/cdrs` (channel allows POST only) | Refused | 404 (no channel matches) |
| 14 | `DELETE /fhir/<type>/<id>` | Refused | 404 (no channel matches) |

## Endpoint Summary

"API endpoint summary" lists every endpoint. The token request is described in "Obtaining an Access Token".

**API endpoint summary**

| Method | Path | Role | Purpose |
| --- | --- | --- | --- |
| POST | `/realms/openhie/protocol/openid-connect/token` (Keycloak) | None | Access token |
| POST | `/transform/cdrs` | `hospital` | Up to 100 CDRS encounter rows |
| POST | `/fhir` | `hospital`, `laboratory` | FHIR `transaction` or `batch` Bundle |
| POST, PUT | `/fhir/Patient`, `/fhir/Patient/{id}` | `hospital`, `laboratory` | Register a patient (Health ID and MPI) |
| POST, PUT | `/fhir/{type}`, `/fhir/{type}/{id}` | `hospital`, `laboratory` | Create or update a clinical resource, scope permitting |
| GET | `/fhir/{type}[/{id}][?query]`, `/fhir/metadata` | `hospital`, `laboratory` | Read, or search scoped to one patient |
| POST | `/admin/review/scan` | `np-admin-clients` | Find duplicate candidates |
| GET | `/admin/review/tasks?status=` | `np-admin-clients` | Review queue |
| GET | `/admin/review/tasks/{id}` | `np-admin-clients` | Pair detail with scored evidence |
| POST | `/admin/review/tasks/{id}/merge` | `np-admin-clients` | Merge two identities |
| POST | `/admin/review/tasks/{id}/dismiss` | `np-admin-clients` | Mark as different people |
| GET | `/admin/review/golden/{gid}/audit` | `np-admin-clients` | JeMPI audit trail |

All endpoints except the token request require the headers in "Common request headers".

**Common request headers**

| Header | Required | Description |
| --- | --- | --- |
| `Authorization` | Yes | `DPoP <access token>` |
| `DPoP` | Yes | Fresh proof for this method and URL ("DPoP Proof per Request") |
| `Content-Type` | For requests with a body | `application/json`, `application/fhir+json` as stated per endpoint |

## Transform API

### POST /transform/cdrs: CDRS Encounter Rows

**Endpoint record: POST /transform/cdrs**

| Field | Value |
| --- | --- |
| Endpoint name | CDRS encounter rows |
| Purpose | Accept CDRS encounter rows, map each to an NP Core Patient and Encounter, register the patient through the identity mediator and store the Encounter |
| HTTP method | POST |
| URL | `/transform/cdrs` |
| Authentication | DPoP-bound token; role `hospital`; scopes `system/Patient.c`, `system/Encounter.c` |
| Headers | Common headers; `Content-Type: application/json` |
| Path parameters | None |
| Query parameters | None |
| Request body | A JSON array of 1 to 100 CDRS encounter rows ("CDRS row fields and validation rules"); a single row object is also accepted |
| Response | `200` with `correlationId` and one result per row |
| Evidence | `evidence/15` to `evidence/24` |
| Notes | Each row is validated, mapped and written on its own (five at a time), so one bad row fails alone and the adapter resends only that row. The facility is taken from the token, not from the body. Other CDRS columns are accepted and ignored. |

Request example (`evidence/15`):

```http
POST /transform/cdrs
Content-Type: application/json
```

```json
[
  {
    "hospital_patient_number": "SYN-A-1001",
    "encounter_number": "SYN-ENC-1-134728",
    "first_name": "ANITA",
    "last_name": "SYNSHRESTHA",
    "sex": "Female",
    "dob": "1988-04-12",
    "phone_number": "9841800001",
    "imis_id": "999100001",
    "department_type": "C",
    "department_id": "22",
    "department_name": "Family Medicine",
    "visit_date_ad_time": "2026-09-29 10:15:00.000",
    "registration_type": "INS",
    "registration_number": "SYN-A-1001",
    "patient_type": "new"
  }
]
```

**CDRS row fields and validation rules**

| Parameter | Type | Required | Description and rule |
| --- | --- | --- | --- |
| `hospital_patient_number` | string | Yes | Hospital medical record number (MRN) |
| `encounter_number` | string | Yes | Unique per facility; the idempotency key |
| `first_name`, `last_name` | string | At least one | Patient name |
| `sex` | string | Yes | `Male`, `Female`, `Other`, `Unknown` (case-insensitive) |
| `dob` | string | No | `YYYY-MM-DD`, a real calendar date |
| `phone_number` | string | No | 10 digits |
| `imis_id` | string | No | 9 digits, not all zeros; `0` means uninsured |
| `department_type` | string | Yes | `C` consultation maps to `AMB`, `E` emergency to `EMER`, `N` admission to `IMP` |
| `department_id`, `department_name` | string | Yes | Hospital's own department code and name |
| `visit_date_ad_time` | string | Yes | `YYYY-MM-DD HH:MM:SS.mmm`, Nepal local time |
| `registration_number` | string | No | Stored as a secondary Encounter identifier |
| `is_consultant`, `is_doctor` | string | No | `0` or `1` |

The resulting FHIR mapping is given in the identity and matching reference (`docs/11-mpi-jempi.md`) and the architecture document (`ARCHITECTURE-AND-DFD.md`).

Response example (`200`). Each result carries the row's `index`, a `status`, and either the HAPI transaction response for that row or an `error`:

```json
{
  "correlationId": "c4519f22-d0bb-4da0-b65e-14d5bc4a01f1",
  "results": [
    { "index": 0, "status": 200,
      "response": { "resourceType": "Bundle", "type": "transaction-response",
        "entry": [
          { "response": { "status": "201 Created", "location": "Patient/7ab446ac-4d6f-451e-9cc6-24662ce5ef28/_history/1" } },
          { "response": { "status": "201 Created", "location": "Encounter/8a7d842b-cd9e-4e93-87e1-1a7538c14f27/_history/1",
              "outcome": { "issue": [ { "details": { "coding": [ { "code": "SUCCESSFUL_CREATE_NO_CONDITIONAL_MATCH" } ] } } ] } } }
        ] } }
  ]
}
```

The entry statuses in a row's response tell the caller what happened, as shown in "Interpretation of a row's entry statuses".

**Interpretation of a row's entry statuses**

| Patient entry | Encounter entry | Meaning | Evidence |
| --- | --- | --- | --- |
| `201 Created` | `201 Created` | New person, new visit | 15 |
| `200 OK` | `200 OK` | Visit already received; nothing changed | 16 |
| `200 OK` | `201 Created` | Known person (same or another hospital), new visit | 17, 18 |

A row that fails gives that row `status` 400 to 504 with an `error` object; the other rows are unaffected (`evidence/19`):

```json
{ "index": 0, "status": 400,
  "error": { "error": "request_mapping_failed", "stage": "request-mapping",
    "issues": [
      { "code": "invalid", "field": "dob", "message": "dob must be a date in YYYY-MM-DD format" },
      { "code": "invalid", "field": "phone_number", "message": "phone_number must be 10 digits" } ] } }
```

### POST /fhir: Transaction or Batch Bundle

**Endpoint record: POST /fhir (Bundle)**

| Field | Value |
| --- | --- |
| Endpoint name | Submit Bundle |
| Purpose | Accept a client-built Bundle, register its Patients through the identity mediator, and store the other entries in HAPI with the client's token |
| HTTP method | POST |
| URL | `/fhir` |
| Authentication | DPoP-bound token; role `hospital` or `laboratory`; the scopes of every entry |
| Headers | Common headers; `Content-Type: application/fhir+json` |
| Request body | A `Bundle` of type `transaction` or `batch` |
| Response | `200` `transaction-response` or `batch-response` Bundle |
| Validation rules | The Bundle is validated against NP Core 1.0.0 before anything is written; resources must declare and satisfy their profiles |
| Evidence | `evidence/25` (success), `evidence/26` (profile violation) |
| Notes | A `batch` Bundle fails entry by entry, so a client resends only the failed entries. References to an in-Bundle Patient are rewritten to the Patient registered by the identity mediator. The Patient's Health ID slice is added by the identity mediator, so a Bundle Patient without a Health ID validates. |

Request example (`evidence/25`):

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "fullUrl": "urn:uuid:7d1f7e3e-3f5c-4a7b-9a51-0d1f00000001",
      "resource": {
        "resourceType": "Patient",
        "meta": { "profile": [ "http://fhir.digitalhealth.gov.np/core/StructureDefinition/np-core-patient" ] },
        "identifier": [
          { "use": "usual",
            "type": { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "MR" } ] },
            "system": "http://mohp.gov.np/fhir/NamingSystem/hospital-mrn/3130400221", "value": "SYN-A-3001" },
          { "use": "official",
            "type": { "coding": [ { "system": "http://fhir.digitalhealth.gov.np/core/CodeSystem/np-core-identifier-type", "code": "health-insurance-id" } ] },
            "system": "http://hib.gov.np", "value": "999100003" }
        ],
        "name": [ { "use": "official", "family": "SYNTHAPA", "given": [ "BIKRAM" ] } ],
        "gender": "male",
        "birthDate": "1969-01-30",
        "telecom": [ { "system": "phone", "value": "9841800003", "use": "mobile" } ]
      },
      "request": { "method": "POST", "url": "Patient" }
    },
    {
      "fullUrl": "urn:uuid:7d1f7e3e-3f5c-4a7b-9a51-0d1f00000002",
      "resource": {
        "resourceType": "Encounter",
        "meta": { "profile": [ "http://fhir.digitalhealth.gov.np/core/StructureDefinition/np-core-encounter" ] },
        "identifier": [ { "use": "official", "system": "http://nhfr.digitalhealth.gov.np/3130400221", "value": "SYN-ENC-F1-134728" } ],
        "status": "finished",
        "class": { "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "AMB" },
        "subject": { "reference": "urn:uuid:7d1f7e3e-3f5c-4a7b-9a51-0d1f00000001" },
        "period": { "start": "2026-09-29T11:00:00+05:45" }
      },
      "request": { "method": "POST", "url": "Encounter",
        "ifNoneExist": "identifier=http://nhfr.digitalhealth.gov.np/3130400221|SYN-ENC-F1-134728" }
    }
  ]
}
```

### Transform Error Responses

Errors from the transform mediator have the body `{ "error": "<code>", "stage": "<stage>", "correlationId": "…", "issues": [ … ] }`.

**Transform error responses**

| HTTP status | When | `error` | Evidence |
| --- | --- | --- | --- |
| 400 | Row fails validation (per row, inside a `200` response); empty array or more than 100 rows; body not JSON | `request_mapping_failed`, `invalid_request_body` | 19 |
| 401 | Token missing, invalid or expired | `unauthorized` | None |
| 403 | A row or entry breaks a facility rule ("Facility Enforcement") or needs a scope the client lacks (status and `OperationOutcome` from HAPI or the identity mediator) | As returned | None |
| 409 | The Patient was changed by a concurrent request; resend | As returned by the identity mediator | None |
| 415 | Other content type | `unsupported_content_type` | 20 |
| 422 | Bundle violates NP Core 1.0.0 | `fhir_validation_failed`, with the validator's issues | 26 |
| 502, 504 | Identity mediator or HAPI unreachable or timed out, JeMPI registration failed, or no unique Health ID could be allocated | `dispatch_failed`, `dispatch_timeout`, or as returned | None |

NP Core violation (`evidence/26`; Patient without `name`):

```json
{
  "error": "fhir_validation_failed",
  "stage": "request-validation",
  "issues": [ { "severity": "error", "code": "structure",
    "expression": "Bundle.entry[0].resource/*Patient/null*/",
    "message": "Bundle.entry[0].resource/*Patient/null*/ failed FHIR validation" } ]
}
```

## FHIR API

### POST /fhir/Patient

**Endpoint record: POST /fhir/Patient**

| Field | Value |
| --- | --- |
| Endpoint name | Register patient |
| Purpose | Resolve the person's identity in JeMPI, issue or reuse the Nepal Health ID, and store the Patient |
| HTTP method | POST (or PUT `/fhir/Patient/{id}`; the id is ignored, the Patient is found by its Health ID) |
| URL | `/fhir/Patient` |
| Authentication | DPoP-bound token; role `hospital` or `laboratory`; scope `system/Patient.c` or `system/Patient.u` |
| Headers | Common headers; `Content-Type: application/fhir+json` |
| Request body | An `np-core-patient` resource |
| Response | `201` for a new person, `200` for a known person; body is the stored Patient; `Location` header |
| Validation rules | NP Core 1.0.0 profile, enforced by HAPI; facility rules ("Facility Enforcement") |
| Evidence | `evidence/35`, `evidence/36`, `evidence/37` |
| Notes | A client-supplied `id` or `jempi-golden-uid` is discarded. A Health ID sent by the client must be one the platform issued (`422` otherwise) and must belong to the person JeMPI matches (`409` otherwise); a retired one answers `409` naming its replacement. A known person is written as `PUT Patient/<id>` with `If-Match` on the version read, so concurrent registrations cannot overwrite each other. |

Request example (`evidence/35`):

```json
{
  "resourceType": "Patient",
  "meta": { "profile": [ "http://fhir.digitalhealth.gov.np/core/StructureDefinition/np-core-patient" ] },
  "identifier": [ { "use": "official",
    "type": { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "NI" } ] },
    "system": "http://donidcr.gov.np", "value": "SYN-NID-4001" } ],
  "name": [ { "use": "official", "family": "SYNKARKI", "given": [ "SUNITA" ] } ],
  "gender": "female",
  "birthDate": "1992-06-18",
  "telecom": [ { "system": "phone", "value": "9841800004", "use": "mobile" } ]
}
```

Response example (`201`):

```json
{
  "resourceType": "Patient",
  "id": "0b8eb8ab-89d3-467b-8359-3c8743e79205",
  "meta": { "profile": [ "http://fhir.digitalhealth.gov.np/core/StructureDefinition/np-core-patient" ],
            "tag": [ { "system": "http://mohp.gov.np/fhir/NamingSystem/source-facility", "code": "3130400221" } ] },
  "identifier": [
    { "use": "official", "type": { "coding": [ { "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "NI" } ] },
      "system": "http://donidcr.gov.np", "value": "SYN-NID-4001" },
    { "system": "http://mohp.gov.np/fhir/NamingSystem/jempi-golden-uid", "value": "0x224" },
    { "use": "official",
      "type": { "coding": [ { "system": "http://fhir.digitalhealth.gov.np/core/CodeSystem/np-core-identifier-type", "code": "health-id", "display": "Nepal Health ID" } ] },
      "system": "http://fhir.digitalhealth.gov.np/core/NamingSystem/nepal-health-id", "value": "HX5108000" }
  ],
  "name": [ { "use": "official", "family": "SYNKARKI", "given": [ "SUNITA" ] } ],
  "gender": "female", "birthDate": "1992-06-18",
  "telecom": [ { "system": "phone", "value": "9841800004", "use": "mobile" } ]
}
```

**POST /fhir/Patient response codes**

| HTTP status | Meaning | Description |
| --- | --- | --- |
| 201 | Created | New person; new golden record and Health ID |
| 200 | OK | Known person; existing Patient updated |
| 401 | Unauthorized | Token missing or invalid |
| 403 | Forbidden | Scope missing, or facility rule broken, for example another facility's MRN system (`evidence/37`) |
| 409 | Conflict | The Patient was changed by a concurrent request (resend), or the Health ID belongs to another person or is retired |
| 422 | Unprocessable | NP Core violation, or a Health ID the platform never issued |
| 502 | Bad gateway | JeMPI registration failed, no unique Health ID could be allocated in 5 attempts, or the HAPI write failed; nothing is registered |

### Clinical Writes

**Endpoint record: POST and PUT /fhir/{type}**

| Field | Value |
| --- | --- |
| Endpoint name | Create or update a clinical resource |
| Purpose | Store an Encounter, Observation, DocumentReference, Condition, Procedure or other resource the client's scopes allow |
| HTTP method | POST (create), PUT `/fhir/{type}/{id}` (update) |
| URL | `/fhir/{type}`, `/fhir/{type}/{id}` |
| Authentication | DPoP-bound token; role `hospital` or `laboratory`; scope `system/<Type>.c` (create) or `.u` (update) |
| Request body | A resource declaring its NP Core profile. An `np-core-encounter` needs an identifier under `http://nhfr.digitalhealth.gov.np/<NHFR>` and a `subject`. |
| Response | `201` with the stored resource (create), `200` (update) |
| Error responses | `400` conditional reference on the shared MRN system or not URL-encoded; `403` scope missing or facility rule broken; `412` a conditional reference matched more than one Patient; `422` NP Core violation |
| Evidence | `evidence/38` (Encounter), `evidence/44` (Observation), `evidence/45` (laboratory Observation), `evidence/47` (DocumentReference), `evidence/39` to `41`, `46`, `48` (refusals) |
| Notes | `subject` may be a literal reference or a conditional one (`Patient?identifier=<system>\|<value>`) using the Health ID or the facility-scoped MRN system. A conditional reference must match exactly one Patient. A literal reference to a Patient retired by a merge is rewritten to the surviving Patient. The recorded Observation is an `np-core-body-weight-observation` (LOINC `29463-7`, `61.5 kg`). A DocumentReference attachment is stored as sent, inline `data` included. |

Refusal of a conditional reference on the shared MRN system (`evidence/41`):

```json
{ "resourceType": "OperationOutcome",
  "issue": [ { "severity": "error", "code": "processing",
    "diagnostics": "A Patient reference by MRN must use the facility's MRN system (http://mohp.gov.np/fhir/NamingSystem/hospital-mrn/<NHFR>) or the Health ID" } ] }
```

> Important: A conditional reference whose identifier system has no path, such as `Patient?identifier=http://donidcr.gov.np|<value>`, makes the HAPI 8.12 validator fail with `500`. The platform refuses it with `400` (`evidence/48`). Clients URL-encode the query value (`http%3A%2F%2Fdonidcr.gov.np%7C<value>`), as the hospital-side adapter does.

### Organizations and Practitioners

Facilities read Organizations and Practitioners but cannot create or change them; a write is refused with `403` (`evidence/42`). Facilities and laboratories are created by the onboarding script `onboard-facility.sh` (see the deployment guide (`VPS-DEPLOYMENT.md`)), which guarantees exactly one Organization per NHFR code. Practitioners are registered by the national health workforce registry (NHWR) and loaded with the operators' onboarding client (`evidence/43`).

### GET /fhir/{type}[/{id}]

**Endpoint record: FHIR read and search**

| Field | Value |
| --- | --- |
| Endpoint name | Read or search |
| Purpose | Read a resource by id, or search for the records of one patient |
| HTTP method | GET |
| URL | `/fhir/{type}`, `/fhir/{type}/{id}`, `/fhir/metadata` |
| Authentication | DPoP-bound token; role `hospital` or `laboratory`; scope `system/<Type>.r` (read) or `.s` (search) |
| Path parameters | `type`: a resource type the client's scopes allow; `id`: server resource id |
| Query parameters | Must satisfy the scoping rules in "Search scoping rules"; accepted parameters are passed to HAPI as sent |
| Response | `200` resource or search Bundle |
| Error responses | `400` search not scoped ("Search scoping rules"); `403` scope missing |
| Evidence | `evidence/27` to `evidence/34` |

Searches must name one patient or one directory entry. Bulk listing of patient data is not possible through the API.

**Search scoping rules**

| Request | Rule |
| --- | --- |
| `GET /fhir/{type}/{id}` | Allowed, scope permitting |
| Patient search | Requires `identifier` or `_id` |
| Clinical search (Encounter, Observation, DocumentReference and other patient data) | Requires `patient` or `subject` |
| Organization, Practitioner search | Requires `identifier`, `name` or `_id` |
| Binary search | Refused; Binary is read by id only |
| Parameter names containing `.` or `:` (chained search, modifiers) | Refused |
| `_include` or `_revinclude` with `*` | Refused |
| Type or system history | Refused |
| `_count` | At most 100 |

A refused search answers `400` with an `OperationOutcome` naming the rule (`evidence/32`):

```json
{ "resourceType": "OperationOutcome",
  "issue": [ { "severity": "error", "code": "processing",
    "diagnostics": "Search must be scoped to one patient: Patient search needs identifier or _id" } ] }
```

**Read and search examples**

| Example | Evidence |
| --- | --- |
| `GET /fhir/Patient/{id}` | 27 |
| `GET /fhir/Patient?identifier=http://fhir.digitalhealth.gov.np/core/NamingSystem/nepal-health-id\|FH9634402` | 28 |
| `GET /fhir/Encounter?subject=Patient/{id}` | 29 |
| The same search by another hospital (continuity of care) | 30 |
| `GET /fhir/Organization?identifier=http://nhfr.digitalhealth.gov.np\|3130400221` | 31 |
| `GET /fhir/Patient`, `GET /fhir/Encounter` without a patient; chained search (refused) | 32, 33, 34 |

## Administration Review API

The administration review API is served by the identity mediator and used by the administration portal to find, inspect and resolve possible duplicate patient identities. Nothing is merged automatically; every queued pair needs a human decision.

### POST /admin/review/scan

**Endpoint record: POST /admin/review/scan**

| Field | Value |
| --- | --- |
| Endpoint name | Scan for duplicate candidates |
| Purpose | Sweep JeMPI for duplicate candidates and queue new pairs |
| HTTP method | POST |
| URL | `/admin/review/scan` |
| Authentication | DPoP-bound token; role `np-admin-clients`; client `admin-portal` only |
| Request body | `{}` |
| Response | `200` scan counts |
| Evidence | `evidence/49` |

```json
{ "scanned": 182, "pairsConsidered": 245, "queued": 18, "skipped": 0, "skippedCommonOnly": 227, "errors": [] }
```

`skippedCommonOnly` counts pairs that agreed only on common fields and failed the discriminating-field requirement.

### GET /admin/review/tasks

**Endpoint record: GET /admin/review/tasks**

| Field | Value |
| --- | --- |
| Endpoint name | List review tasks |
| Purpose | Return the review queue with counts, thresholds and task summaries |
| HTTP method | GET |
| URL | `/admin/review/tasks` |
| Authentication | DPoP-bound token; role `np-admin-clients` |
| Query parameters | `status`: `OPEN`, `MERGED`, `DISMISSED` or `MERGE_PARTIAL` |
| Response | `200` JSON |
| Evidence | `evidence/50` (filtered to the synthetic test pairs) |

```json
{
  "counts": { "OPEN": 18 },
  "thresholds": { "low": 0.65, "high": 0.75 },
  "fields": [ "…scoring fields…" ],
  "tasks": [
    { "id": "835d6983-e68c-4706-9157-fe410378bf1e", "pairKey": "0x21b|0x22a",
      "goldenA": "0x21b", "goldenB": "0x22a", "score": 1, "band": "likely", "status": "OPEN",
      "detail": { "a": { "uid": "0x22a", "healthId": "DE1257352", "facilities": [ "3130400222" ],
                         "demographics": { "givenName": "PRAMILLA", "familyName": "SYNGURUNG", "…": "…" } },
                  "b": { "…": "…" }, "bits": 55.0231, "fields": [ "…" ] } }
  ]
}
```

### GET /admin/review/tasks/{id}

**Endpoint record: GET /admin/review/tasks/{id}**

| Field | Value |
| --- | --- |
| Endpoint name | Review task detail |
| Purpose | Return the task with the scored evidence for each field and the current JeMPI and HAPI context for both sides |
| HTTP method | GET |
| URL | `/admin/review/tasks/{id}` |
| Path parameters | `id`: review task UUID |
| Authentication | DPoP-bound token; role `np-admin-clients` |
| Response | `200` JSON |
| Evidence | `evidence/51` |

Scored field evidence (excerpt):

```json
{ "field": "given_name", "a": "PRAMILLA", "b": "PRAMILA", "agree": true, "compared": true,
  "comparison": "jaro-winkler", "similarity": 0.975, "weight": 8.3733 }
{ "field": "dob", "a": "19751102", "b": "19751102", "agree": true, "compared": true,
  "comparison": "exact", "similarity": 1, "weight": 14.0443 }
{ "field": "city", "a": "", "b": "", "agree": null, "compared": false }
```

### POST /admin/review/tasks/{id}/merge

**Endpoint record: POST /admin/review/tasks/{id}/merge**

| Field | Value |
| --- | --- |
| Endpoint name | Merge duplicate pair |
| Purpose | Merge two golden records: relink in JeMPI, then repoint clinical records and retire the losing Patient in HAPI |
| HTTP method | POST |
| URL | `/admin/review/tasks/{id}/merge` |
| Path parameters | `id`: review task UUID |
| Authentication | DPoP-bound token; role `np-admin-clients` |
| Headers | Common headers; `X-Admin-User: <administrator>` (required, `^[A-Za-z0-9._@-]{1,128}$`), set by the portal BFF from the signed-in administrator's verified session |
| Request body | `{ "survivorUid": "<golden UID>" }`; the value must be one of the task's two golden UIDs |
| Response | `200`, the task with `status: "MERGED"` and its resolution |
| Evidence | `evidence/52` to `evidence/55` |

Request example:

```json
{ "survivorUid": "0x21b" }
```

Resolution in the response (`evidence/54`):

```json
{
  "loserUid": "0x22a", "survivorUid": "0x21b",
  "retiredHealthId": "DE1257352", "survivorHealthId": "BY1085034",
  "jempi": { "ok": true, "alreadyMerged": false, "relinked": [ { "interactionId": "0x229", "goldenUid": "0x21b" } ] },
  "hapi": { "ok": true, "moved": { "Encounter": 1 }, "retiredHealthId": "DE1257352", "survivingHealthId": "BY1085034" }
}
```

The loser's Health ID is retired in the Health ID register, with the survivor's ID as its replacement, and is never reissued. The success response also lists `purgedStaleTasks`: other open tasks that referred to the retired golden record and were removed from the queue.

**Merge response codes**

| HTTP status | Meaning | Description |
| --- | --- | --- |
| 200 | Merged | Task `MERGED` |
| 400 | Invalid survivor | `survivorUid` missing (`evidence/53`) or not one of the task's two golden UIDs |
| 400 | Missing administrator | `X-Admin-User is required` (`evidence/52`) |
| 400 | Failed before change | Merge failed before JeMPI changed (`status: FAILED`), for example JeMPI unreachable; nothing was modified |
| 404 | Not found | `review task not found` |
| 409 | Conflict | `task already resolved (<status>)` (`evidence/55`), or `task is being resolved by another administrator` |
| 500 | Partial merge | `status: MERGE_PARTIAL`: JeMPI merged, HAPI did not finish. Retry the same call; the HAPI steps are idempotent. |

A merge or dismissal holds a row lock on the review task (`SELECT … FOR UPDATE NOWAIT`) until its result is committed. A second merge or dismissal of the same task while the first is running is refused with `409`, so two administrators can never resolve the same pair. If the mediator stops mid-merge, the database releases the lock with the connection and the task stays retryable.

> Warning: A merge cannot be undone. There is no automated split operation; a wrong merge must be corrected by hand.

### POST /admin/review/tasks/{id}/dismiss

**Endpoint record: POST /admin/review/tasks/{id}/dismiss**

| Field | Value |
| --- | --- |
| Endpoint name | Dismiss review task |
| Purpose | Record that the two records belong to different people |
| HTTP method | POST |
| URL | `/admin/review/tasks/{id}/dismiss` |
| Headers | Common headers; `X-Admin-User: <administrator>` (required) |
| Request body | `{ "reason": "<text>" }` |
| Response | `200`, the task with `status: "DISMISSED"` |
| Error responses | `400` `X-Admin-User is required`; `404` unknown task; `409` already resolved or being resolved by another administrator |
| Evidence | `evidence/57` |
| Notes | A dismissed or merged pair is never re-queued |

```json
{ "reason": "Synthetic test: reviewed, different people" }
```

### GET /admin/review/golden/{gid}/audit

**Endpoint record: GET /admin/review/golden/{gid}/audit**

| Field | Value |
| --- | --- |
| Endpoint name | Golden record audit trail |
| Purpose | Return JeMPI's audit trail for a golden record |
| HTTP method | GET |
| URL | `/admin/review/golden/{gid}/audit` |
| Path parameters | `gid`: JeMPI golden UID |
| Response | `200` JSON |
| Evidence | `evidence/56` |

```json
{
  "goldenUid": "0x21b",
  "entries": [
    { "interaction_id": "0x21a", "golden_id": "0x21b", "entry": "Interaction -> New GoldenRecord (1.000000)",
      "score": 1, "linking_rule": "NEW", "created_at": "2026-09-29 07:48:47.177" },
    { "interaction_id": "0x229", "golden_id": "0x21b", "entry": "Interaction -> update GoldenID: old(0x22a) new(0x21b) [1.000000]",
      "score": 1, "linking_rule": "NOTIFICATION", "created_at": "2026-09-29 08:09:30.087" }
  ]
}
```

## Patient Portal API

Optional. Served by `patient-portal-mediator` on the `NP Patient Portal` channel (`^/patient-portal/.*$`, GET only, role
`patient-portal-clients`). The caller is the patient portal BFF (Keycloak client `patient-portal`, DPoP-bound token like every
client). The patient's own session travels in `X-Patient-Token`: a JWT verified by the mediator, either HS256 with
`PORTAL_PATIENT_SHARED_SECRET` (development) or RS256 against `PORTAL_PATIENT_JWKS_URL` (production). Its `gid` claim
(`PORTAL_GID_CLAIM`) names the patient's golden record.

| Method and path | Purpose | Notes |
| --- | --- | --- |
| `GET /patient-portal/resolve?healthId=<id>` | Resolve a Health ID to the patient | `404` for an unknown Health ID |
| `GET /patient-portal/summary` | Encounters, observations, reports and documents of the patient named by `X-Patient-Token` | `401` without a valid patient token; never returns another patient's data |

The mediator reads HAPI with its own read-only client `patient-portal-mediator`. HAPI lets only the clients listed in
`NP_PHONE_LOOKUP_CLIENT_IDS` (default `patient-portal-mediator`) search `Patient?telecom=`, for the portal's OTP login.

## Appendix A. Error Code Reference

**Consolidated HTTP status reference**

| HTTP status | Endpoints | Meaning |
| --- | --- | --- |
| 400 | Keycloak token | `DPoP proof is missing` or another invalid token request |
| 400 | `/transform/cdrs` | Row failed validation (per row), empty array, more than 100 rows, or body not JSON |
| 400 | `/fhir/{type}` writes | Conditional reference on the shared MRN system, or not URL-encoded |
| 400 | `GET /fhir/{type}` | Search not scoped to one patient ("Search scoping rules") |
| 400 | `/admin/.../merge`, `/admin/.../dismiss` | `X-Admin-User` or `survivorUid` missing or invalid, or merge failed before any change |
| 401 | All OpenHIM channels | Token, DPoP proof or channel role check failed (empty body) |
| 401 | HAPI, identity and transform mediators | Token missing, invalid or expired |
| 403 | `/fhir`, `/transform/cdrs` | Scope missing ("Scopes") or facility rule broken ("Facility Enforcement") |
| 404 | Any path | No channel matches the path and method, including every DELETE |
| 404 | `/fhir/{type}/{id}`, `/admin/review/tasks/{id}` and actions | Resource or review task not found |
| 409 | `/fhir/Patient`, `/fhir`, `/transform/cdrs` | Patient changed by a concurrent request (resend), or Health ID held by another person or retired |
| 409 | `/admin/.../merge`, `/admin/.../dismiss` | Task already resolved, or being resolved by another administrator |
| 412 | `/fhir/{type}` writes | Conditional reference matched more than one Patient |
| 415 | `/transform/cdrs`, `/fhir` Bundle | Unsupported content type |
| 422 | `/fhir`, `/fhir/{type}`, `/fhir/Patient` | NP Core profile violation; Health ID not issued by the platform; caller's NHFR Organization not found or ambiguous |
| 500 | `/admin/.../merge` | `MERGE_PARTIAL`; retry the same call |
| 502, 504 | `/fhir/Patient`, `/fhir` Bundle, `/transform/cdrs` | JeMPI or HAPI failure, Health ID allocation failure, or a mediator unreachable or timed out |

## Appendix B. Client Helper Scripts

The single-stack repository provides shell helpers for testing and onboarding clients. The hospital-side adapter performs the same steps internally.

**Client helper scripts**

| Script | Usage | Purpose |
| --- | --- | --- |
| `scripts/get-hospital-token.sh` | `get-hospital-token.sh <client-id>` | Sign a client assertion with `keys/<client-id>.key.pem`, send a DPoP proof and print the access token |
| `scripts/dpop-proof.sh` | `dpop-proof.sh <key.pem> <METHOD> <URL> [access_token]` | Print a DPoP proof; pass the token for OpenHIM requests (adds `ath`) |
| `scripts/onboard-client.sh` | `onboard-client.sh <client-id> "<name>" <type>` | Create or update the keypair, Keycloak client, mapper, scopes of the type and OpenHIM client. Type `admin-portal` is granted only to client `admin-portal`. An existing client without a local private key keeps its registered key. |
| `scripts/onboard-facility.sh` | `onboard-facility.sh <nhfr> "<name>" [hospital\|laboratory]` | Create the HAPI Organization with the onboarding client, then onboard the facility's client |

CDRS smoke test from the single-stack README:

```bash
TOKEN="$(./scripts/get-hospital-token.sh 3130400221)"
URL=https://localhost:5000/transform/cdrs

curl -k -sS -X POST "$URL" \
  -H "Authorization: DPoP $TOKEN" \
  -H "DPoP: $(./scripts/dpop-proof.sh keys/3130400221.key.pem POST "$URL" "$TOKEN")" \
  -H 'Content-Type: application/json' \
  -d '[{
    "hospital_patient_number":"2405078",
    "encounter_number":"SMOKE-1",
    "first_name":"DEMO",
    "last_name":"SYNPATIENT",
    "sex":"Female",
    "dob":"1990-01-15",
    "phone_number":"9841000001",
    "department_type":"C",
    "department_id":"22",
    "department_name":"Family Medicine",
    "visit_date_ad_time":"2026-07-28 00:02:00.000"
  }]'
```
