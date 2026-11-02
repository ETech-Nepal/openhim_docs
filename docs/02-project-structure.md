# 02. Project Structure

The platform is split over three code repositories and this documentation repository.
Operators need only `openhim_single`; it pulls published images and does not need the
source tree.

| Repository | Local folder | Role | State on 2 November 2026 |
| --- | --- | --- | --- |
| [openhim](https://github.com/ETech-Nepal/openhim) | `openhie/` | Source: mediators, HAPI plugin, Keycloak client types, JeMPI link configuration, CI | `f757d43`, pushed; images built from `74c064e` |
| [openhim_single](https://github.com/ETech-Nepal/openhim_single) | `single_stack/` | Deployment: Compose, templates, scripts | `0ca5d31` plus uncommitted restructure changes |
| [openhim-script](https://github.com/ETech-Nepal/openhim-script) | `FHIR_mediator/` | Hospital-side adapter (Python) | `e4cbb92`, pushed |
| openhim_docs | `openhim_docs/` | This documentation | — |

## Source repository (`openhim`)

```text
openhie/
├── services/
│   ├── identity-mediator/        # TypeScript, Node.js 24; Patient writes, Health IDs, review and merge
│   │   ├── src/patient/          # register.ts (registration flow), healthId.ts (format, Damm)
│   │   ├── src/db/               # pool.ts, healthIds.ts (register), reviewRepo.ts (review queue)
│   │   ├── src/services/         # scanner.ts (duplicate scan), mergeService.ts
│   │   ├── src/providers/        # jempiProvider.ts
│   │   ├── src/scripts/          # backfill-health-ids.ts, migrate-mrn-systems.ts
│   │   └── test/                 # 43 tests (node:test, needs PostgreSQL)
│   ├── fhir-transform-mediator/  # TypeScript, Node.js 24; config-driven apps cdrs-v1, fhir-bundle-v1
│   │   └── test/                 # 25 tests
│   └── patient-portal-mediator/  # TypeScript, Node.js 24; optional, read-only patient view
├── hapi-interceptors/            # Java 21, Maven: AccessInterceptor.java, Rules.java, TokenVerifier.java
│   └── it/                       # integration checks against the real HAPI 8.12 image
├── keycloak/                     # realm-export.json, client-types.json, helper scripts
├── jempi-config/                 # config-reference-link-dp.json + README (JeMPI link rules)
├── hapi-config/                  # application.yaml, np.core-1.0.0.tgz
├── openhim-config/               # hapi-channels.json
├── e2e/                          # up.sh / down.sh: local stack with a JeMPI stub (behaviour checks only)
├── docker-compose.yml            # builds the services from source, for development
├── CRITICAL-FIXES.md             # the restructure plan and the defects it fixes
└── .github/workflows/            # validate-mediators.yml, publish-images.yml (actions v5)
```

## Deployment repository (`openhim_single`)

```text
single_stack/
├── docker-compose.yml        # project "openhim", network "openhim"
├── .env.example              # secrets, URLs, OPENHIE_IMAGE_TAG
├── env/                      # identity-mediator, transform-mediator, patient-portal-mediator .env.example
├── hapi-config/              # application.yaml, np.core-1.0.0.tgz
├── hapi-db/init/10-roles.sh  # creates roles and databases keycloak, identity
├── jempi-config/             # link configuration mounted into the identity mediator
├── keycloak/                 # realm-export.json, client-types.json
├── mediator-config/transform # apps.json, channels.json, apps/, mappings/
├── openhim-config/           # production.json (Basic auth off), hapi-channels.json
├── keys/                     # client key pairs (Git-ignored)
├── scripts/                  # see 06-automated-setup.md
├── Caddyfile, Caddyfile.ip   # vps and vps-ip profiles
└── README.md
```

## Images

| Image | Tag | Built from |
| --- | --- | --- |
| `ghcr.io/etech-nepal/openhie-hapi` | `OPENHIE_IMAGE_TAG` (`74c064e…`) | `hapiproject/hapi:v8.12.0-1` + `hapi-interceptors` |
| `ghcr.io/etech-nepal/openhie-identity-mediator` | `OPENHIE_IMAGE_TAG` | `node:24.22.1-alpine` |
| `ghcr.io/etech-nepal/fhir-transform-mediator` | `OPENHIE_IMAGE_TAG` | `node:24.22.1-alpine` |
| `ghcr.io/etech-nepal/openhie-patient-portal-mediator` | `OPENHIE_IMAGE_TAG` | `node:24.22.1-alpine` |
| `ghcr.io/etech-nepal/openhim-core` | `master` | ETech-Nepal build of OpenHIM 8.5.1 (JWKS and DPoP) |
| `ghcr.io/etech-nepal/openhim-console` | `master` | ETech-Nepal build of Console 1.18.2 |
| `quay.io/keycloak/keycloak` | `26.7.2` | upstream |
| `postgres` / `mongo` / `caddy` | `16-alpine` / `4.0` / `2-alpine` | upstream |

The `Publish mediator images` workflow (manual trigger) runs the validation workflow, then
pushes each image tagged with the commit SHA.

## Outside the repositories

| Item | Location |
| --- | --- |
| Administration portal (BFF + React UI) | Local folder `admin_portal/`; no remote repository identified. BFF authenticates as `admin-portal` with `private_key_jwt` and DPoP |
| JeMPI | Upstream JeMPI repository, deployed with its own scripts (`devops/linux/docker`) and the Nepal link configuration |
