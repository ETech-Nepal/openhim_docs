# 03 — System Requirements

## 1. Operating system

**Current implementation.** The stack is pure Docker Compose, so any 64-bit host
with Docker Engine + Compose v2 runs it. The documented / tested hosts are:

| Host type | Evidence | Notes |
|---|---|---|
| Debian/Ubuntu Linux | `keycloak/SETUP.md` §0 (`apt-get install`), `keycloak/deploy-vps.sh` (`apt-get`, `systemctl enable docker`) | The automation assumes `apt`. |
| Windows 10/11 + Docker Desktop (WSL2) | `SETUP-WINDOWS.md` | `.ps1` script twins; needs PowerShell 7.1+. |
| macOS | `README.md` mentions "bash/powershell" | Not explicitly scripted; Docker Desktop expected. **Requires confirmation** for `.sh` scripts (needs `jq`, `openssl`, `python3`, `fold`, `base64`, `wg`). |

**Recommended production:** a stable Ubuntu LTS or Debian stable VPS.
`SETUP-WINDOWS.md` §10j explicitly recommends the stack "normally runs on a Linux
VPS".

## 2. Architecture

`x86_64` / `amd64`. All images are multi-arch-common except: `mongo:4.0` has
**no official `arm64` build**, so Apple Silicon / ARM hosts must run it under
emulation (`platform: linux/amd64`) or substitute a compatible image.
**Requires confirmation** whether ARM is a supported target.

## 3. CPU / RAM / storage

**No hard requirements are stated in the repo.** The following are derived from
the image set (OpenHIM Core + Mongo + HAPI + Postgres + Keycloak + 5 Node
services + optionally Caddy).

| Profile | vCPU | RAM | Disk | Rationale |
|---|---|---|---|---|
| Minimum (demo / single operator) | 2 | 4 GB | 20 GB | HAPI + Keycloak (JVM) dominate; first image pull is "several GB" (`SETUP-WINDOWS.md` §2). |
| Recommended (VPS, low traffic) | 4 | 8 GB | 40 GB SSD | Headroom for HAPI JPA + Mongo + Postgres growth + Caddy + logs. |
| Higher volume | 8 | 16 GB | 100 GB SSD | HAPI Hikari pool is `maximum-pool-size: 10` (`hapi-config/application.yaml`); scale Postgres/HAPI first. |

JeMPI is **not** hosted here; its VPS sizing is out of scope for this repo.

## 4. Ports

### Local / single-host (no Caddy profile)

| Port | Bind | Service | Purpose |
|---|---|---|---|
| 9000 | all | openhim-console | Admin UI |
| 8080 | all | openhim-core | Core API (Console + mediators) — self-signed HTTPS |
| 5000 | all | openhim-core | Secure transaction port (HTTPS, self-signed) |
| 5001 | 127.0.0.1 | openhim-core | Non-secure transaction port (HTTP) |
| 8081 | 127.0.0.1 | fhir (HAPI) | FHIR base + Tester UI (`/fhir`) |
| 8083 | 127.0.0.1 | keycloak | Realm + admin console |

`hapi-db` (5432), `mongo-db` (27017) and every mediator port are **not**
published. Source: `docker-compose.yml`.

### VPS with `vps` profile (Caddy)

| Port | Access | Purpose |
|---|---|---|
| 22 | admin IP / VPN only | SSH |
| 80 | public | ACME HTTP-01 + redirect |
| 443 | public | Caddy → keycloak / openhim / api / console subdomains |

Everything else must be closed at the host firewall — Compose still publishes
`5000/8080/9000` on all interfaces and Caddy does not remove them
(`SETUP-WINDOWS.md` §10g).

### VPS with `vps-ip` profile (raw-IP test, HTTP only)

| Port | Access | Purpose |
|---|---|---|
| 22 | admin only | SSH |
| 80 | WireGuard / trusted test clients | Keycloak via `caddy-ip` |
| 5000 | approved test client IPs | OpenHIM transaction (self-signed) |
| 8080, 9000 | admin network only | OpenHIM API / Console |
| `<wg-port>`/udp | WireGuard peers | tunnel |

Source: `keycloak/SETUP.md` §9, `keycloak/deploy-vps.sh`.

### Outbound

- Mediator → JeMPI: TCP `50000` to `10.8.0.1` (WireGuard) or `202.51.71.81`
  (public).
- Caddy → Let's Encrypt: TCP `443` outbound for ACME.
- WireGuard: UDP to the JeMPI VPS's listener port (**Requires confirmation** —
  value not in repo).

## 5. Runtimes / packages

| Requirement | Where used | Version evidence |
|---|---|---|
| Docker Engine | everything | `docker compose version` check in `keycloak/SETUP.md` §0, `deploy-vps.sh` |
| Docker Compose v2 | everything | `README.md` §0: "Docker Compose v2+" |
| Node.js | inside mediator containers | `node:20-alpine` in each Dockerfile |
| `jq` | `keycloak/*.sh`, `extract-realm-pubkey.sh` | `keycloak/SETUP.md` §0 |
| `curl` | scripts, healthchecks | §0 |
| `openssl` | `create-jwt-client.sh`, `get-jwt-client-token.sh` | §0 |
| `python3` | `onboard-hospital.sh` (JWT `sub` reader), CDRS dump script | §0 |
| `fold`, `base64` | `extract-realm-pubkey.sh`, `create-jwt-client.sh` | coreutils (present on Linux) |
| `wg` / `wg-quick` | WireGuard tunnel to JeMPI | `keycloak/SETUP.md` §0, §3 Option B |
| PowerShell 7.1+ (`pwsh`) | Windows `.ps1` twins | `SETUP-WINDOWS.md` §0 |
| Git | clone the repo | §0 |

## 6. Database engines (provisioned by compose)

| Engine | Version | Consumer |
|---|---|---|
| PostgreSQL | `16-alpine` | HAPI FHIR (`hapi` db) + admin-mediator (`admin_review` db) |
| MongoDB | `4.0` | OpenHIM Core |
| Dgraph + Postgres + Kafka | JeMPI's own stack (external) | JeMPI — **not** in this repo |
| Keycloak store | H2 (embedded, `start-dev`) | Keycloak realm — **fragile**, see §19/§23 |
