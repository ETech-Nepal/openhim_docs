# 19. Security

![Trust boundaries](diagrams/trust-boundaries.png)

## Security Architecture

### Security Controls in Place

**Implemented security controls**

| Area | Control |
| --- | --- |
| Client authentication | Keycloak `private_key_jwt`; RS256 access tokens verified by OpenHIM against the realm JWKS (fetched live and cached; refetched on an unknown `kid`) |
| Sender constraint | DPoP (RFC 9449) proof on every request: a realm client policy (`dpop-bind-enforcer`, all clients) binds every token to a key; single-use `jti`; `htu` bound to `PUBLIC_BASE_URL` |
| Authorization | SMART v2 scopes in the token ("Client types and SMART v2 scopes"), checked by HAPI for every request and every Bundle entry and by the identity mediator for Patient writes; OpenHIM channel roles `hospital`, `laboratory`, `np-admin-clients` select the route |
| Facility identity | Taken from the verified token's client (the NHFR code), never from a header or the payload; enforced on every write (Encounter namespace, `serviceProvider`, MRN system, `source-facility` tag and ownership); facilities cannot write Organizations or Practitioners |
| Network isolation | HAPI refuses requests without a valid token; databases and mediators publish no host port; Keycloak, HAPI, the OpenHIM API, OpenHIM port 5001 and the Console bind to loopback; the Keycloak administration console is not published by Caddy; JeMPI is reached only through a WireGuard tunnel |
| Transport | Caddy terminates Let's Encrypt TLS on port 443 in domain mode; OpenHIM ports 5000 and 8080 use self-signed certificates |
| Input validation | Strict CDRS row validation in the transform mediator; NP Core profile validation in HAPI; DocumentReference content-type allow list; conditional references must match exactly one Patient and may not use the shared MRN system |
| Data access | Searches must name one patient or one directory entry; chained searches, wildcard includes and pages above 100 are refused |
| Audit | Every routed request and orchestration is recorded in the OpenHIM transaction log; merges and dismissals require `X-Admin-User`, set by the portal BFF from the verified session, and `np-admin-clients` is granted only to the portal client |
| Secrets | Database and Keycloak administrator passwords are required values in `.env`, with no defaults; each database owner has its own role; mediators log in to OpenHIM with a dedicated non-root user; `.env`, `env/*.env` and `keys/` are ignored by Git |

### Trust Boundaries

Requests cross four boundaries: the public edge (Caddy and host firewall), the authentication boundary (OpenHIM Core), the internal Docker network (mediators, HAPI, databases), and the external JeMPI host. No internal hop is trusted because of where it comes from: the mediators and HAPI verify the client's token themselves. DPoP is checked once, at OpenHIM; inside the network the token signature, issuer and expiry are checked. HAPI is also bound to loopback. JeMPI is reached through a WireGuard tunnel; the JeMPI firewall accepts port 50000 only on the tunnel interface from the platform host, so the MPI traffic is encrypted and not reachable from any other network.

### Operational Security Constraints

- **OpenHIM passwords.** The mediators log in as the dedicated user `mediators@openhim.local`, whose role allows only mediator registration, heartbeats and channel updates. The root password is used only by operators and the onboarding script. OpenHIM keeps separate password records for API login and for the token login the mediators use; change a password in the Console, which updates both.
- **Key rotation.** OpenHIM caches the realm JWKS and refetches it on an unknown `kid`, so a Keycloak key rotation needs no restart.
- **Replay cache.** The DPoP `jti` cache is in-process. Run one OpenHIM Core instance, or move the cache to a shared store before scaling out.

## Facility Enforcement

The caller's facility is the verified token's client, which is the facility's NHFR code. Values in the payload or in headers never override it. "Facility rules enforced on every write" lists the rules, enforced by HAPI FHIR for every resource and every Bundle entry, and by the identity mediator for Patients.

**Facility rules enforced on every write**

| Element | Rule |
| --- | --- |
| Encounter identifier | An identifier under `http://nhfr.digitalhealth.gov.np/<NHFR>` must name the caller's own NHFR code; any other code is refused with `403` (`evidence/40`) |
| `Encounter.serviceProvider` | Set to the caller's Organization on create |
| `Patient.managingOrganization` | Set to the first registering facility; later registrations from other facilities do not change it |
| Hospital MRN | Stored under the caller's facility-scoped system `http://mohp.gov.np/fhir/NamingSystem/hospital-mrn/<NHFR>` with type `v2-0203#MR`; an MRN sent with the bare system `…/hospital-mrn` is scoped to the caller; another facility's MRN system is refused with `403` (`evidence/37`) |
| `meta.tag` `source-facility` | Set to the caller on create and never changed |
| Update | Only the facility in the stored resource's `source-facility` tag may update it; otherwise `403` (`evidence/39`) |
| Patient | Written only by the identity mediator; a Patient write reaching HAPI from any other client is refused with `403`. Other facilities' MRNs are kept, never removed. |
| Organization, Practitioner | Not writable by facilities (no scope); written by the operators' onboarding client |

The caller's Organization is the single HAPI Organization with identifier `http://nhfr.digitalhealth.gov.np|<NHFR>`. If none or more than one exists, the write is refused with `422`.
