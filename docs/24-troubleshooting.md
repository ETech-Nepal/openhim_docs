# 24. Troubleshooting

## Troubleshooting

**Troubleshooting reference**

| Symptom | Check and resolution |
| --- | --- |
| JWT `401` with a valid token | Confirm `KEYCLOAK_ISSUER` equals the token `iss` exactly, and that `docker compose exec openhim-core wget -qO- $KEYCLOAK_ISSUER/protocol/openid-connect/certs` returns keys |
| `401` only for DPoP-bound tokens | The proof must be fresh (single-use `jti`, `iat` within 5 minutes), signed with the client's own key, and name the exact method and URL; `PUBLIC_BASE_URL` must equal the scheme, host and port the client calls |
| `DPoP proof is not active` from Keycloak | The client host clock is off by more than a few seconds; synchronise the time |
| Mediator restarts with `OPENHIM_PASSWORD` invalid | Update `env/identity-mediator.env` and `env/transform-mediator.env` with the current password of `mediators@openhim.local`, then recreate the mediators |
| `identity-mediator` does not start: key file missing | Onboard its client first ("Step 8: Platform Clients and HAPI Channels"); if Docker created a directory at `keys/identity-mediator.key.pem`, remove it and onboard again |
| `.env` change had no effect | A `restart` does not reload environment files; use `docker compose up -d --force-recreate <service>` |
| `realm-management` missing in Keycloak roles | Select realm `openhie`, then **Role mapping**, **Assign role**, **Filter by clients** |
| Facility token refused by OpenHIM | The OpenHIM client ID, the mapper `sub` and the Organization NHFR identifier must all be the same code; the client must have role `hospital` or `laboratory` |
| `403` from HAPI with `lacks scope` | The token does not carry the SMART scope; compare its `scope` claim with `keycloak/client-types.json` and run `onboard-client.sh` for the client again |
| `403` from HAPI on a Patient write | Patients are written only through `/fhir/Patient` (identity mediator); check that the Patient channel exists with priority 1 |
| `400` `Search must be scoped to one patient` | Expected for unscoped searches; add `patient`, `subject`, `identifier` or `_id` |
| `404` at `:5000/<path>` | No channel matches (every DELETE and every `/ingest` call gets `404`); confirm the channel exists and is enabled; restart the mediator, or run `apply-hapi-channels.sh`, to re-create the channels |
| `422` `No Organization has NHFR identifier …` | Onboarding did not create the hospital's Organization, or there are two; keep exactly one per NHFR code |
| `502`, `JeMPI register failed` | Check `JEMPI_BASE_URL` in `env/identity-mediator.env`; test `countRecords` from the host and from inside the container |
| HAPI rejects a resource | Read the returned `OperationOutcome`; request validation is enabled |
| HAPI rejects every address (`HAPI-3004`) | The IG is not stored or not indexed; confirm `installMode: STORE_AND_INSTALL` and the Lucene settings, then recreate HAPI with fresh `hapi-db-data` and `hapi-lucene-data` volumes |
| Merge returns `MERGE_PARTIAL` | JeMPI merged, HAPI did not finish; retry the same merge with the same `survivorUid` |
| `address already in use` on port 80 | Both Caddy profiles started; run only one |
| Caddy certificate failures | A subdomain does not resolve to this host yet, or port 80 is blocked |
| Console loads but every action fails | The Console is not pointed at the public API host; set the `OPENHIM_CONSOLE_*` variables |

Diagnostic bundle to attach to a support request:

```bash
docker compose ps
docker compose logs --tail 100 openhim-core fhir identity-mediator transform-mediator
curl -k -s https://localhost:8080/heartbeat
curl -fsS http://localhost:8083/realms/openhie/.well-known/openid-configuration | jq .issuer
grep -H '^KEYCLOAK\|^DOMAIN\|^VPS_IP\|^PUBLIC_BASE_URL' .env
```
