# 18. Service Management

## Operations

### Service Management

**Lifecycle commands**

| Action | Command |
| --- | --- |
| Start all | `docker compose up -d` (add `--profile vps` in domain mode) |
| Stop all (safe) | `docker compose stop` |
| Start after stop | `docker compose start` |
| Restart one service | `docker compose restart <service>` (does not reload environment files) |
| Reload environment for one service | `docker compose up -d --force-recreate <service>` |
| Status and health | `docker compose ps` |
| Follow logs | `docker compose logs -f <service>` |
| Recent logs | `docker compose logs --tail 100 <service>` |

> Warning: Use `stop` and `start` for routine operations. `docker compose down` removes the containers but keeps every named volume, including the Keycloak data in PostgreSQL. `docker compose down -v` deletes every named volume and is a deliberate full reset only.

Every service has `restart: unless-stopped`, and Docker is enabled at boot, so the stack returns after a host reboot. A service that was stopped before the reboot stays stopped. After a reboot in domain mode, run `docker compose --profile vps up -d` to make sure Caddy is running.

**Applying configuration changes**

| Changed | Command |
| --- | --- |
| A mediator environment value | `docker compose up -d --force-recreate <mediator>` |
| OpenHIM mediator user password | Change it in the Console, update `env/identity-mediator.env` and `env/transform-mediator.env`, then recreate the mediators |
| OpenHIM root password | Change it in the Console; nothing else to update |
| `hapi-config/application.yaml` | `docker compose up -d --force-recreate fhir` |
| `mediator-config/transform/` | `docker compose up -d --force-recreate transform-mediator` |
| `openhim-config/hapi-channels.json` | `./scripts/apply-hapi-channels.sh` |
| `keycloak/client-types.json` | `./scripts/apply-realm-config.sh`, then `onboard-client.sh` for each client of the changed type |
| `Caddyfile` | `docker exec caddy caddy reload --config /etc/caddy/Caddyfile` |
| Root `.env` (`DOMAIN`, `KEYCLOAK_*`, `PUBLIC_BASE_URL`) | `docker compose --profile vps up -d --force-recreate keycloak openhim-core caddy` |
| `jempi-config/config-reference-link-dp.json` | `docker compose restart identity-mediator`; apply the same file on the JeMPI host |

### Logging and Monitoring

All logs are container standard output. Mediators log with pino (JSON at level `info` when `NODE_ENV=production`). Docker's default json-file driver keeps logs without a size limit; configure `logging` limits in `docker-compose.yml` for production. The OpenHIM transaction log (Console, Transactions) is the primary audit trail and shows the orchestration of every request, including each merge.

**Health endpoints**

| Target | Check | Expected |
| --- | --- | --- |
| OpenHIM Core | `curl -k https://127.0.0.1:8080/heartbeat` on the host | JSON heartbeat |
| HAPI FHIR | `curl -fsS http://127.0.0.1:8081/fhir/metadata` | CapabilityStatement |
| Keycloak realm | `curl -fsS http://127.0.0.1:8083/realms/openhie/.well-known/openid-configuration \| jq .issuer` | Issuer URL |
| JeMPI | `curl <JEMPI_BASE_URL>/countRecords` | Record counts |
| Host | `docker stats --no-stream`; `df -h /var/lib/docker`; `docker system df` | Within capacity |
