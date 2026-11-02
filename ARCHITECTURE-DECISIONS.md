# Architecture Decisions

Principal design decisions of the platform after the restructure of October 2026, with their rationale and the main risk each one carries.

## Architectural Decisions

"Architectural decisions" records the principal decisions and their main risks, as documented in `ARCHITECTURE-DECISIONS.md` and confirmed against the verified deployment.

**Architectural decisions**

| Decision | Rationale | Main risk to manage |
| --- | --- | --- |
| OpenHIM as the interoperability layer | OpenHIM is the OpenHIE interoperability layer component. It provides an audit-grade transaction log, role-scoped channels and mediator self-registration. | Log growth; the `master` image tag is not pinned |
| External JeMPI as the MPI | Cross-source identity with a tunable probabilistic engine, kept separate from the clinical store so identity logic and storage evolve independently | Dgraph schema regeneration; JeMPI has no API authentication of its own, so the WireGuard tunnel and the JeMPI firewall are the controls; not FHIR-native |
| Damm-checked random Health ID issued by the identity mediator from its own register | Encodes no personal data; the check digit catches typing errors without a database call; generated with `crypto.randomInt`; uniqueness is a database constraint and allocation fails closed | Capacity of 676 million IDs; collisions rise with population and are absorbed by regeneration; existing IDs must be loaded into the register before go-live |
| Synchronous deterministic registration (`crRegister`) | The golden UID is known within the same request, so the Health ID and HAPI write complete in one round trip | No synchronous probabilistic linking; records without date of birth or ID may create separate golden records |
| Duplicate review in the identity mediator | JeMPI's native review queue is empty in this configuration; scoring uses the deployed JeMPI weights; tasks are locked while resolved | Depends on JeMPI internals; merge without split |
| HAPI FHIR as the clinical store, with access rules in a Java interceptor module | Standard FHIR R4 server with profile validation; one enforcement point for every route, so a client's rights do not depend on the path its request takes | The module is tied to the HAPI version (pinned to 8.12); rerun its integration tests before upgrading HAPI |
| Keycloak with `private_key_jwt` and DPoP | No shared secrets; tokens bound to the client's key; DPoP enforced for every client by realm policy; production mode on PostgreSQL | Manual key distribution |
| Caddy for TLS (VPS only) | Automatic certificates with minimal configuration; the Keycloak administration console is not proxied | The host firewall keeps port 5000 closed in domain mode |
| Two mediators: identity and transform | Patient identity has one owner; every non-FHIR source is a configuration-driven app on one mediator; less repeated mapping and identity code | A new source needs a new app configuration and mapping |
| Health ID as the Patient key, with version-checked updates | Idempotent; concurrent writes are detected by `If-Match`; `Patient.id` stays an opaque UUID | Requires fresh (uncached) HAPI searches; a concurrent update is answered `409` and must be resent |
| Client token forwarded on every hop; facility and permissions taken from it | Cannot be forged by the payload or by choosing another route | Requires the `sub` mapper and the type's scopes for each client; the audit does not record a mediator acting for a client (token exchange is future work) |
| Docker Compose on a single host | Fastest to stand up and operate | No high availability; each database is a single point of failure |

## Terms of Reference and As-Built Comparison

**ToR components compared with the as-built platform**

| ToR component or milestone | As-built component | Status and remarks |
| --- | --- | --- |
| Interoperability layer using OpenHIM, all channels | OpenHIM Core with six channels ("Expected channels") | Implemented and verified |
| Health ID system on a client registry (ToR names OpenCR/OpenEMPI) | JeMPI as MPI; Health ID issued by the identity mediator | Implemented with JeMPI instead of OpenCR/OpenEMPI; verified. Design choice recorded in `ARCHITECTURE-DECISIONS.md`. |
| Health ID algorithm and matching rules | Damm-checked Health ID; JeMPI deterministic and probabilistic rules; scored duplicate review | Implemented and verified |
| Integration with HL7 FHIR-based services | FHIR R4 API through OpenHIM; NP Core 1.0.0 validation | Implemented and verified |
| Terminology service (HAPI FHIR integrated with Open Concept Lab) | HAPI stores and expands the NP Core IG CodeSystems and ValueSets | Open Concept Lab integration is not present in the supplied sources. To be confirmed by the project owner. |
| EMR mediators for 3 to 4 pilot EMRs | Hospital-side adapter (`FHIR_mediator`) for the CDRS export; transform mediator | One adapter verified with synthetic data. Pilot EMR coverage is to be confirmed. |
| Documentation, training and handover | This documentation suite | Training materials are not included in the supplied sources |
