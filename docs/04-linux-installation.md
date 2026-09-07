# 04 — Linux Installation (host preparation)

Target: a fresh **Debian 12 / Ubuntu 22.04+** 64-bit host. Every command says
where to run it and as which user. This document stops at "stack can be started";
the full runbook is [05 — VPS deployment](05-vps-deployment.md).

All commands run **on the target host** over SSH.

## 1. System update

Run as a sudo-capable user:

```bash
sudo apt-get update && sudo apt-get -y upgrade
```

What it does: refreshes the package index and applies security updates. Expected
result: exits 0; a reboot is only needed if the kernel changed
(`ls /var/run/reboot-required` exists → `sudo reboot`).

## 2. Timezone (optional but recommended)

The FHIR intake mapper hard-codes the Nepal offset `+05:45` on
`Encounter.period.start` (`fhir-intake-mediator/src/mappers/cdrsEncounter.js`),
so container time only matters for logs and TLS. Set it if you want readable
logs:

```bash
sudo timedatectl set-timezone Asia/Kathmandu
timedatectl        # verify: "Time zone: Asia/Kathmandu"
```

## 3. Base packages

Run as sudo:

```bash
sudo apt-get install -y \
  ca-certificates curl git jq openssl python3 wireguard ufw
```

| Package | Needed by |
|---|---|
| `git` | clone this repo |
| `jq` | `keycloak/*.sh`, `extract-realm-pubkey.sh` |
| `curl` | scripts + healthchecks |
| `openssl` | `keycloak/create-jwt-client.sh`, `get-jwt-client-token.sh` |
| `python3` | `keycloak/onboard-hospital.sh` (reads the JWT `sub` claim) |
| `wireguard` | tunnel to the JeMPI host (only if you use Option B, doc 05 §9) |
| `ufw` | host firewall (doc 05 §6) |

`fold` and `base64` are in `coreutils` (already present).

## 4. Install Docker Engine + Compose v2

The Docker convenience script (matches `deploy-vps.sh`, which installs
`docker.io` + `docker-compose-v2` from apt — either is fine; the official repo is
preferred for current versions):

```bash
# as sudo
curl -fsSL https://get.docker.com | sh
sudo systemctl enable --now docker
docker --version
docker compose version        # must print v2.x
```

What it does: installs `docker-ce`, `containerd`, and the `docker-compose-plugin`,
then enables the daemon at boot. Expected: both version commands succeed.

## 5. Run Docker as a non-root user

```bash
sudo usermod -aG docker "$USER"
newgrp docker            # or log out and back in
docker run --rm hello-world
```

Expected: `hello-world` prints "Hello from Docker!". If you skip this, every
`docker compose` command below needs `sudo`.

**Recommended production:** keep the deploy user non-root and in the `docker`
group only; do not run the stack as `root`.

## 6. Create a deploy location

```bash
sudo mkdir -p /opt/openhie
sudo chown "$USER:$(id -gn)" /opt/openhie
```

`deploy-vps.sh` uses `/opt/openhie` (`DEST`) by default. Any path works as long
as it has no spaces and is not on a network/OneDrive mount
(`SETUP-WINDOWS.md` §0c warns about bind-mount failures).

## 7. Kernel setting for container → tunnel routing (only if using WireGuard)

If the mediator container must reach JeMPI through a WireGuard tunnel on the host:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-openhie.conf
```

And, after the tunnel is up, masquerade the Docker subnet out the tunnel
interface (from `keycloak/SETUP.md` §3 Option B):

```bash
sudo iptables -t nat -A POSTROUTING -s 172.16.0.0/12 -o wg0 -j MASQUERADE
```

Skip this entirely if you point `JEMPI_BASE_URL` at the public
`http://202.51.71.81:50000/JeMPI` (doc 05 §9 Option A).

## 8. SSH hardening (recommended production)

Not required by the stack, but standard for a VPS. Edit
`/etc/ssh/sshd_config.d/hardening.conf`:

```
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

```bash
sudo systemctl reload ssh
```

Ensure you have a working key-based login **before** disabling passwords.

## 9. Firewall (baseline; full rules in doc 05 §6)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

Add the deployment-mode-specific ports from doc 05 §6 before you expose the
stack.

## 10. Verification

```bash
docker compose version          # v2.x
git --version
jq --version && openssl version && python3 --version
id -nG | tr ' ' '\n' | grep -x docker   # prints "docker"
docker run --rm hello-world     # succeeds
```

All five succeed → the host is ready. Proceed to
[05 — VPS deployment](05-vps-deployment.md).
