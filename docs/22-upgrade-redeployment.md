# 22. Upgrade and Redeployment

## Upgrade and Rollback

### Upgrading the Platform Images

The three platform images (`openhie-hapi`, `openhie-identity-mediator`, `fhir-transform-mediator`) are published by the `Publish mediator images` workflow in the `openhie` repository, tagged with the commit SHA. `.env` selects the tag with `OPENHIE_IMAGE_TAG`.

1. Take a full backup ("Backup and Restore").
2. Record the current tag: `grep '^OPENHIE_IMAGE_TAG' .env > .last-deploy`.
3. Set `OPENHIE_IMAGE_TAG` to the new commit SHA.
4. Compare the new `env/*.env.example` files with the current `env/*.env` and add any new variables.
5. Apply:

```bash
docker compose pull
docker compose up -d
./scripts/apply-realm-config.sh
./scripts/apply-hapi-channels.sh
```

6. Run the verification in "Verification".

### Upgrading from the Earlier Release

A stack that runs the earlier release has the services `mediator`, `fhir-intake-mediator` and `admin-mediator`, Keycloak in development mode with its data in the `keycloak-data` volume, the review queue in database `admin_review`, and hospitals with OpenHIM role `np-fhir-clients`. The route `/ingest` no longer exists; CDRS rows go to `/transform/cdrs`. The single-stack README gives each command; the order is:

1. Before pulling the new files: back up all databases and the `keycloak-data` volume, export the `openhie` realm, and stop the three old mediators and Keycloak.
2. Pull the new files. Add the required values to `.env`; create `env/identity-mediator.env` and `env/transform-mediator.env`; delete the three old mediator environment files. Set the PostgreSQL superuser password to `HAPI_DB_PASSWORD`.
3. Run `hapi-db/init/10-roles.sh` once. It creates the roles and databases `keycloak` and `identity` and renames `admin_review` to `identity`.
4. Start Keycloak on PostgreSQL with the exported realm, which carries the hospital clients and their keys, then run `apply-realm-config.sh`.
5. Follow "Step 5: First OpenHIM Login and Mediator User" steps 4 to 6, "Step 8: Platform Clients and HAPI Channels" and "Step 9: Start the Mediators".
6. In the OpenHIM Console, delete the old channels `NP FHIR Orchestrator` and `NP FHIR Intake` and the old mediators. Left in place, the old `/fhir` channel would still match requests.
7. Run `onboard-client.sh <NHFR_CODE> "<name>" hospital` for every existing hospital. This moves it to role `hospital` and adds its scopes; its registered key is kept.
8. Load the Health IDs already in HAPI into the register, then move MRNs stored on the shared `hospital-mrn` system to each hospital's own system (a dry run first, then `--apply`):

```bash
docker compose exec identity-mediator node dist/scripts/backfill-health-ids.js
docker compose exec identity-mediator node dist/scripts/migrate-mrn-systems.js
docker compose exec identity-mediator node dist/scripts/migrate-mrn-systems.js --apply
```

9. Run the verification in "Verification", then remove the `keycloak-data` volume.

> Important: Hospital adapters must be updated to the current `FHIR_mediator` version, which posts to `/transform/cdrs` and `/fhir` (an older version posts to `/ingest` and receives `404`); set `OPENHIM_URL` in the adapter's `.env` to the public OpenHIM address. The administration portal BFF authenticates with the `admin-portal` key (private-key JWT and DPoP): set `OPENHIM_PUBLIC_BASE_URL`, `KEYCLOAK_TOKEN_URL` and `KEYCLOAK_ISSUER` in its `.env` and mount the key. OpenHIM no longer accepts Basic authentication.

### Base Image Upgrades

**Base image upgrade risks**

| Image | Risk |
| --- | --- |
| `hapiproject/hapi` (base of `openhie-hapi`, pinned to `v8.12.0-1`) | HAPI migrates its schema at start-up; the migration is irreversible. Back up `hapi` first and test on a copy. The access-rules module is built against the HAPI version: change `hapi.version` in `hapi-interceptors/pom.xml` and rerun its integration tests (`it/run.sh`) before publishing a new image. |
| `postgres:16-alpine` | Same major version is safe; a major upgrade needs dump and restore |
| `mongo:4.0` | Major upgrades need the documented dump and restore path |
| `quay.io/keycloak/keycloak:26.7.2` | Export the realm first |
| `ghcr.io/etech-nepal/openhim-core:master`, `openhim-console:master` | Unpinned tags; pin to a digest for production and confirm the `authentication_jwt_*` settings after an update |
| `node:24.22.1-alpine` (base of the mediator images) | Stay on Node.js 24 LTS 24.22.1 or later (security advisory NCSC-1146-115-05); `engines.node` in each `package.json` enforces it |
| `caddy:2-alpine` | Low risk; run `caddy validate` afterwards |

### Rollback

1. Stop the mediators: `docker compose stop identity-mediator transform-mediator`.
2. Restore the previous `OPENHIE_IMAGE_TAG` in `.env` from `.last-deploy`.
3. `docker compose up -d`, then run the verification in "Verification".
4. If the failed upgrade changed a database (for example a HAPI schema migration), restore that database from the pre-upgrade backup ("Backup and Restore"). Database changes do not roll back with the images.
