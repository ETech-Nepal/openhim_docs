# 15. Data Flows

Every flow of the platform, from the token request to the merge. The process view (DFD level 1):

![DFD level 1](diagrams/dfd-level-1.png)

## Data Flows

### Obtaining a Token and Calling OpenHIM

"Token request and authenticated call through OpenHIM" shows how a client obtains a DPoP-bound token and calls a channel. The details are specified in the API reference (`docs/16-api-reference.md`).

![Token request and authenticated call through OpenHIM](diagrams/flow1-token.png)

*Token request and authenticated call through OpenHIM*

### CDRS Rows

"CDRS rows through the transform mediator, identity mediator, JeMPI and HAPI" shows a CDRS request. The adapter posts an array of up to 100 rows to `/transform/cdrs`. Each row is validated, mapped and written on its own, so one bad row fails alone and the adapter resends only that row; the response carries one result per row. The steps are idempotent:

- The Patient goes to the identity mediator ("Single Patient"). A repeat registration resolves to the same golden record and the same Health ID, and updates the same resource with a version check (`If-Match`), so concurrent registrations of one person cannot overwrite each other.
- The Encounter is a conditional create keyed on `http://nhfr.digitalhealth.gov.np/<NHFR>|<encounter number>`, written to HAPI with the hospital's own token. A repeat send answers `200 OK` for the existing Encounter (`evidence/16`).
- The same person arriving from another hospital resolves to the same golden record. The Patient keeps both hospitals' MRNs, each under its own facility-scoped system (`evidence/18`). `managingOrganization` stays the first registering facility.

![CDRS rows through the transform mediator, identity mediator, JeMPI and HAPI](diagrams/flow2-cdrs-ingest.png)

*CDRS rows through the transform mediator, identity mediator, JeMPI and HAPI*

### FHIR Bundles

A client-built `batch` or `transaction` Bundle posted to `/fhir` follows the same path without the mapping step. The transform mediator validates it against NP Core, sends each Patient entry to the identity mediator, rewrites references to those Patients to their Health ID, and posts the remaining entries to HAPI with the client's token. The response is the `batch-response` or `transaction-response` Bundle (`evidence/25`).

### Single Patient

`POST /fhir/Patient` or `PUT /fhir/Patient/<id>` goes to the identity mediator:

1. MRNs sent on the shared `hospital-mrn` system are moved to the caller's system `…/hospital-mrn/<NHFR>` with type `MR`; another facility's namespace is refused (`403`, `evidence/37`).
2. A Health ID candidate is reserved in the `health_ids` table and sent to JeMPI `/crRegister` as the `auxId`. A new golden record binds the reservation; an existing golden record keeps its Health ID and the reservation is released.
3. An existing Patient is updated with `PUT Patient/<id>` and `If-Match`; other hospitals' MRNs are kept. A new Patient is created with `If-None-Exist` on the Health ID. A concurrent change answers `409` (resend). The response is `201` for a new person and `200` for an existing one (`evidence/35`, `36`).

The identity mediator writes to HAPI with its own client token; HAPI accepts Patient writes from no other client.

Every hop is recorded by OpenHIM as an orchestration of the client's transaction. "OpenHIM Console trace of a new patient registration (verification run, synthetic data)" shows the trace of a new patient's registration from the verification run: the JeMPI registration and candidate lookup, the HAPI search by Health ID, and the HAPI create.

![OpenHIM Console trace of a new patient registration (verification run, synthetic data)](screenshots/openhim-console-tx-patient-new.png)

*OpenHIM Console trace of a new patient registration (verification run, synthetic data)*

### Clinical Writes and Reads

All other FHIR requests go from OpenHIM straight to HAPI with the client's token. "HAPI access rules" summarises the access rules the plugin enforces.

**HAPI access rules**

| Request | Rule |
| --- | --- |
| Any request except `GET /metadata` | Requires a valid token from the realm (RS256, JWKS, issuer, expiry); otherwise `401` |
| Any read or write | Requires the SMART scope for the resource type and action; every Bundle entry is checked on its own; otherwise `403` |
| Patient create or update | Only from the identity mediator's client; otherwise `403` |
| Create | The resource gets the caller's `source-facility` tag; an Encounter gets the caller's Organization as `serviceProvider` (`evidence/38`) |
| Update | Only the facility in the stored resource's `source-facility` tag may update it (`403`, `evidence/39`) |
| Identifier or conditional URL in another facility's NHFR namespace | `403` (`evidence/40`) |
| Conditional reference on the shared `hospital-mrn` system | `400`; use the facility-scoped MRN system or the Health ID (`evidence/41`) |
| Conditional reference whose identifier system has no path and is not URL-encoded | `400`; HAPI 8.12's validator would otherwise fail with `500` (`evidence/48`) |
| Conditional reference matching several Patients | Refused by HAPI (`412`) |
| Literal reference to a retired (merged) Patient | Rewritten to the survivor before storage |
| Organization or Practitioner write | No facility scope allows it (`403`, `evidence/42`); the onboarding client writes them (`evidence/43`) |
| Patient search | Needs `identifier` or `_id` |
| Clinical search | Needs `patient` or `subject` (`400` otherwise, `evidence/32`, `33`) |
| Chained or modified parameters, wildcard `_include`, Binary search, type or system history | `400` `not-supported` (`evidence/34`) |
| `_count` | Capped at 100 |

### Duplicate Review and Merge

"Duplicate review and merge" shows the duplicate review and merge flow, run by the identity mediator. The task is locked for the whole merge, so no second merge or dismissal of the same pair can run at the same time. JeMPI is updated first because it is the identity source of truth. Survivor and loser are written with `If-Match`. If HAPI then fails, the task is `MERGE_PARTIAL`, and retrying the merge completes it. After the losing Patient is retired, clinical records are moved once more, so records written during the merge also reach the survivor. The loser's Health ID is marked `retired` with `replaced_by` set to the survivor's, and is never reissued. Merge and dismiss require the `X-Admin-User` header (`400` without it, `evidence/52`).

![Duplicate review and merge](diagrams/flow5-merge.png)

*Duplicate review and merge*
