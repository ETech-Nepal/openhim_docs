# 20 — Logging & Monitoring

## 1. Where logs are

All logs are **container stdout/stderr** — there is no file logging configured.

| Source | Command | Format |
|---|---|---|
| Any service | `docker compose logs -f <svc>` | per-image |
| Tail N lines | `docker compose logs --tail 100 <svc>` | — |
| All services | `docker compose logs -f` | interleaved |
| Since a time | `docker compose logs --since 10m <svc>` | — |

| Service | Logger / notes |
|---|---|
| `mediator`, `fhir-intake-mediator`, `admin-mediator`, `patient-portal-mediator` | **pino** + `pino-http`. `NODE_ENV=development` → `pino-pretty`, level `debug`; `production` → JSON, level `info` (`src/lib/logger.js`) |
| `openhim-core` | OpenHIM's own logger; `NODE_ENV=development` in compose = verbose |
| `openhim-console` | nginx-style access log from the image |
| `fhir` (HAPI) | Spring Boot / Logback; `format_sql: false`, `show_sql: false` |
| `hapi-db`, `mongo-db` | Postgres / Mongo server logs |
| `keycloak` | Quarkus log; `start-dev` is chatty |
| `caddy` | access + TLS/ACME events; `docker compose logs -f caddy` to watch cert issuance |

Docker's default json-file driver keeps logs unbounded. **Recommended
production:** set `logging:` limits or a driver in `docker-compose.yml`, e.g.

```yaml
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "5" }
```

(not present in the repo).

## 2. The OpenHIM transaction log = the primary audit + trace

Every routed request and every downstream call the mediator makes is recorded as
a **transaction** with an **orchestrations** list in OpenHIM's Mongo
(`transactions` collection), viewable in the Console → **Transactions**.

- Patient write → orchestrations `JeMPI register` → `HAPI read Patient by Health
  ID` → `PUT HAPI Patient` (`DEMO.md` §6).
- `/ingest` raw row → 4 orchestrations (Org lookup, nested HAPI Org read, Bundle
  POST, nested JeMPI+HAPI writes).
- Every admin merge → orchestrations for each `relink` + each HAPI move/retire —
  this is the audit trail for an irreversible identity change
  (`admin-mediator/src/openhim.js` comment).

Retention: OpenHIM's default. **Recommended production:** configure task
retention + ship transactions off-box.

## 3. Health endpoints

| Target | Check | Expected |
|---|---|---|
| OpenHIM Core | `curl -k https://<host>:8080/heartbeat` | JSON heartbeat body |
| HAPI FHIR | `curl -fsS http://127.0.0.1:8081/fhir/metadata` | CapabilityStatement |
| Keycloak realm | `curl -fsS http://127.0.0.1:8083/realms/openhie/.well-known/openid-configuration \| jq .issuer` | the issuer URL |
| JeMPI | `curl <JEMPI_BASE_URL>/countRecords` | `{"goldenRecords":N,"interactions":M}` |
| mediator (each) | `docker exec <svc> wget -qO- http://localhost:<port>/health` | `{"status":"ok"}` |
| Compose healthchecks | `docker compose ps` | `fhir`, `hapi-db`, `keycloak`, `openhim-core`, `openhim-console` report `healthy` |

Container healthchecks defined in `docker-compose.yml`:
`hapi-db` (`pg_isready`), `keycloak` (`/dev/tcp` port probe — listening, not full
readiness), `openhim-core` (`/heartbeat`), `openhim-console` (`curl`),
`fhir` (`/fhir/metadata`). The mediators have **no** compose healthcheck (they
each expose `GET /health` internally).

## 4. Resource / host monitoring

No monitoring stack is bundled. Baseline commands:

```bash
docker stats --no-stream                      # per-container CPU / mem / net / block IO
df -h /var/lib/docker                          # image + volume disk usage
docker system df                              # docker-specific disk breakdown
free -m ; uptime                              # host memory + load
docker compose ps                            # up/health
docker exec hapi-db psql -U admin -d hapi -c \
  "select count(*) from hfj_resource;"        # HAPI resource count trend
docker exec hapi-db psql -U admin -d admin_review -c \
  "select status, count(*) from review_tasks group by status;"   # review queue
curl -s <JEMPI_BASE_URL>/countRecords         # golden record / interaction growth
```

**Recommended production:** Prometheus + node-exporter + cAdvisor (or the
provider's metrics), alerting on container restarts, disk > 80%, HAPI pool
saturation, JeMPI reachability, and mediator `502` rate from the OpenHIM tx log.
Not present — **Requires confirmation** if wanted.

## 5. Useful diagnostic one-liners

```bash
# which mediator is crash-looping and why
for s in mediator fhir-intake-mediator admin-mediator patient-portal-mediator; do
  echo "== $s =="; docker compose logs --tail 20 "$s"; done

# JWT verification failures at OpenHIM
docker compose logs --tail 200 openhim-core | grep -i "jwt\|could not be verified"

# is the realm key stale?
diff <(curl -fsS http://localhost:8083/realms/openhie | jq -r .public_key) \
     <(grep -v '^-----' openhim-config/realm-public.pem | tr -d '\n')

# JeMPI reachability from inside a container
docker exec mediator wget -qO- "$JEMPI_BASE_URL/countRecords" || echo "JeMPI unreachable from container"

# recent transactions with a non-2xx status (via Mongo)
docker exec mongo-db mongo openhim-development --quiet --eval \
  'db.transactions.find({"response.status":{$gte:400}},{ "request.path":1,"response.status":1,"request.timestamp":1}).sort({"request.timestamp":-1}).limit(20)'
```
