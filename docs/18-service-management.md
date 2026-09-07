# 18 — Service Management

The process manager is **Docker Compose** (project name `openhim`). There are no
systemd units for individual services; Docker itself is the systemd-managed unit.

---

## 1. Lifecycle commands

Run from the repo root (`/opt/openhie`). Add `--profile vps` (or `vps-ip`)
whenever you used it at `up` time — otherwise Caddy is stopped/left out.

| Action | Command |
|---|---|
| Start all | `docker compose up -d` (`--build` first time / after code changes) |
| Start (VPS) | `docker compose --profile vps up -d --build` |
| Stop all (safe) | `docker compose stop` |
| Start after stop | `docker compose start` |
| Restart one service | `docker compose restart <svc>` — **does NOT reload `.env`** |
| Reload `.env` for one service | `docker compose up -d --force-recreate <svc>` |
| Status + health | `docker compose ps` |
| Logs (follow) | `docker compose logs -f <svc>` |
| Logs (tail) | `docker compose logs --tail 100 <svc>` |
| Full teardown (destructive) | `docker compose down -v --rmi all` — see [23](23-rollback-disaster-recovery.md) |

### The `down` rule

> **Never `docker compose down`** for routine ops. It can silently wipe
> Keycloak's embedded H2 realm (the container boots a fresh empty DB with no
> error). `docker compose restart keycloak` and `up -d --force-recreate keycloak`
> are safe (data survives, tested). Use `stop`/`start` to halt the stack.
> Source: `DEMO.md` warning block, `SETUP-WINDOWS.md` §2.

`down -v --rmi all` is only correct as a deliberate full reset
([23 §5](23-rollback-disaster-recovery.md)).

---

## 2. Per-service reference

| Service | `restart:` | Depends on | Start command (compose) | Reload trigger |
|---|---|---|---|---|
| `caddy` / `caddy-ip` | `unless-stopped` | openhim-core, keycloak, (console) | image default | edit `Caddyfile` + `docker exec caddy caddy reload` |
| `openhim-core` | `unless-stopped` | mongo-db | wrapped entrypoint (injects realm key) | `up -d --force-recreate` after `realm-public.pem` changes |
| `openhim-console` | `unless-stopped` | openhim-core | image default | `up -d --force-recreate` after env change |
| `mongo-db` | `unless-stopped` | — | image default | — |
| `keycloak` | `unless-stopped` | — | `start-dev --import-realm` | `restart` / `up -d --force-recreate` (never `down`) |
| `fhir` (HAPI) | `unless-stopped` | `hapi-db` (healthy) | image default | `up -d --force-recreate` after `application.yaml` change |
| `hapi-db` | `unless-stopped` | — | image default; healthcheck `pg_isready` | — |
| `mediator` | `unless-stopped` | openhim-core, fhir | `sh -c "npm install && npm run dev"` | `up -d --force-recreate` after `.env` change |
| `fhir-intake-mediator` | `unless-stopped` | openhim-core (started), mediator (started) | `sh -c "npm install && npm run dev"` | `up -d --force-recreate` |
| `admin-mediator` | `unless-stopped` | hapi-db (healthy), openhim-core, fhir | `sh -c "npm install && npm run dev"` | `up -d --force-recreate` |
| `patient-portal-mediator` | `unless-stopped` | openhim-core, fhir | `sh -c "npm install && npm run dev"` | `up -d --force-recreate` |

Mediators **crash-loop** on boot until the OpenHIM password is propagated
([05 §12](05-vps-deployment.md)) and the realm key is extracted
([05 §14](05-vps-deployment.md)) — expected.

---

## 3. Boot persistence (survives reboot)

Two things make the stack come back automatically after a host reboot:

1. **Docker daemon enabled:** `sudo systemctl enable --now docker`
   ([04 §4](04-linux-installation.md), also done by `deploy-vps.sh`).
2. **`restart: unless-stopped`** on every service in `docker-compose.yml` —
   Docker restarts them on daemon start, unless they were explicitly `stop`ped.

Verify:

```bash
systemctl is-enabled docker            # "enabled"
sudo reboot
# after reconnect:
docker compose ps                      # all Up (add --profile vps if used)
```

> Caveat: a service `stop`ped before the reboot stays stopped
> (`unless-stopped`). After a reboot, if you used a profile, re-run
> `docker compose --profile vps up -d` to be sure Caddy is running.

**Recommended production:** a tiny systemd unit that runs
`docker compose --profile vps up -d` on boot from the repo dir, so the profile
flag is never forgotten. Not present in the repo — **Requires confirmation** if
wanted.

---

## 4. Applying a config change — decision table

| Changed | Command |
|---|---|
| a mediator `.env` value | `docker compose up -d --force-recreate <mediator>` |
| `OPENHIM_PASSWORD` (root pw) | update all four `*/.env`, then `up -d --force-recreate` those four |
| `openhim-config/realm-public.pem` (realm rebuilt) | `./keycloak/extract-realm-pubkey.sh` → `up -d --force-recreate openhim-core` → `restart` the 4 mediators |
| `hapi-config/application.yaml` | `up -d --force-recreate fhir` |
| `Caddyfile` | `docker exec caddy caddy reload --config /etc/caddy/Caddyfile` |
| root `.env` (`DOMAIN`/`VPS_IP`/`KEYCLOAK_*`) | `docker compose --profile vps up -d --force-recreate keycloak openhim-core caddy` |
| mediator **source code** | bind-mounted + `node --watch` → auto-reload (but `admin-mediator/README.md` notes `--watch` is unreliable through the bind mount there → `docker compose restart admin-mediator`) |
| mediator **dependencies** (`package.json`) | `docker compose up -d --build <mediator>` (or `--force-recreate`, since the container re-runs `npm install` on start) |

---

## 5. Scaling

Not supported as shipped: `admin_review` DB creation races are only *tolerated*
(`42P04` swallowed), channel `syncChannels()` would race, and mediators have no
shared-state coordination. Single instance per mediator. **Recommended
production:** put a real WSGI-style process count / clustering story in place
before scaling — currently **out of scope** (`FHIR_MEDIATOR_IMPLEMENTATION.md`
§9).
