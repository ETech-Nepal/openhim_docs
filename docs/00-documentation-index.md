# OpenHIE (OpenHIM-first) Sandbox — Technical Documentation

This documentation set describes the system as it exists in this repository: an
OpenHIE-style interoperability stack built around **OpenHIM Core** as the
interoperability layer, **HAPI FHIR** as the clinical data store, an external
**JeMPI** master patient index, **Keycloak** for client authentication, and five
Node/Express **mediators** that orchestrate the flows between them.

> **Scope note.** Everything here is derived from the repository contents
> (`docker-compose.yml`, mediator source, `keycloak/` scripts, `hapi-config/`,
> `jempi-config/`, `Caddyfile*`, `keycloak/SETUP.md`, `SETUP-WINDOWS.md`,
> `DEMO.md`, `FHIR_MEDIATOR_IMPLEMENTATION.md`). Where a fact could not be
> established from the repo it is marked **Requires confirmation**.

## How the categories are marked

| Marker | Meaning |
|---|---|
| **Current implementation** | What the code / compose file actually does today. |
| **Required configuration** | What an operator must set for the system to work at all. |
| **Recommended production** | Hardening that is *not* in place today. |
| **Requires confirmation** | Not determinable from the repository. |

## Document map

| # | Document | Covers |
|---|---|---|
| 01 | [System overview](01-system-overview.md) | What the system is, components, request lifecycle |
| 02 | [Project structure](02-project-structure.md) | Directory tree, component inventory table |
| 03 | [System requirements](03-system-requirements.md) | OS, CPU/RAM/disk, ports, runtimes |
| 04 | [Linux installation](04-linux-installation.md) | Fresh Linux host preparation, Docker install |
| 05 | [VPS deployment](05-vps-deployment.md) | End-to-end runbook: fresh VPS → running system |
| 06 | [Automated setup](06-automated-setup.md) | `deploy-vps.sh`, `onboard-hospital.sh`, `setup.sh`, etc. |
| 07 | [Manual setup](07-manual-setup.md) | Every automated step done by hand |
| 08 | [GUI setup](08-gui-setup.md) | OpenHIM Console, Keycloak Admin Console, HAPI Tester |
| 09 | [Configuration reference](09-configuration-reference.md) | Every env var and config key |
| 10 | [Database](10-database.md) | HAPI Postgres, OpenHIM Mongo, `admin_review` Postgres, Dgraph (JeMPI) |
| 11 | [MPI / JeMPI](11-mpi-jempi.md) | Master patient index design, matching, dedup, duplicate review + merge |
| 12 | [Patient ID (Nepal Health ID) generation](12-patient-id-generation.md) | Damm-checked Health ID: trigger → algorithm → storage |
| 13 | [HID generation](13-hid-generation.md) | What "HID" means here, JeMPI golden UID, relationship to Health ID |
| 14 | [System architecture](14-system-architecture.md) | Architecture + deployment diagrams, written explanation |
| 15 | [Data flow diagrams](15-data-flow-diagrams.md) | DFD level 0/1/2 |
| 16 | [API reference](16-api-reference.md) | Every mediator endpoint, request/response, errors |
| 17 | [Reverse proxy, domain, SSL](17-nginx-domain-ssl.md) | Caddy (not nginx), DNS records, TLS, HTTPS enforcement |
| 18 | [Service management](18-service-management.md) | Docker Compose lifecycle, restart rules, boot persistence |
| 19 | [Security](19-security.md) | Auth model, trust boundaries, current vs recommended controls |
| 20 | [Logging & monitoring](20-logging-monitoring.md) | Log locations, health endpoints, diagnostics |
| 21 | [Backup & restore](21-backup-restore.md) | Per-store backup/restore procedures |
| 22 | [Upgrade / redeployment](22-upgrade-redeployment.md) | Safe new-version deploy, migrations, smoke tests |
| 23 | [Rollback & disaster recovery](23-rollback-disaster-recovery.md) | Rollback, failed-migration recovery, full reset |
| 24 | [Troubleshooting](24-troubleshooting.md) | Symptom → diagnosis → resolution → verification |
| 25 | [Verification checklist](25-verification-checklist.md) | End-to-end acceptance checklist |
| — | [GUI/script/manual matrix](26-gui-script-manual-matrix.md) | Which operations support script / CLI / GUI |
| — | [diagrams/](diagrams/README.md) | Mermaid `.mmd` sources for every diagram |
| — | [screenshots/](screenshots/README.md) | Screenshot placeholders + capture instructions |
| — | [examples/](examples/README.md) | `environment.example`, `Caddyfile` samples, synthetic payloads |

## Source traceability

Technical claims cite the file (and where useful, the function) they were derived
from, e.g. `mediator/src/fhir/healthId.js` `generateHealthId()`. The
Patient ID / HID algorithms are traced line-by-line in docs 12 and 13. Runbook
steps cite `keycloak/SETUP.md`, `SETUP-WINDOWS.md`, `DEMO.md`,
`jempi-config/README.md`, or `docker-compose.yml`.

## Fact vs. recommendation

- **Current implementation** and **Required configuration** describe the repo as
  it is.
- **Recommended production** items (concentrated in docs 18–23) are *not* in
  place — do not read them as existing behaviour.
- **Requires confirmation** marks anything not determinable from the repo
  (notably: the admin duplicate-review UI `admin_portal` and the CDRS dump
  script `FHIR_mediator/`, both referenced but **not present in this
  repository**; the WireGuard listener port; ARM support; the Practitioner
  council NamingSystem URLs).

## Terminology used throughout

| Term | Meaning in this system |
|---|---|
| **OpenHIM Core** | The interoperability-layer router. Authenticates clients, routes by channel, logs every transaction. |
| **Mediator** | A small Node service registered with OpenHIM that performs orchestration for one channel. There are five. |
| **HAPI FHIR** | The downstream clinical FHIR R4 server (Postgres-backed). System of record for clinical data. |
| **JeMPI** | External master patient index (Client Registry). Not in this repo's compose; runs on a separate VPS, reached over WireGuard or a public port. |
| **Golden record / golden UID** | JeMPI's cross-source identity for one person (a Dgraph hex id such as `0x51`). |
| **Nepal Health ID** | An 11-digit (10 random + 1 Damm check) opaque patient identifier minted by the write mediator. The human-facing "patient ID". |
| **NHFR code** | Nepal Health Facility Registry code. Identifies a facility; used as the OpenHIM client ID and Keycloak token `sub`. |
| **Channel** | An OpenHIM route rule (URL pattern → mediator, gated by a role). |
