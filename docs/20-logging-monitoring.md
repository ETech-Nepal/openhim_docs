# 20. Logging and Monitoring

## Logging and Monitoring

All logs are container standard output. Mediators log with pino (JSON at level `info` when `NODE_ENV=production`). Docker's default json-file driver keeps logs without a size limit; configure `logging` limits in `docker-compose.yml` for production. The OpenHIM transaction log (Console, Transactions) is the primary audit trail and shows the orchestration of every request, including each merge.

**Health endpoints**

| Target | Check | Expected |
| --- | --- | --- |
| OpenHIM Core | `curl -k https://127.0.0.1:8080/heartbeat` on the host | JSON heartbeat |
| HAPI FHIR | `curl -fsS http://127.0.0.1:8081/fhir/metadata` | CapabilityStatement |
| Keycloak realm | `curl -fsS http://127.0.0.1:8083/realms/openhie/.well-known/openid-configuration \| jq .issuer` | Issuer URL |
| JeMPI | `curl <JEMPI_BASE_URL>/countRecords` | Record counts |
| Host | `docker stats --no-stream`; `df -h /var/lib/docker`; `docker system df` | Within capacity |
