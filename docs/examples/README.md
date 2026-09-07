# examples/

Copy-ready samples referenced by the docs. **All secrets are placeholders** —
replace before use. Never commit a filled-in copy.

| File | Use | Real source in repo |
|---|---|---|
| `environment.example` | annotated superset of all five `.env` files | `*/.env.example`, root `.env` (from `deploy-vps.sh`) |
| `Caddyfile-domain.conf` | reference copy of the `vps` reverse proxy | `Caddyfile` |
| `Caddyfile-ip.conf` | reference copy of the `vps-ip` test proxy | `Caddyfile.ip` |
| `patient.sample.json` | synthetic Patient for `POST /fhir/Patient` | `DEMO.md` §5 |
| `cdrs-row.sample.json` | synthetic raw CDRS row for `POST /ingest` | `keycloak/SETUP.md` §8b |

Apply the env sample per service:

```bash
# each service reads only its own keys; the rest are ignored
cp docs/examples/environment.example mediator/.env
# then delete the lines that don't belong to `mediator` and fill placeholders
```
