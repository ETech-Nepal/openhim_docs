# 03. System Requirements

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

> Note: The single-stack Compose file also runs `patient-portal-mediator` (image `openhie-patient-portal-mediator`, port 4001, channel `NP Patient Portal`, `^/patient-portal/.*$`, GET only, role `patient-portal-clients`). It serves read-only, patient-scoped summaries to the patient portal BFF and reads HAPI with its own read-only client `patient-portal-mediator`, the only client HAPI allows to find a Patient by phone (`NP_PHONE_LOOKUP_CLIENT_IDS`). Onboard its clients with `onboard-client.sh patient-portal-mediator ...` and `onboard-client.sh patient-portal ...`, then start it with `docker compose up -d patient-portal-mediator`. See [16-api-reference.md](16-api-reference.md#patient-portal-api).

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
