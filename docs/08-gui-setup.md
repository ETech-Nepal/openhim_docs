# 08. GUI Guide

The platform has four web interfaces. All screenshots were captured on 2 November 2026
from the verification deployment and show synthetic data only (family names starting
with `SYN`).

| Interface | Local address | Domain mode | Used for |
| --- | --- | --- | --- |
| OpenHIM Console | `http://localhost:9000` (loopback) | `https://console.<DOMAIN>` | Mediators, channels, clients, transaction log |
| Keycloak administration console | `http://localhost:8083` (loopback) | Not published; SSH tunnel to 8083 | Realm `openhie`, clients, keys, scopes |
| JeMPI web interface | `http://<jempi-host>:3000` | Not published | Golden records, interactions, linking statistics |
| Administration portal | `http://localhost:8091` (BFF on 4200) | Behind a TLS proxy | Duplicate review: scan, merge, dismiss |

From a workstation, reach the loopback-only interfaces through an SSH tunnel, for example
`ssh -L 9000:127.0.0.1:9000 -L 8080:127.0.0.1:8080 -L 8083:127.0.0.1:8083 <user>@<host>`.

## OpenHIM Console

### Sign in

Open the Console. If it reports that it cannot reach the server, open
`https://localhost:8080/heartbeat` (domain mode: `https://api.<DOMAIN>/heartbeat`) in the
same browser, accept the self-signed certificate, and return. Sign in as
`root@openhim.org`; on a new deployment the initial password is `openhim-password`, and
it must be changed at once in the Console (**Profile**). Change passwords only in the
Console: OpenHIM keeps a second password hash for its token login that only the Console
updates.

![OpenHIM Console sign-in](screenshots/openhim-console-login.png)

The **Dashboard** charts render empty in the delivered Console build; use the
**Transaction log** instead.

### Mediators

**Mediators** lists every registered mediator with its last heartbeat. Both platform
mediators (`urn:mediator:np-identity`, `urn:mediator:fhir-transform`) must show a heartbeat
from the last minute; the optional patient portal mediator appears when it runs.

![Mediators](screenshots/openhim-console-mediators.png)

### Channels

**Channels** shows the seven channels (six platform channels and the optional
`NP Patient Portal`). The mediators create theirs at start-up; `NP FHIR read` and
`NP FHIR write` come from `apply-hapi-channels.sh`.

![Channels](screenshots/openhim-console-channels.png)

### Clients and roles

**Clients** shows the role matrix (which role may use which channel) and the clients.
Hospitals and laboratories appear with their NHFR code as Client ID and role `hospital` or
`laboratory`; the administration portal with `np-admin-clients`. Never give a client a
password: clients authenticate with DPoP-bound Keycloak tokens. Create clients with the
onboarding scripts ([06](06-automated-setup.md)).

![Clients and roles](screenshots/openhim-console-clients.png)

### Transaction log and traces

**Transaction log** lists every request with its channel, client and status. Open a row
to see the request, the response and the **Orchestrations**: every downstream call the
request caused.

![Transaction log](screenshots/openhim-console-transactions.png)

A new patient's registration (`NP Patient Identity`): JeMPI register, JeMPI candidates,
HAPI read by Health ID, HAPI create. A known patient ends with HAPI update instead.

![Trace of a new patient registration](screenshots/openhim-console-tx-patient-new.png)

A CDRS request (`FHIR Middleware: cdrs-v1`): request validation, identity, dispatch.

![Trace of a CDRS request](screenshots/openhim-console-tx-cdrs.png)

When OpenHIM refuses a request for authentication or role reasons, the client receives
`401` with an empty body; the reason is in `docker compose logs openhim-core`.

## Keycloak administration console

Sign in to the `master` realm as `admin` with `KEYCLOAK_ADMIN_PASSWORD`, then switch to
realm **openhie**. Routine client work is done by `hie-client-admin`
(`realm-management/manage-clients`) or by the scripts.

**Clients** lists the facility clients (NHFR codes) and the platform clients.

![Keycloak clients](screenshots/keycloak-clients.png)

A facility client authenticates with **Signed JWT** (RS256): its public key is imported
under **Keys** (**Use JWKS URL** off), and **Advanced** has DPoP-bound access tokens on.

![Client credentials: Signed JWT](screenshots/keycloak-hospital-client-credentials.png)

![Client keys: imported public key](screenshots/keycloak-hospital-client-keys.png)

**Realm settings → Keys** shows the realm's RS256 signing key. OpenHIM and HAPI read it
from the JWKS endpoint, so a key rotation needs no file copy or restart.

![Realm keys](screenshots/keycloak-realm-keys.png)

## JeMPI web interface

The JeMPI interface (port 3000, single sign-on off in the verification build) shows
the record counts and linking statistics, lets an operator browse interactions and open
a golden record. Use it to inspect identity, not to merge: merges go through the
administration portal so that JeMPI and HAPI stay in step.

![JeMPI dashboard](screenshots/jempi-dashboard.png)

![JeMPI browse](screenshots/jempi-browse.png)

![JeMPI golden record](screenshots/jempi-golden-record.png)

## Administration portal

The portal's BFF signs in to Keycloak as `admin-portal` and calls `/admin` through OpenHIM
with DPoP proofs; every merge is therefore in the OpenHIM transaction log. Sign-in is a
single development credential pair (`ADMIN_USERNAME`, `ADMIN_PASSWORD` in
`admin_portal/backend/.env`) until Keycloak users replace it.

![Administrator sign-in](screenshots/admin-portal-signin.png)

**Scan for duplicates** queues candidate pairs. Each row shows the score and band
(`likely` from 75%, `possible` from 65%), both names, the date of birth, the Health IDs
and the fields that differ.

![Review queue](screenshots/admin-portal-queue.png)

Opening a pair shows both records side by side (Health ID, golden UID, facilities, MRNs,
number of clinical records) and the field-by-field evidence with each field's weight.
The side with more clinical history is preselected as the survivor.

![Pair detail](screenshots/admin-portal-pair-detail.png)

**Merge — same person** asks for confirmation naming the Health ID that is retired and
the one that survives. A merge cannot be undone. **Not the same person** dismisses the
pair for good.

![Merge confirmation](screenshots/admin-portal-merge-confirm.png)

![Merged pairs](screenshots/admin-portal-merged.png)

> Known issue: in the pair view the evidence table can list the two records in the
> opposite order to the cards above it (record A in the table is the right-hand card).
> Read the values, not the column position.
