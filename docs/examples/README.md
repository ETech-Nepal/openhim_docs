# examples/

Copy-ready samples. All secrets are empty placeholders; never commit a filled-in copy.

| File | Use | Source |
| --- | --- | --- |
| `environment.example` | The single-stack root `.env` and the three mediator `env/*.env` templates in one file | `single_stack/.env.example`, `single_stack/env/*.env.example` |
| `Caddyfile-domain.conf` | Reference copy of the `vps` reverse proxy | `single_stack/Caddyfile` |
| `Caddyfile-ip.conf` | Reference copy of the `vps-ip` test proxy | `single_stack/Caddyfile.ip` |
| `cdrs-row.sample.json` | Synthetic CDRS request body (array of rows) for `POST /transform/cdrs` | Smoke test, [05](../05-vps-deployment.md) |
| `patient.sample.json` | Synthetic NP Core Patient for `POST /fhir/Patient` | Evidence case 35 |

Use the real templates in `single_stack/` when deploying; these copies are for reading.

Send the CDRS sample (after onboarding the hospital):

```bash
TOKEN="$(./scripts/get-hospital-token.sh <NHFR_CODE>)"
URL=https://localhost:5000/transform/cdrs
curl -k -sS -X POST "$URL" -H "Authorization: DPoP $TOKEN" \
  -H "DPoP: $(./scripts/dpop-proof.sh keys/<NHFR_CODE>.key.pem POST "$URL" "$TOKEN")" \
  -H 'Content-Type: application/json' -d @cdrs-row.sample.json
```
