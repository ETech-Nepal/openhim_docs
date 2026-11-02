# Setup on Linux (single host)

Runs the whole platform on one Linux host from the single-stack repository [openhim_single](https://github.com/ETech-Nepal/openhim_single). For a public deployment with a domain and HTTPS, follow [VPS-DEPLOYMENT.md](VPS-DEPLOYMENT.md) instead; the steps are the same plus DNS, firewall and Caddy.

## Prerequisites

### Host Requirements

**Host requirements**

| Item | Requirement | Source note |
| --- | --- | --- |
| Operating system | 64-bit Linux with Docker Engine and Docker Compose v2. Recommended: Ubuntu 22.04 LTS or Debian 12. | Automation assumes `apt` |
| Architecture | `x86_64` (`amd64`). `mongo:4.0` has no official `arm64` image. | ARM support to be confirmed |
| Minimum sizing (demonstration) | 2 vCPU, 4 GB RAM, 20 GB disk | Derived from the image set; no hard requirement is stated in the sources |
| Recommended sizing (VPS, low traffic) | 4 vCPU, 8 GB RAM, 40 GB SSD | Derived |
| Higher volume | 8 vCPU, 16 GB RAM, 100 GB SSD | Derived; HAPI connection pool is 10 |
| Network (domain mode) | Public IPv4 address; control of a DNS zone | None |
| Outbound | UDP to the JeMPI host's WireGuard port when JeMPI is on its own host (JeMPI API traffic runs inside the tunnel); TCP 443 to Let's Encrypt (domain mode) and to `tx.fhir.org` (transform mediator validator) | None |
| Co-located JeMPI (optional) | At least 4 GB RAM more for the JeMPI Swarm stack (Dgraph, Kafka, PostgreSQL, linker, API, web interface) in its low-resource configuration | About 1.7 GiB in use with a small synthetic data set on the verification host; grows with the number of golden records |

### Software Packages

```bash
sudo apt-get update
sudo apt-get install -y curl jq openssl
docker compose version
```

**Required tools**

| Tool | Used by |
| --- | --- |
| Docker Engine and Compose v2 | The whole stack |
| `curl` | Scripts, health checks |
| `jq` | Onboarding scripts |
| `openssl` | Key generation, client assertions, DPoP proofs |
| Git | Cloning the repository |

### External Dependencies

**External dependencies**

| Dependency | Required | Notes |
| --- | --- | --- |
| JeMPI | Yes | Master Patient Index, deployed as its own Docker Swarm stack. On its own host it is reached through a WireGuard tunnel ("Step 3a: Connect to JeMPI over WireGuard") and the JeMPI firewall accepts port 50000 only on the tunnel interface from the platform host. On the platform host it is reached through `host.docker.internal` ("Step 3b: Alternative, JeMPI on the Same Host"). The identity mediator needs `JEMPI_BASE_URL`; it is the only service that calls JeMPI. |
| DNS | Domain mode | Four A records pointing to the VPS ("Step 2: Create DNS Records (Domain Mode)") |
| Let's Encrypt | Domain mode | Certificates are obtained automatically by Caddy |

## Environment

### Services

**Compose services**

| Service | Image | Notes |
| --- | --- | --- |
| `openhim-core` | `ghcr.io/etech-nepal/openhim-core:master` | `NODE_ENV=production`; ports 127.0.0.1:8080 (API), 5000 (HTTPS transactions), 127.0.0.1:5001 (HTTP) |
| `openhim-console` | `ghcr.io/etech-nepal/openhim-console:master` | Port 127.0.0.1:9000 |
| `mongo-db` | `mongo:4.0` | No host port; volume `mongo-data` |
| `keycloak` | `quay.io/keycloak/keycloak:26.7.2` | Production mode, `start --import-realm`; PostgreSQL database `keycloak`; 127.0.0.1:8083 |
| `fhir` | `ghcr.io/etech-nepal/openhie-hapi:<OPENHIE_IMAGE_TAG>` | HAPI FHIR 8.12 (`hapiproject/hapi:v8.12.0-1`) with the access-rules module; distroless image without a container health check; port 127.0.0.1:8081; volumes for configuration, NP Core package and `hapi-lucene-data`; database password from `HAPI_DB_PASSWORD`; `NP_AUTH_ISSUER`, `NP_AUTH_JWKS_URI`, `NP_IDENTITY_CLIENT_ID` |
| `hapi-db` | `postgres:16-alpine` | No host port; volume `hapi-db-data`; databases `hapi`, `identity` and `keycloak`, each with its own role; roles created by `hapi-db/init/10-roles.sh` |
| `identity-mediator` | `ghcr.io/etech-nepal/openhie-identity-mediator:<OPENHIE_IMAGE_TAG>` | `env/identity-mediator.env`; mounts `jempi-config` read-only and its own client key `keys/identity-mediator.key.pem`; `host.docker.internal` mapped to the host gateway for a co-located JeMPI |
| `transform-mediator` | `ghcr.io/etech-nepal/fhir-transform-mediator:<OPENHIE_IMAGE_TAG>` | `env/transform-mediator.env`; mounts `mediator-config/transform` (apps, channels, mappings) and the NP Core package read-only |
| `caddy` | `caddy:2-alpine` | Profile `vps`; ports 80 and 443 |
| `caddy-ip` | `caddy:2-alpine` | Profile `vps-ip`; port 80 |

`OPENHIE_IMAGE_TAG` in `.env` is the commit SHA of the `openhie` repository release; the three platform images are published with that tag. The release verified on 2 November 2026 is `74c064e72afd15fbc62f834ca44a1669c47776d7`. The mediator images are built on `node:24.22.1-alpine`.

> Note: The single-stack Compose file also runs `patient-portal-mediator` (image `openhie-patient-portal-mediator`, port 4001, channel `NP Patient Portal`, `^/patient-portal/.*$`, GET only, role `patient-portal-clients`). It serves read-only, patient-scoped summaries to the patient portal BFF and reads HAPI with its own read-only client `patient-portal-mediator`, the only client HAPI allows to find a Patient by phone (`NP_PHONE_LOOKUP_CLIENT_IDS`). Onboard its clients with `onboard-client.sh patient-portal-mediator ...` and `onboard-client.sh patient-portal ...`, then start it with `docker compose up -d patient-portal-mediator`. See [16-api-reference.md](docs/16-api-reference.md#patient-portal-api).

### Service URLs

**Service URLs on a local or single host**

| Service | URL |
| --- | --- |
| OpenHIM Console | `http://localhost:9000` (host only) |
| OpenHIM Core API | `https://localhost:8080` (host only) |
| OpenHIM transactions | `https://localhost:5000` |
| HAPI FHIR | `http://localhost:8081/fhir` (host only; every request except `/metadata` needs a token) |
| Keycloak administration console | `http://localhost:8083` (host only; from a workstation, through an SSH tunnel: `ssh -L 8083:127.0.0.1:8083 <user>@<SERVER_IP>`) |

The host-only services are bound to the loopback interface and cannot be reached from the network. Operators reach them on the host or through an SSH tunnel.

### Deployment Modes

**Compose profiles**

| Mode | Command | Front door | Use |
| --- | --- | --- | --- |
| Local | `docker compose up -d` | Direct host ports | Development, verification |
| Domain and HTTPS | `docker compose --profile vps up -d` | Caddy on 443 for four subdomains | Real deployment |
| Raw-IP test | `docker compose --profile vps-ip up -d` | Caddy on port 80, Keycloak only | Short test on a trusted network or VPN |

> Warning: Run one Caddy profile at a time. Both Caddy services bind port 80.

## Step 3: Obtain and Configure the Stack

```bash
git clone https://github.com/ETech-Nepal/openhim_single.git openhie_stack
cd openhie_stack
cp .env.example .env
for file in env/*.env.example; do cp "$file" "${file%.example}"; done
```

Edit the files as follows:

1. `.env`: local defaults work on one machine. For a domain deployment set `DOMAIN`, set `KEYCLOAK_PUBLIC_URL` and `KEYCLOAK_ISSUER` to the public HTTPS URLs (`https://keycloak.<DOMAIN>` and `https://keycloak.<DOMAIN>/realms/openhie`), and set `PUBLIC_BASE_URL` to `https://openhim.<DOMAIN>`.
2. `.env`: set `HAPI_DB_PASSWORD`, `KEYCLOAK_DB_PASSWORD`, `KEYCLOAK_ADMIN_PASSWORD`, `IDENTITY_DB_PASSWORD` and `OPENHIM_SESSION_KEY` to strong, distinct values (`openssl rand -base64 32`), and `OPENHIE_IMAGE_TAG` to the release commit.
3. `env/identity-mediator.env`: set `JEMPI_BASE_URL` to JeMPI's tunnel address, or to `http://host.docker.internal:50000/JeMPI` for a co-located JeMPI. `OPENHIM_PASSWORD` is set in "Step 5: First OpenHIM Login and Mediator User".
4. Restrict the files: `chmod 600 .env env/*.env`.

On a fresh `hapi-db-data` volume, PostgreSQL runs `hapi-db/init/10-roles.sh` at first start. It creates the roles `keycloak` and `identity`, each owning its own database, and revokes `CONNECT` on database `hapi` from other roles. On an existing volume, run the same script once:

```bash
docker compose up -d hapi-db
docker compose exec -T hapi-db \
  sh /docker-entrypoint-initdb.d/10-roles.sh
```

## Step 3a: Connect to JeMPI over WireGuard

JeMPI's API has no authentication or TLS of its own, so it is reached only through an encrypted WireGuard tunnel between the platform host and the JeMPI host.

1. Install WireGuard on both hosts (`sudo apt-get install -y wireguard`) and generate a key pair on each (`wg genkey | tee private.key | wg pubkey > public.key`).
2. Configure `wg0` on each host with its own tunnel address (for example `10.60.0.1` on the platform host and `10.60.0.2` on the JeMPI host) and the other host as its only peer. Enable it with `sudo systemctl enable --now wg-quick@wg0`.
3. On the JeMPI host, accept TCP 50000 only on `wg0` from the platform host's tunnel address, and drop it on every other interface.
4. Set `JEMPI_BASE_URL=http://10.60.0.2:50000/JeMPI` in `env/identity-mediator.env`.

Verification: `curl http://10.60.0.2:50000/JeMPI/countRecords` returns JSON from the platform host, and the same request to the JeMPI host's public address fails.

## Step 3b: Alternative, JeMPI on the Same Host

For a demonstration or test host, JeMPI can run on the platform host as its own Docker Swarm stack. This is the layout of the verification run of 2 November 2026. JeMPI's own deployment scripts are in the JeMPI repository (`devops/linux/docker`); the platform's link configuration is `jempi-config/config-reference-link-dp.json` ("Applying configuration changes").

1. Initialise Docker Swarm on the host and deploy the JeMPI stack with its low-resource configuration (`conf-env-low-1-pc.template`), using the Nepal link configuration.
2. Move the Dgraph HTTP port from 8081 to another host port (the verification host used 6081), because HAPI holds 127.0.0.1:8081.
3. Set `JEMPI_BASE_URL=http://host.docker.internal:50000/JeMPI` in `env/identity-mediator.env`. The Compose file maps `host.docker.internal` to the host gateway for the identity mediator.
4. Do not publish JeMPI's ports 50000 (API), 3000 (web interface) and 5432 (PostgreSQL) beyond the host: block them in the `DOCKER-USER` chain, because Docker's published ports bypass `ufw`.

Verification: `docker compose exec identity-mediator wget -qO- http://host.docker.internal:50000/JeMPI/countRecords` returns `{"goldenRecords":N,"interactions":M}`, and `docker service ls` shows every `jempi_*` service at `1/1`.

> Warning: JeMPI's API has no authentication. A co-located JeMPI whose port 50000 is reachable from the network exposes every golden record.

## Step 4: Start the Platform Services

The order of steps 4 to 9 matters: the identity mediator needs its own Keycloak client key before it starts, and HAPI accepts no write without a token, so the operators' onboarding client exists before any facility is onboarded. The mediators are started last, in "Step 9: Start the Mediators".

```bash
docker compose pull
docker compose config --quiet
docker compose up -d hapi-db mongo-db keycloak openhim-core openhim-console fhir
docker compose --profile vps up -d caddy   # domain mode
docker compose ps
```

Expected result: the listed services are `Up`; `hapi-db`, `keycloak`, `openhim-core` and `openhim-console` report `healthy`. The `fhir` image is distroless and has no container health check; HAPI is ready when `/fhir/metadata` answers, about 30 to 60 seconds after start. In domain mode, `docker compose logs -f caddy` shows a certificate obtained for each subdomain.

Health checks:

```bash
curl -kfsS https://localhost:8080/heartbeat
curl -fsS http://localhost:8081/fhir/metadata
```

## Step 5: First OpenHIM Login and Mediator User

1. Open the OpenHIM Console (`http://<host>:9000`, or `https://console.<DOMAIN>`). If the browser refuses the Console's API calls, first open `https://<host>:8080/heartbeat` (or `https://api.<DOMAIN>/heartbeat`) and accept the certificate.
2. Sign in as `root@openhim.org` with the OpenHIM initial password documented in the single-stack README.
3. Change the root password in the Console. Change passwords there, not with a plain `PUT /users` API call: the mediators log in with OpenHIM's token scheme, and only the Console updates that password hash too. The root password is used only by operators and the onboarding scripts.
4. Create the role `mediator-registration` (mediator registration, heartbeats, creating and updating channels, nothing else): `./scripts/create-mediator-role.sh`.
5. In **Users**, create `mediators@openhim.local` with that role and a strong password.
6. Put that password in `OPENHIM_PASSWORD` in `env/identity-mediator.env` and `env/transform-mediator.env`. The templates already set `OPENHIM_USERNAME=mediators@openhim.local`.

![OpenHIM Console sign-in page](docs/screenshots/openhim-console-login.png)

*OpenHIM Console sign-in page*

## Step 7: Keycloak Realm and Client Administrator

Keycloak imports the `openhie` realm from `keycloak/realm-export.json` at first start and keeps it in its PostgreSQL database. OpenHIM and HAPI read signing keys from the realm JWKS endpoint; no key file is needed.

The Keycloak administration console is reachable only on the host (`http://localhost:8083`), or from a workstation through an SSH tunnel ("Service URLs on a local or single host").

Create the Keycloak client administrator `hie-client-admin` (role `realm-management/manage-clients`, not full realm administration), either with the script:

```bash
./scripts/create-realm-client-admin.sh
```

or manually:

1. In Keycloak, select realm **openhie**.
2. Go to **Users**, **Add user**. Create `hie-client-admin` and enable it.
3. Open **Credentials** and set a permanent password.
4. Open **Role mapping**, **Assign role**.
5. Choose **Filter by clients**, select **realm-management**, check **manage-clients** and assign it. Keep **create-client** if Keycloak also shows it.

The script prompts for both passwords and does not place them in shell history.

Then bring the realm to the configuration the platform expects:

```bash
./scripts/apply-realm-config.sh
```

It installs the client policy `dpop-for-all-clients` (executor `dpop-bind-enforcer`), which makes every client's tokens DPoP-bound; creates one client scope for each SMART v2 scope named in `keycloak/client-types.json`; and removes the demo client and user. It is idempotent. Run it after every upgrade, because `--import-realm` never changes a realm that already exists.

## Step 8: Platform Clients and HAPI Channels

Onboard the platform's own clients. Each run prompts for the `hie-client-admin` password and, where an OpenHIM client is created, the OpenHIM root password. Keys are stored in `keys/`.

```bash
./scripts/onboard-client.sh onboarding "Platform onboarding" onboarding
./scripts/onboard-client.sh identity-mediator "Identity mediator" identity-mediator
./scripts/onboard-client.sh admin-portal "Patient Admin Portal" admin-portal
```

**Platform clients**

| Client | Use |
| --- | --- |
| `onboarding` | Operators' client: writes Organizations and Practitioners to HAPI (`system/Organization.crus`, `system/Practitioner.crus`); no OpenHIM client |
| `identity-mediator` | The identity mediator's own client; the only client HAPI accepts Patient writes from; its key is mounted into the container |
| `admin-portal` | Administration portal BFF; OpenHIM role `np-admin-clients`. `onboard-client.sh` refuses this type for any other client ID unless `--allow-admin-role` is passed. |

"Keycloak realm openhie, client list after onboarding (verification run)" shows the realm's clients after onboarding, with two synthetic hospitals and one laboratory from the verification run.

![Keycloak realm openhie, client list after onboarding (verification run)](docs/screenshots/keycloak-clients.png)

*Keycloak realm openhie, client list after onboarding (verification run)*

Register the two OpenHIM channels that route FHIR reads and single-resource writes to HAPI (`openhim-config/hapi-channels.json`). HAPI has no mediator to register them. The script prompts for the OpenHIM root password and is idempotent; run it again after every change to that file.

```bash
./scripts/apply-hapi-channels.sh
```

## Step 9: Start the Mediators

```bash
docker compose up -d identity-mediator transform-mediator
```

Expected result: OpenHIM Console, Mediators shows `NP Identity Mediator` and the transform mediator registered with current heartbeats. See "OpenHIM Console, Mediators: both platform mediators registered with current heartbeats". An `Invalid env config` error with an empty `OPENHIM_PASSWORD` means an environment file still has no password. Then check that the NP Core IG is loaded (it loads in the background after the first start; allow a few minutes):

```bash
TOKEN="$(./scripts/get-hospital-token.sh onboarding)"
curl -s -H "Authorization: DPoP $TOKEN" \
  'http://localhost:8081/fhir/ValueSet/$expand?url=http://fhir.digitalhealth.gov.np/core/ValueSet/nepal-province-vs' | jq .expansion.total   # 7
```

![OpenHIM Console, Mediators: both platform mediators registered with current heartbeats](docs/screenshots/openhim-console-mediators.png)

*OpenHIM Console, Mediators: both platform mediators registered with current heartbeats*

## Step 11: Onboard Hospitals and Laboratories

Each facility needs three matching records: a HAPI Organization whose NHFR identifier is the facility's NHFR code; a Keycloak `private_key_jwt` client with that code as client ID, DPoP-bound tokens, a mapper that sets the token `sub` to the code, and the SMART scopes of its type; and an OpenHIM client with the same code and role `hospital` or `laboratory`.

```bash
./scripts/onboard-facility.sh <NHFR_CODE> "<Facility name>" hospital
./scripts/onboard-facility.sh <NHFR_CODE> "<Laboratory name>" laboratory
```

The script writes the Organization with the onboarding client's token, then runs `onboard-client.sh`. It prompts for the `hie-client-admin` password and the OpenHIM root password, and stores the private key in `keys/`. Running it again for an existing facility updates its scopes and role; when no local private key exists, the key already registered in Keycloak is kept.

> Important: Transfer each facility's private key to it through a secure channel, then delete the local copy.

The client types and their scopes are in `keycloak/client-types.json`. To change what a type may do, edit that file, run `apply-realm-config.sh`, and run `onboard-client.sh` again for each client of that type.

The manual procedure is reproduced in "Appendix A. Manual Facility Onboarding".

![Keycloak client of a hospital: Signed JWT (RS256) client authentication](docs/screenshots/keycloak-hospital-client-credentials.png)

*Keycloak client of a hospital: Signed JWT (RS256) client authentication*

## Verification

### CDRS Smoke Test

Finish facility onboarding first. `get-hospital-token.sh` signs the client assertion with the hospital's private key and sends a DPoP proof, so Keycloak binds the token to that key. Every OpenHIM call then needs a fresh proof from `dpop-proof.sh`.

```bash
TOKEN="$(./scripts/get-hospital-token.sh <NHFR_CODE>)"
URL=https://localhost:5000/transform/cdrs

curl -k -sS -X POST "$URL" \
  -H "Authorization: DPoP $TOKEN" \
  -H "DPoP: $(./scripts/dpop-proof.sh keys/<NHFR_CODE>.key.pem POST "$URL" "$TOKEN")" \
  -H 'Content-Type: application/json' \
  -d '[{
    "hospital_patient_number":"2405078",
    "encounter_number":"SMOKE-1",
    "first_name":"DEMO",
    "last_name":"SYNPATIENT",
    "sex":"Female",
    "dob":"1990-01-15",
    "phone_number":"9841000001",
    "department_type":"C",
    "department_id":"22",
    "department_name":"Family Medicine",
    "visit_date_ad_time":"2026-07-28 00:02:00.000"
  }]'
```

Expected result: HTTP 200 with `correlationId` and one result; the result's `response` is a transaction-response Bundle containing the Patient (with `nepal-health-id` and `jempi-golden-uid` identifiers) and the Encounter. Send the same `encounter_number` again and confirm the Encounter entry returns `200 OK`, not a new `201 Created`. In the OpenHIM Console, Transactions, the request shows the `FHIR Middleware: cdrs-v1` channel with the identity and HAPI orchestrations. In domain mode, call `https://openhim.<DOMAIN>/transform/cdrs` without `-k`.

![OpenHIM Console trace of a CDRS request: validation, identity and dispatch orchestrations (verification run)](docs/screenshots/openhim-console-tx-cdrs.png)

*OpenHIM Console trace of a CDRS request: validation, identity and dispatch orchestrations (verification run)*

### Acceptance Checklist

**Post-deployment acceptance checklist**

| Check | Command or location | Pass condition |
| --- | --- | --- |
| Containers up | `docker compose ps` | All `Up`; `hapi-db`, `keycloak`, `openhim-core`, `openhim-console` healthy (`fhir` has no health check) |
| OpenHIM heartbeat | `curl -kfsS https://localhost:8080/heartbeat` | JSON body |
| HAPI metadata | `curl -fsS http://localhost:8081/fhir/metadata` | CapabilityStatement |
| HAPI refuses requests without a token | `curl -s -o /dev/null -w '%{http_code}' http://localhost:8081/fhir/Patient/x` | `401` |
| NP Core loaded | ValueSet expansion command in "Step 4: Start the Platform Services" | `7` |
| Identity database | `docker exec hapi-db psql -U <DB_USER> -d identity -c '\dt'` | Lists `health_ids` and `review_tasks` |
| Realm issuer | `curl -fsS http://localhost:8083/realms/openhie/.well-known/openid-configuration \| jq .issuer` | Equals `KEYCLOAK_ISSUER` |
| JWKS reachable from OpenHIM | `docker compose exec openhim-core wget -qO- $KEYCLOAK_ISSUER/protocol/openid-connect/certs` | Returns keys |
| Mediators registered | OpenHIM Console, Mediators | Registered, heartbeats current |
| Channels present | OpenHIM Console, Channels | Six channels in "Expected channels" |
| JeMPI reachable | `docker compose exec identity-mediator wget -qO- <JEMPI_BASE_URL>/countRecords` | `{"goldenRecords":N,"interactions":M}` |
| CDRS | Smoke test above | `200`; repeat returns `200 OK` entries |
| Firewall (domain mode) | `sudo ufw status`; from off-box `nc -vz <SERVER_IP>` on 5000, 8080, 8081, 9000 | Only 22, 80, 443 open; all four refused |
| Keycloak administration console not published | From off-box `curl -s -o /dev/null -w '%{http_code}' https://keycloak.<DOMAIN>/admin/` | `404` |
| DPoP enforced for every client | Token request for any client without a DPoP proof | `400` `DPoP proof is missing` |
| JeMPI only through the tunnel, or only on the host when co-located | `curl <JEMPI_BASE_URL>/countRecords`; the same on the JeMPI public address (or, co-located, from off-box on port 50000) | Tunnel or host returns JSON; the public address fails |
| Reboot persistence | `sudo reboot`, then `docker compose ps` | All `Up` |
