# Documentation Index

This set describes the platform as released at `openhie` commit `74c064e` (2 November
2026): OpenHIM Core as the interoperability layer, HAPI FHIR with the access-rules plugin
as the clinical store, the identity and transform mediators, Keycloak for client
authentication, and JeMPI as the master patient index. Every claim was checked against the
source and the evidence run of 2 November 2026; the screenshots come from that deployment
and show synthetic data only.

## Document map

| # | Document | Covers |
| --- | --- | --- |
| 01 | [System overview](01-system-overview.md) | Components, what each one does |
| 02 | [Project structure](02-project-structure.md) | Repositories, directory trees, images |
| 03 | [System requirements](03-system-requirements.md) | Host, tools, external dependencies, services |
| 04 | [Linux installation](04-linux-installation.md) | Preparing a fresh host |
| 05 | [VPS deployment](05-vps-deployment.md) | Step-by-step deployment runbook |
| 06 | [Automated setup](06-automated-setup.md) | The single-stack scripts |
| 07 | [Manual setup](07-manual-setup.md) | Every scripted step done by hand |
| 08 | [GUI guide](08-gui-setup.md) | OpenHIM Console, Keycloak, JeMPI web interface, administration portal |
| 09 | [Configuration reference](09-configuration-reference.md) | Every environment variable and required setting |
| 10 | [Databases](10-database.md) | Stores, the identity schema, profiles and identifier systems |
| 11 | [MPI (JeMPI)](11-mpi-jempi.md) | Registration, matching, duplicate review, merge, JeMPI deployment |
| 12 | [Nepal Health ID generation](12-patient-id-generation.md) | Format, algorithm, register |
| 13 | [Health ID and golden record](13-hid-generation.md) | How the Health ID relates to the JeMPI golden UID |
| 14 | [System architecture](14-system-architecture.md) | Components, network exposure, deployment |
| 15 | [Data flows](15-data-flow-diagrams.md) | Token, CDRS, Bundle, Patient, clinical, merge flows |
| 16 | [API reference](16-api-reference.md) | Every endpoint, request, response and error |
| 17 | [Reverse proxy, domain and TLS](17-nginx-domain-ssl.md) | Caddy, DNS records, Console API address |
| 18 | [Service management](18-service-management.md) | Compose lifecycle, applying changes |
| 19 | [Security](19-security.md) | Controls, trust boundaries, facility enforcement |
| 20 | [Logging and monitoring](20-logging-monitoring.md) | Logs, health endpoints |
| 21 | [Backup and restore](21-backup-restore.md) | Per-store procedures |
| 22 | [Upgrade and redeployment](22-upgrade-redeployment.md) | New release, upgrade from the earlier release |
| 23 | [Rollback and disaster recovery](23-rollback-disaster-recovery.md) | Rollback, full reset |
| 24 | [Troubleshooting](24-troubleshooting.md) | Symptom and resolution |
| 25 | [Verification checklist](25-verification-checklist.md) | Acceptance checks and the recorded results |
| 26 | [Script, CLI and GUI matrix](26-gui-script-manual-matrix.md) | Which operations each tool supports |
| — | [ToR pack](tor/README.md) | Architecture, authentication, API, NP Core, identity, adapter, test report, evidence |
| — | [diagrams/](diagrams/README.md) | Mermaid sources and rendered PNGs |
| — | [screenshots/](screenshots/README.md) | Screenshot index |
| — | [examples/](examples/README.md) | Sample environment file, Caddy files, payloads |

Top-level guides: [SETUP-LINUX.md](../SETUP-LINUX.md), [SETUP-WINDOWS.md](../SETUP-WINDOWS.md),
[VPS-DEPLOYMENT.md](../VPS-DEPLOYMENT.md), [ARCHITECTURE-AND-DFD.md](../ARCHITECTURE-AND-DFD.md),
[ARCHITECTURE-DECISIONS.md](../ARCHITECTURE-DECISIONS.md), [HID-GENERATION-FLOW.md](../HID-GENERATION-FLOW.md).

## Terminology

| Term | Meaning |
| --- | --- |
| OpenHIM Core | The router. Authenticates clients (token and DPoP proof), routes by channel, logs every transaction |
| Mediator | A Node.js service registered with OpenHIM. There are two platform mediators (identity, transform) and one optional (patient portal) |
| Access-rules plugin | Java interceptor built into the `openhie-hapi` image; enforces token, scopes, facility ownership and search limits inside HAPI |
| HAPI FHIR | The clinical FHIR R4 server (PostgreSQL), validating against NP Core 1.0.0 |
| JeMPI | The master patient index, deployed as its own Docker Swarm stack |
| Golden record, golden UID | JeMPI's identity for one person, for example `0x17` |
| Nepal Health ID | Two letters, six random digits and a Damm check digit, for example `IH9625308`; issued only by the identity mediator |
| NHFR code | Nepal Health Facility Registry code; the facility's Keycloak client ID, token `sub` and OpenHIM client ID |
| Client type | `hospital`, `laboratory`, `admin-portal`, `onboarding`, `identity-mediator`, `patient-portal-mediator`; sets the SMART scopes (`keycloak/client-types.json`) |
| Channel | An OpenHIM routing rule: URL pattern, methods, allowed roles, route |
