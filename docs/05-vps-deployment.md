# 05 — VPS Deployment Runbook

End to end: a fresh VPS with only an OS installed → a running, HTTPS-fronted
OpenHIE stack with at least one onboarded hospital and a verified Patient write.

This runbook is the Linux equivalent of `SETUP-WINDOWS.md` and expands
`keycloak/SETUP.md`. Where a step is scripted, the script is named; the manual
equivalent is in [07 — Manual setup](07-manual-setup.md).

Two deployment modes:

| Mode | Compose profile | Front door | Use |
|---|---|---|---|
| **Domain + HTTPS** | `vps` (`caddy`) | `:443` on 4 subdomains of `$DOMAIN` | real deployment |
| **Raw-IP test** | `vps-ip` (`caddy-ip`) | `:80` HTTP, Keycloak only | short test on a trusted network / VPN |
| local dev | none | direct host ports | not a VPS |

Run **one** profile at a time — both Caddy services bind port 80.

---

## 1. Provision the VPS

- Ubuntu 22.04 LTS or Debian 12, `amd64`, ≥ 4 vCPU / 8 GB RAM / 40 GB SSD
  (doc 03 §3).
- A public IPv4 address.
- (Domain mode) DNS control for a zone you own.

## 2. First SSH access & non-root user

From your workstation:

```bash
ssh root@<vps-ip>
```

On the VPS, create an admin user (skip if the provider already made one):

```bash
adduser deploy
usermod -aG sudo deploy
rsync --archive --chown=deploy:deploy ~/.ssh /home/deploy
```

Reconnect as `deploy` and confirm `sudo -v` works. Everything below is as
`deploy`.

## 3. Host preparation

Follow [04 — Linux installation](04-linux-installation.md) §1–§7:
system update, base packages, Docker Engine + Compose v2, add `deploy` to the
`docker` group, create `/opt/openhie`.

Quick version:

```bash
sudo apt-get update && sudo apt-get -y upgrade
sudo apt-get install -y ca-certificates curl git jq openssl python3 wireguard ufw
curl -fsSL https://get.docker.com | sh
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER" && newgrp docker
sudo mkdir -p /opt/openhie && sudo chown "$USER:$(id -gn)" /opt/openhie
```

## 4. SSH security

Doc 04 §8: disable root login and password auth, `sudo systemctl reload ssh`.
Verify key login still works from a second terminal before closing the first.

## 5. System updates

Already done in §3. Set up unattended security updates (recommended):

```bash
sudo apt-get install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

## 6. Firewall & required ports

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
```

### Domain mode (`vps`)

```bash
sudo ufw allow 80/tcp     # ACME HTTP-01 + HTTPS redirect
sudo ufw allow 443/tcp    # Caddy
sudo ufw enable
```

**Do not** open 5000/8080/9000. Compose still publishes them on all interfaces;
`ufw` is what keeps them off the internet (`SETUP-WINDOWS.md` §10g). Their public
equivalents are `openhim.`, `api.`, `console.<domain>` on 443.

### Raw-IP test mode (`vps-ip`)

```bash
sudo ufw allow 80/tcp                       # Keycloak via caddy-ip
sudo ufw allow from <admin-ip> to any port 5000 proto tcp   # OpenHIM tx (self-signed)
sudo ufw allow from <admin-ip> to any port 8080 proto tcp   # OpenHIM API
sudo ufw allow from <admin-ip> to any port 9000 proto tcp   # Console
sudo ufw allow <wg-port>/udp                # WireGuard, if this VPS is a peer
sudo ufw enable
```

`5001`, `8081`, `8083` are loopback-only in Compose — no rule needed. Never open
`5432`, `27017`, or mediator ports (`keycloak/SETUP.md` §9).

## 7. Get the code

```bash
cd /opt
git clone https://github.com/ETech-Nepal/openhim.git openhie
cd /opt/openhie
```

Repo URL from `keycloak/SETUP.md` §0 / `deploy-vps.sh` (`ETech-Nepal/openhim`).
Older docs reference other org names; this is current.

## 8. Directory structure, permissions, env files

```bash
for d in mediator admin-mediator patient-portal-mediator fhir-intake-mediator; do
  cp "$d/.env.example" "$d/.env"
done
mkdir -p openhim-config
[ -f openhim-config/realm-public.pem ] || touch openhim-config/realm-public.pem
```

Why the empty `realm-public.pem`: `docker-compose.yml` bind-mounts it into
`openhim-core`. If it does not exist, Docker creates the mount target as a
**directory**, the entrypoint's `cat` yields nothing, and every JWT fails
`JWT could not be verified: secret or public key must be provided`
(`SETUP-WINDOWS.md` §1b). It is overwritten with the real key in §11.

Lock down the env files (they will hold the OpenHIM root password):

```bash
chmod 600 */.env openhim-config/realm-public.pem
```

### Root `.env` for compose variable substitution

**Domain mode** — create `/opt/openhie/.env`:

```
DOMAIN=hie.example.org
KEYCLOAK_PUBLIC_URL=https://keycloak.hie.example.org
KEYCLOAK_ISSUER=https://keycloak.hie.example.org/realms/openhie
```

**Raw-IP mode** — create `/opt/openhie/.env`:

```
VPS_IP=203.0.113.10
KEYCLOAK_PUBLIC_URL=http://203.0.113.10
KEYCLOAK_ISSUER=http://203.0.113.10/realms/openhie
```

`DOMAIN` must be the bare zone (no scheme, no subdomain). `KEYCLOAK_PUBLIC_URL`
becomes Keycloak's `KC_HOSTNAME` (the `iss` of every token);
`KEYCLOAK_ISSUER` becomes OpenHIM's `authentication_jwt_issuer`. They must match
apart from the `/realms/openhie` suffix, or every transaction 401s
(`SETUP-WINDOWS.md` §10b).

`deploy-vps.sh` writes these lines for you (§ automated setup, doc 06).

## 9. Reach JeMPI

The `mediator` and `admin-mediator` need `JEMPI_BASE_URL` in their `.env`. Pick one:

### Option A — public port (simplest; test data only)

```bash
sed -i 's#^JEMPI_BASE_URL=.*#JEMPI_BASE_URL=http://202.51.71.81:50000/JeMPI#' \
  mediator/.env admin-mediator/.env
curl http://202.51.71.81:50000/JeMPI/countRecords     # must return JSON
```

Traffic is unencrypted and JeMPI has no TLS/auth of its own — restrict `:50000`
to this VPS's IP on the JeMPI host firewall (`keycloak/SETUP.md` §3 Option A,
`SETUP-WINDOWS.md` §4).

### Option B — WireGuard tunnel (keeps the default `10.8.0.1`)

```bash
sudo cp <your-wg0.conf> /etc/wireguard/wg0.conf   # AllowedIPs must include 10.8.0.0/24
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0
curl http://10.8.0.1:50000/JeMPI/countRecords              # from host
docker exec mediator wget -qO- http://10.8.0.1:50000/JeMPI/countRecords  # from container (after §10)
```

If the host works but the container hangs:

```bash
sudo iptables -t nat -A POSTROUTING -s 172.16.0.0/12 -o wg0 -j MASQUERADE
sudo sysctl -w net.ipv4.ip_forward=1
```

(Persist the iptables rule with `iptables-persistent` or a systemd unit.)

## 10. DNS (domain mode only)

Create **four A records**, all pointing at the VPS public IP, and let them
resolve **before** the first `--profile vps up` (Caddy requests certs on boot;
a name that does not resolve fails ACME and hits Let's Encrypt rate limits —
`SETUP-WINDOWS.md` §10a):

| Record | Proxies to (internal) | Purpose |
|---|---|---|
| `keycloak.<DOMAIN>` | `keycloak:8080` | token endpoint + admin console |
| `openhim.<DOMAIN>` | `openhim-core:5001` | client traffic: `/fhir`, `/ingest` |
| `api.<DOMAIN>` | `openhim-core:8080` (self-signed, skipped inside) | Core API for the Console |
| `console.<DOMAIN>` | `openhim-console:80` | Console UI |

Verify: `dig +short keycloak.<DOMAIN> openhim.<DOMAIN> api.<DOMAIN> console.<DOMAIN>`.

Source: `Caddyfile`.

## 11. Start the stack

### Change default secrets first (domain mode — public admin surfaces)

- `KC_BOOTSTRAP_ADMIN_PASSWORD` in `docker-compose.yml` (ships `admin`).
- HAPI DB / Mongo credentials in `docker-compose.yml` (ship `admin`/`admin`) —
  recommended for production.

### Bring it up

Domain mode:

```bash
cd /opt/openhie
docker compose --profile vps up -d --build
docker compose ps
docker compose logs -f caddy      # watch: "certificate obtained successfully" per name
```

Raw-IP mode:

```bash
docker compose --profile vps-ip up -d --build
docker compose ps
```

Local-style (no Caddy — only if this is not really a VPS):

```bash
docker compose up -d
```

Expect running: `hapi-db`, `mongo-db`, `openhim-core`, `openhim-console`, `fhir`,
`keycloak`, `mediator`, `admin-mediator`, `patient-portal-mediator`,
`fhir-intake-mediator` (+ `caddy` or `caddy-ip` for a profile).
`fhir` shows `unhealthy` for ~30–60 s while HAPI boots — normal (`DEMO.md` §1).
Mediators **crash-loop** until §12 and §13 are done — expected
(`keycloak/SETUP.md` §1).

> **Never `docker compose down`.** It can wipe Keycloak's H2 realm. Use
> `docker compose stop` / `start` (add `--profile vps` if you used it).
> Source: `DEMO.md` warning block.

## 12. OpenHIM first login & password propagation

1. Domain mode: browse `https://console.<DOMAIN>`. Local/raw-IP:
   `http://<host>:9000`. First accept the self-signed cert at
   `https://<host>:8080/heartbeat` (or `https://api.<DOMAIN>/heartbeat`).
2. Log in `root@openhim.org` / `openhim-password`. Set a new password. Record it.
3. Propagate to the four mediators:

```bash
NEWPW='<the-password-you-set>'
for d in mediator admin-mediator patient-portal-mediator fhir-intake-mediator; do
  sed -i "s/^OPENHIM_PASSWORD=.*/OPENHIM_PASSWORD=${NEWPW}/" "$d/.env"
done
docker compose up -d --force-recreate mediator admin-mediator patient-portal-mediator fhir-intake-mediator
```

`restart` does **not** reload `.env` — use `up -d --force-recreate`
(`keycloak/SETUP.md` §2c). Console → **Mediators**: all four green.

## 13. Keycloak realm

```bash
curl -fsS http://localhost:8083/realms/openhie/.well-known/openid-configuration | jq .issuer
```

Non-empty issuer → realm exists (auto-imported from `keycloak/realm-export.json`
by `--import-realm`), skip to §14. Otherwise:

```bash
./keycloak/setup.sh        # creates realm openhie + demo-client + demo/demo123
```

## 14. Realm public key into OpenHIM

```bash
./keycloak/extract-realm-pubkey.sh                 # writes openhim-config/realm-public.pem
docker compose up -d --force-recreate openhim-core
docker compose restart mediator admin-mediator patient-portal-mediator fhir-intake-mediator
```

OpenHIM verifies JWTs against this **file** at boot, not a live Keycloak call.
Any realm rebuild rotates the RSA key → re-run this or every token fails
`JWT could not be verified` (`keycloak/SETUP.md` §5). Force-recreating
`openhim-core` changes its container IP, hence the mediator restart after.

## 15. Console API address (domain mode only)

The Console calls the Core API from the **user's browser**. Set on the live
`openhim-console` service (shape is in the commented block in
`docker-compose.yml`; procedure in `SETUP-WINDOWS.md` §10e):

```yaml
    environment:
      OPENHIM_CONSOLE_PROTOCOL: "https"
      OPENHIM_CORE_MEDIATOR_HOSTNAME: "api.hie.example.org"
      OPENHIM_MEDIATOR_API_PORT: "443"
```

```bash
docker compose --profile vps up -d --force-recreate openhim-console
```

## 16. Onboard the first hospital

One command per facility — NHFR code + name:

```bash
./keycloak/onboard-hospital.sh 3130400221 "Bharatpur Hospital"
```

It creates: HAPI `Organization` (identifier = NHFR code), an RSA keypair
(`keycloak/keys/3130400221.key.pem`), a Keycloak `private_key_jwt` client with a
protocol mapper forcing the token `sub` to the NHFR code, and an OpenHIM Client
(`clientID` = NHFR code, role `np-fhir-clients`). It verifies the token `sub` and
fails at step 4/5 if Keycloak rejects the `sub` override — fallback:
`FACILITY_REGISTRY_JSON={"<keycloak-uuid>":"<nhfr>"}` in `mediator/.env` +
`docker compose up -d --force-recreate mediator` (`keycloak/SETUP.md` §6).

Hand `keycloak/keys/<nhfr>.key.pem` to the hospital over a secure channel, then
delete your copy. `keycloak/keys/` is gitignored.

From an admin machine **outside** the VPS, point the script at the public host:

```bash
KEYCLOAK_URL=https://keycloak.hie.example.org ./keycloak/onboard-hospital.sh <nhfr> "<name>"
```

## 17. Backend / frontend / MPI deployment

- **Backend (mediators):** already deployed by compose (§11). They self-register
  their channels with OpenHIM on boot (`syncChannels()` in each
  `src/openhim.js`). No manual channel creation.
- **Frontend:** OpenHIM Console (§11). The admin duplicate-review UI
  (`../../admin_portal`) is **not in this repo** — deploy separately; it talks to
  the `admin-mediator` through OpenHIM's `/admin` channel.
- **MPI:** JeMPI is external (§9). Linker config to apply on the JeMPI host is in
  `jempi-config/` — see [11 — MPI](11-mpi-jempi.md) §7.
- **admin-mediator DB:** the `admin_review` Postgres database is created
  automatically at boot (`admin-mediator/src/db/pool.js` `migrate()`).

## 18. Service management & boot persistence

Every service has `restart: unless-stopped` (`docker-compose.yml`), and Docker is
`systemctl enable`d (§3), so the stack comes back after a reboot. Full details:
[18 — Service management](18-service-management.md).

## 19. Logging, monitoring, health checks

- `docker compose logs -f <service>`; `docker compose ps` shows health.
- Health endpoints: OpenHIM `https://<host>:8080/heartbeat`; HAPI
  `http://localhost:8081/fhir/metadata`; each mediator `GET /health` (internal
  only). See [20 — Logging & monitoring](20-logging-monitoring.md).

## 20. Deployment verification

```bash
# a. containers
docker compose ps            # all Up; fhir healthy after ~1 min

# b. auth chain
TOKEN=$(./keycloak/get-jwt-client-token.sh 3130400221)     # non-empty JWT
# (domain mode: prefix KEYCLOAK_URL=https://keycloak.<DOMAIN>)

# c. end-to-end Patient write
curl -k -sS -X POST https://localhost:5000/fhir/Patient \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/fhir+json' \
  -d '{"resourceType":"Patient","name":[{"family":"SHRESTHA","given":["KAMANA"]}],
       "gender":"female","birthDate":"2001-06-25",
       "telecom":[{"system":"phone","value":"9800000000"}]}' | jq '{id, identifier}'
```

Expected (c): `201`/`200` with an opaque `id` and both `nepal-health-id` and
`jempi-golden-uid` in `identifier`. Then OpenHIM Console → **Transactions** →
that request → **orchestrations** shows `JeMPI register` → `HAPI read Patient by
Health ID` → `PUT HAPI Patient` (`DEMO.md` §6).

Domain mode client traffic goes to `https://openhim.<DOMAIN>/fhir/Patient` with a
real cert (no `-k`).

Full acceptance list: [25 — Verification checklist](25-verification-checklist.md).
