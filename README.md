# OpenHIE Nepal Health Interoperability Platform: Documentation

An OpenHIE-style health information exchange for hospital and laboratory systems and
CDRS intake, using FHIR R4 and the NP Core 1.0.0 implementation guide. This repository
holds the operator and architecture documentation. It describes release `74c064e`
(2 November 2026), verified end to end against a real JeMPI (57 of 57 checks, see
[docs/tor/07-test-report.md](docs/tor/07-test-report.md)).

OpenHIM authenticates every request (a DPoP-bound Keycloak token) and routes it. FHIR
clients use the standard `/fhir` base: Patient writes go to the identity mediator,
Bundles and CDRS rows to the transform mediator, everything else straight to HAPI FHIR.
HAPI enforces the access rules itself, so a client's rights are the same whichever
route its request takes.

![Component architecture](docs/diagrams/components.png)

## Components

| Component | Does |
| --- | --- |
| OpenHIM Core and Console | Authentication (token and DPoP proof), channel routing, transaction log |
| Keycloak | Clients, SMART v2 scopes per client type, DPoP-bound tokens; data in PostgreSQL |
| HAPI FHIR with the access-rules plugin | Clinical store; validates against NP Core 1.0.0; verifies the token on every request, checks scopes, stamps and checks the owning facility, limits searches to one patient, accepts Patient writes only from the identity mediator |
| Identity mediator | Every Patient write: JeMPI match, Health ID issuing (the only issuer), HAPI Patient upsert. Duplicate review and merge for the administration portal |
| Transform mediator | CDRS rows (`/transform/cdrs`) and FHIR Bundles (`/fhir`): validation and mapping; Patients to the identity mediator, the rest to HAPI with the client's token |
| Patient portal mediator (optional) | Read-only, patient-scoped summaries for the patient portal |
| JeMPI | Master patient index (golden records), deployed as its own Docker Swarm stack |

## Repositories

| Repository | Contents |
| --- | --- |
| [openhim](https://github.com/ETech-Nepal/openhim) | Mediator source code, HAPI access-rules plugin, Keycloak client types, JeMPI link configuration, CI that publishes the images |
| [openhim_single](https://github.com/ETech-Nepal/openhim_single) | Single-stack deployment: Docker Compose, environment templates, onboarding scripts |
| [openhim-script](https://github.com/ETech-Nepal/openhim-script) | Hospital-side adapter (`FHIR_mediator`) |
| openhim_docs (this repository) | Documentation |

## Start

Deploy from [openhim_single](https://github.com/ETech-Nepal/openhim_single). Follow
[SETUP-LINUX.md](SETUP-LINUX.md) for one host, [SETUP-WINDOWS.md](SETUP-WINDOWS.md) for
a Windows workstation (WSL 2), or [VPS-DEPLOYMENT.md](VPS-DEPLOYMENT.md) for a public
deployment with a domain and HTTPS.

## Documentation

Start with the [documentation index](docs/00-documentation-index.md).

| Need | Document |
| --- | --- |
| Install and configure the stack | [Linux setup](SETUP-LINUX.md) · [Windows setup](SETUP-WINDOWS.md) |
| Deploy to a VPS | [VPS deployment](VPS-DEPLOYMENT.md) |
| Understand components and data flows | [Architecture and data flows](ARCHITECTURE-AND-DFD.md) |
| Understand design choices | [Architecture decisions](ARCHITECTURE-DECISIONS.md) |
| Use the web interfaces | [GUI guide](docs/08-gui-setup.md) |
| Review API endpoints and payloads | [API reference](docs/16-api-reference.md) |
| Understand Nepal Health IDs | [Health ID](HID-GENERATION-FLOW.md) |
| Check a deployment | [Verification checklist](docs/25-verification-checklist.md) |

The formal PRS handover suite (Word and PDF) is built separately from the same verified
facts; it leaves out the patient portal, which is outside the PRS contract.

## Service documentation

- [Identity mediator](https://github.com/ETech-Nepal/openhim/blob/main/services/identity-mediator/README.md)
- [Transform mediator](https://github.com/ETech-Nepal/openhim/blob/main/services/fhir-transform-mediator/README.md)
- [HAPI access-rules plugin](https://github.com/ETech-Nepal/openhim/blob/main/hapi-interceptors/README.md)
- [Keycloak client types](https://github.com/ETech-Nepal/openhim/blob/main/keycloak/README.md)
- [JeMPI configuration](https://github.com/ETech-Nepal/openhim/blob/main/jempi-config/README.md)

## Security note

Every secret (`.env`, `env/*.env`, `keys/`) stays out of Git. The databases, mediators,
HAPI, Keycloak, the OpenHIM API and the Console bind to loopback or the Docker network
only. JeMPI has no authentication of its own: reach it only through a WireGuard tunnel,
or on the host when co-located. See [docs/19-security.md](docs/19-security.md).
