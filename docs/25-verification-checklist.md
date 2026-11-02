# 25. Verification Checklist

## Verification

### CDRS Smoke Test

Finish facility onboarding first. `get-hospital-token.sh` signs the client assertion with the hospital's private key and sends a DPoP proof, so Keycloak binds the token to that key. Every OpenHIM call then needs a fresh proof from `dpop-proof.sh`.

```bash
TOKEN="$(./scripts/get-hospital-token.sh <NHFR_CODE>)"
URL=https://localhost:5000/transform/cdrs

curl -k -sS -X POST "$URL" \
  -H "Authorization: DPoP $TOKEN" \
  -H "DPoP: $(./scripts/dpop-proof.sh keys/<NHFR_CODE>.key.pem POST "$URL" "$TOKEN")" \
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

Expected result: HTTP 200 with `correlationId` and one result; the result's `response` is a transaction-response Bundle containing the Patient (with `nepal-health-id` and `jempi-golden-uid` identifiers) and the Encounter. Send the same `encounter_number` again and confirm the Encounter entry returns `200 OK`, not a new `201 Created`. In the OpenHIM Console, Transactions, the request shows the `FHIR Middleware: cdrs-v1` channel with the identity and HAPI orchestrations. In domain mode, call `https://openhim.<DOMAIN>/transform/cdrs` without `-k`.

![OpenHIM Console trace of a CDRS request: validation, identity and dispatch orchestrations (verification run)](screenshots/openhim-console-tx-cdrs.png)

*OpenHIM Console trace of a CDRS request: validation, identity and dispatch orchestrations (verification run)*

### Acceptance Checklist

**Post-deployment acceptance checklist**

| Check | Command or location | Pass condition |
| --- | --- | --- |
| Containers up | `docker compose ps` | All `Up`; `hapi-db`, `keycloak`, `openhim-core`, `openhim-console` healthy (`fhir` has no health check) |
| OpenHIM heartbeat | `curl -kfsS https://localhost:8080/heartbeat` | JSON body |
| HAPI metadata | `curl -fsS http://localhost:8081/fhir/metadata` | CapabilityStatement |
| HAPI refuses requests without a token | `curl -s -o /dev/null -w '%{http_code}' http://localhost:8081/fhir/Patient/x` | `401` |
| NP Core loaded | ValueSet expansion command in "Step 4: Start the Platform Services" | `7` |
| Identity database | `docker exec hapi-db psql -U <DB_USER> -d identity -c '\dt'` | Lists `health_ids` and `review_tasks` |
| Realm issuer | `curl -fsS http://localhost:8083/realms/openhie/.well-known/openid-configuration \| jq .issuer` | Equals `KEYCLOAK_ISSUER` |
| JWKS reachable from OpenHIM | `docker compose exec openhim-core wget -qO- $KEYCLOAK_ISSUER/protocol/openid-connect/certs` | Returns keys |
| Mediators registered | OpenHIM Console, Mediators | Registered, heartbeats current |
| Channels present | OpenHIM Console, Channels | Six channels in "Expected channels" |
| JeMPI reachable | `docker compose exec identity-mediator wget -qO- <JEMPI_BASE_URL>/countRecords` | `{"goldenRecords":N,"interactions":M}` |
| CDRS | Smoke test above | `200`; repeat returns `200 OK` entries |
| Firewall (domain mode) | `sudo ufw status`; from off-box `nc -vz <SERVER_IP>` on 5000, 8080, 8081, 9000 | Only 22, 80, 443 open; all four refused |
| Keycloak administration console not published | From off-box `curl -s -o /dev/null -w '%{http_code}' https://keycloak.<DOMAIN>/admin/` | `404` |
| DPoP enforced for every client | Token request for any client without a DPoP proof | `400` `DPoP proof is missing` |
| JeMPI only through the tunnel, or only on the host when co-located | `curl <JEMPI_BASE_URL>/countRecords`; the same on the JeMPI public address (or, co-located, from off-box on port 50000) | Tunnel or host returns JSON; the public address fails |
| Reboot persistence | `sudo reboot`, then `docker compose ps` | All `Up` |

## API Check Results

The Status column gives the expected HTTP status. Pass means the evidence run of 2 November 2026 returned it.

**API checks**

| No. | Flow | Case | Status | Result |
| --- | --- | --- | --- | --- |
| 01 | auth | Token request (`private_key_jwt` and DPoP) | 200 | Pass |
| 02 | auth | Token request without DPoP proof (rejected) | 400 | Pass |
| 03 | auth | Valid DPoP request | 200 | Pass |
| 04 | auth | DPoP proof first use | 200 | Pass |
| 05 | auth | Replayed DPoP proof (rejected) | 401 | Pass |
| 06 | auth | Bearer token without DPoP proof (rejected) | 401 | Pass |
| 07 | auth | DPoP proof for another URL (rejected) | 401 | Pass |
| 08 | auth | DPoP proof for another method (rejected) | 401 | Pass |
| 09 | auth | DPoP proof signed by another key (rejected) | 401 | Pass |
| 10 | auth | No credentials (rejected) | 401 | Pass |
| 11 | access | Hospital client on admin channel (rejected) | 401 | Pass |
| 12 | access | Admin client on FHIR channel (rejected) | 401 | Pass |
| 13 | access | Disallowed method on CDRS channel (rejected) | 404 | Pass |
| 14 | access | Delete through OpenHIM (rejected) | 404 | Pass |
| 15 | cdrs | CDRS row: new patient | 200 | Pass |
| 16 | cdrs | CDRS same row again (idempotent) | 200 | Pass |
| 17 | cdrs | CDRS two rows in one request: second visit and a new patient | 200 | Pass |
| 18 | cdrs | CDRS same person at hospital B (cross-facility link) | 200 | Pass |
| 19 | cdrs | CDRS invalid row next to a valid one | 200 | Pass |
| 20 | cdrs | CDRS with unsupported content type | 415 | Pass |
| 21 | cdrs | CDRS near-duplicate A | 200 | Pass |
| 22 | cdrs | CDRS near-duplicate B (given-name typo) | 200 | Pass |
| 23 | cdrs | CDRS look-alike A | 200 | Pass |
| 24 | cdrs | CDRS look-alike B (different phone) | 200 | Pass |
| 25 | fhir-bundle | NP Core FHIR transaction Bundle | 200 | Pass |
| 26 | fhir-bundle | Bundle violating NP Core (no `Patient.name`) | 422 | Pass |
| 27 | fhir | Read Patient by id | 200 | Pass |
| 28 | fhir | Search Patient by Health ID | 200 | Pass |
| 29 | fhir | Search Encounters of a Patient | 200 | Pass |
| 30 | fhir | Search Encounters of a Patient from hospital B (continuity of care) | 200 | Pass |
| 31 | fhir | Search Organization by NHFR code | 200 | Pass |
| 32 | fhir | Search Patients without naming one (rejected) | 400 | Pass |
| 33 | fhir | Search Encounters without a patient (rejected) | 400 | Pass |
| 34 | fhir | Chained search (rejected) | 400 | Pass |
| 35 | fhir | Register Patient (`POST /fhir/Patient`) | 201 | Pass |
| 36 | fhir | Register same Patient again (same identity) | 200 | Pass |
| 37 | fhir | Patient with another hospital's MRN namespace (rejected) | 403 | Pass |
| 38 | fhir | Create Encounter (`POST /fhir/Encounter`) | 201 | Pass |
| 39 | fhir | Hospital B updates hospital A's Encounter (rejected) | 403 | Pass |
| 40 | fhir | Encounter in another hospital's namespace (rejected) | 403 | Pass |
| 41 | fhir | Reference by the shared MRN system (rejected) | 400 | Pass |
| 42 | fhir | Create Practitioner as a hospital (rejected) | 403 | Pass |
| 43 | fhir | Onboard Practitioner (onboarding client, HAPI) | 201 | Pass |
| 44 | fhir | Create Observation (`POST /fhir/Observation`) | 201 | Pass |
| 45 | fhir | Laboratory creates an Observation | 201 | Pass |
| 46 | fhir | Laboratory creates an Encounter (rejected) | 403 | Pass |
| 47 | fhir | Create DocumentReference with inline attachment | 201 | Pass |
| 48 | fhir | Conditional reference not URL-encoded (rejected) | 400 | Pass |
| 49 | admin | Scan for duplicate candidates | 200 | Pass |
| 50 | admin | List open review tasks | 200 | Pass |
| 51 | admin | Review task detail | 200 | Pass |
| 52 | admin | Merge without a named administrator (rejected) | 400 | Pass |
| 53 | admin | Merge without `survivorUid` (rejected) | 400 | Pass |
| 54 | admin | Merge duplicate pair | 200 | Pass |
| 55 | admin | Merge the same pair again (rejected) | 409 | Pass |
| 56 | admin | Golden record audit trail | 200 | Pass |
| 57 | admin | Dismiss a review task | 200 | Pass |

### Content Checks

The following content checks are made on the recorded evidence files at the evidence run.

**Content checks**

| Check | Evidence |
| --- | --- |
| New patient gets an NP Core Health ID (`use: official`, `type health-id`) and golden UID, and the Health ID is `active` in `health_ids` | `evidence/15`, `27` |
| Repeat send creates no Encounter | Both entries `200 OK` (`evidence/16`) |
| An invalid row fails alone; the valid row in the same request is stored | `evidence/19` |
| Same person at hospital B | Same Patient id and Health ID; both MRNs kept, each on its hospital's own `hospital-mrn/<NHFR>` system with `type MR` (`evidence/18`, `27`) |
| Hospital B reads hospital A's Encounters of a shared patient | `evidence/30` |
| Stored Patient and Encounter declare and satisfy NP Core profiles | `meta.profile` present; HAPI validation on (`evidence/27`, `29`) |
| NP Core violation rejected | `422` (`evidence/26`) |
| Created resources carry the caller's `source-facility` tag; the Encounter's `serviceProvider` is the caller | `evidence/38` |
| Missing scope names the scope | `lacks scope system/Practitioner.c`, `system/Encounter.c` (`evidence/42`, `46`) |
| Typo pair queued `likely`, look-alike pair queued `possible` | `evidence/50` |
| Merge updates JeMPI and HAPI; the second merge of the pair is refused | Interaction relinked; records moved; loser retired with `replaced-by`; `409` (`evidence/54`, `55`, `56`) |
| OpenHIM traces | CDRS trace shows validation, identity and dispatch; Patient traces show JeMPI, HAPI create and HAPI update with `If-Match` (`evidence/openhim-trace-*.json`) |
| Mediator health | Mediators registered, heartbeats current (`evidence/openhim-mediators.json`) |
