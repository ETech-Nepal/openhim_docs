# 06. Automated Setup (single-stack scripts)

All scripts are in `single_stack/scripts/`. Run them from the single-stack directory.
They prompt for passwords and never write them to shell history or disk. Each one is
idempotent unless stated.

| Script | Does | Prompts for | When |
| --- | --- | --- | --- |
| `create-realm-client-admin.sh` | Creates Keycloak user `hie-client-admin` in realm `openhie` with `realm-management/manage-clients` | Keycloak bootstrap admin, new user's password | Once, first start |
| `apply-realm-config.sh` | DPoP client policy `dpop-for-all-clients`; one client scope per SMART scope in `keycloak/client-types.json`; removes demo client and user | Keycloak bootstrap admin | First start and after every upgrade |
| `create-mediator-role.sh` | OpenHIM role `mediator-registration` (register, heartbeat, own channels) | OpenHIM root | Once |
| `onboard-client.sh <id> "<name>" <type> [--allow-admin-role]` | RSA key pair in `keys/`, DPoP-bound `private_key_jwt` Keycloak client with `sub` mapper and the type's scopes, and the OpenHIM client where the type calls OpenHIM. An existing client keeps its registered key when no local private key exists | `hie-client-admin`, OpenHIM root | Each platform client |
| `onboard-facility.sh <nhfr> "<name>" [hospital\|laboratory]` | HAPI Organization (with the `onboarding` client's token), then `onboard-client.sh` | as above | Each hospital or laboratory |
| `apply-hapi-channels.sh` | Creates or updates the `NP FHIR read` and `NP FHIR write` channels from `openhim-config/hapi-channels.json` | OpenHIM root | First start and after every change to that file |
| `get-hospital-token.sh <client-id>` | Prints a DPoP-bound access token (client assertion signed with `keys/<id>.key.pem`) | — | Testing, smoke test |
| `dpop-proof.sh <key.pem> <METHOD> <URL> [token]` | Prints a fresh DPoP proof; with a token it adds `ath` | — | Every OpenHIM call from the shell |

## Order on a new host

```bash
docker compose up -d hapi-db mongo-db keycloak openhim-core openhim-console fhir
./scripts/create-realm-client-admin.sh
./scripts/apply-realm-config.sh
./scripts/create-mediator-role.sh          # then create mediators@openhim.local in the Console
./scripts/onboard-client.sh onboarding "Platform onboarding" onboarding
./scripts/onboard-client.sh identity-mediator "Identity mediator" identity-mediator
./scripts/onboard-client.sh admin-portal "Patient Admin Portal" admin-portal
./scripts/apply-hapi-channels.sh
docker compose up -d identity-mediator transform-mediator
./scripts/onboard-facility.sh <NHFR_CODE> "<Hospital name>" hospital
```

Optional patient portal:

```bash
./scripts/onboard-client.sh patient-portal-mediator "Patient portal mediator" patient-portal-mediator
./scripts/onboard-client.sh patient-portal "Patient Portal BFF" patient-portal
docker compose up -d patient-portal-mediator
```

The full procedure with expected results is in [05-vps-deployment.md](05-vps-deployment.md);
each step done by hand is in [07-manual-setup.md](07-manual-setup.md).

## Legacy scripts

`openhie/keycloak/` still holds the scripts of the earlier source-tree layout
(`setup.sh`, `deploy-vps.sh`, `onboard-hospital.sh`, `create-jwt-client.sh` and their
PowerShell versions). `setup.sh` and `onboard-hospital.sh` give hospitals the retired
OpenHIM role `np-fhir-clients`, and none of them assigns SMART scopes. Do not use them for the
current platform.
