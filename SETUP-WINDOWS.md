# Setup on Windows (WSL 2)

The single-stack deployment and its scripts are Bash. On Windows, run them inside WSL 2
with Docker Desktop's WSL integration (or Docker Engine installed inside the WSL
distribution). Production hosts should be Linux; use Windows for development and demos.

## 1. Prerequisites

| Item | Requirement |
| --- | --- |
| Windows | 10 22H2 or 11, virtualisation enabled in firmware |
| WSL | WSL 2 with Ubuntu 22.04 or 24.04 (`wsl --install -d Ubuntu-24.04` in an administrator PowerShell, then reboot) |
| Docker | Docker Desktop with **Use the WSL 2 based engine** and **WSL integration** for the Ubuntu distribution on, or Docker Engine inside WSL |
| Memory | At least 8 GB assigned to WSL (`%UserProfile%\.wslconfig`: `[wsl2]` `memory=8GB`); 12 GB or more when JeMPI runs on the same machine |
| Tools in WSL | `sudo apt-get update && sudo apt-get install -y curl jq openssl git` |

Check from the Ubuntu shell:

```bash
docker version
docker compose version
```

## 2. Clone inside the WSL file system

Keep the stack under the Linux home directory (`~/`), not under `/mnt/c/`. Bind mounts
from the Windows drive are slow and lose Unix permissions, which breaks `chmod 600` on keys
and the PostgreSQL init script.

```bash
cd ~
git clone https://github.com/ETech-Nepal/openhim_single.git openhie_stack
cd openhie_stack
cp .env.example .env
for file in env/*.env.example; do cp "$file" "${file%.example}"; done
```

## 3. Follow the Linux guide

From here on the steps are those of [SETUP-LINUX.md](SETUP-LINUX.md): fill `.env`
(secrets and `OPENHIE_IMAGE_TAG`), start the platform services, first OpenHIM login and
the mediator user, Keycloak realm configuration, platform clients and HAPI channels, the
mediators, then facility onboarding. Run every script from the Ubuntu shell.

## 4. Windows-specific points

| Topic | What to do |
| --- | --- |
| Browser access | `http://localhost:9000` (Console), `http://localhost:8083` (Keycloak) and `https://localhost:8080/heartbeat` work from the Windows browser; WSL forwards loopback ports |
| Self-signed certificate | Open `https://localhost:8080/heartbeat` once in the Windows browser and accept the warning, or the Console cannot reach the API |
| JeMPI | Run JeMPI in its own WSL distribution or on another host. On the same Docker engine, set `JEMPI_BASE_URL=http://host.docker.internal:50000/JeMPI` ([SETUP-LINUX.md](SETUP-LINUX.md), "Alternative, JeMPI on the Same Host") |
| Line endings | Clone inside WSL. A clone made on Windows with `core.autocrlf=true` gives the scripts CRLF endings and they fail with `bad interpreter` |
| Clock | DPoP proofs need a correct clock. After the laptop sleeps, WSL's clock can drift: `sudo hwclock -s` or `wsl --shutdown` and restart |
| Legacy PowerShell scripts | `openhie/keycloak/*.ps1` belong to the earlier layout; do not use them |

## 5. Verify

Run the checks in [docs/25-verification-checklist.md](docs/25-verification-checklist.md)
from the Ubuntu shell. The CDRS smoke test in [SETUP-LINUX.md](SETUP-LINUX.md) must return
`200` with a Health ID on the Patient.
