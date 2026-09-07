# 24 — Troubleshooting

Format per issue: **Symptoms → Diagnostic commands → Possible cause →
Resolution → Verification.** Consolidated from `keycloak/SETUP.md`,
`SETUP-WINDOWS.md`, `DEMO.md`, and the mediator source.

---

## 1. Stack won't start / a container exits immediately

**Symptoms:** `docker compose ps` shows a container `Exited` or restarting.
**Diagnostics:** `docker compose logs --tail 50 <svc>`.
**Causes & fixes:**

| Container | Cause | Fix |
|---|---|---|
| any mediator | `.env` missing or `OPENHIM_PASSWORD` blank | create `<svc>/.env` from `.env.example`, set `OPENHIM_PASSWORD`, `docker compose up -d --force-recreate <svc>` |
| any mediator | zod config validation failed (`Invalid env config:` in log) | fix the flagged var; `MEDIATOR_URN`, URLs must be valid |
| `caddy` / `caddy-ip` | `DOMAIN` / `VPS_IP` unset in the **root** `.env` | add it; `docker compose --profile vps up -d` |
| `caddy` | `address already in use` on `:80` | both profiles started — run only `vps` **or** `vps-ip` |
| `openhim-core` | `JWT could not be verified: secret or public key must be provided` on every request | `openhim-config/realm-public.pem` is empty or a **directory** — see §3 |
| `fhir` | `unhealthy` for < 60 s at boot | normal, wait (`DEMO.md` §1) |
| `fhir` | `unhealthy` > 2 min | `docker compose logs hapi-db` — Postgres not ready / bad creds |

**Verification:** `docker compose ps` all `Up`; mediators log `listening on :<port>`.

---

## 2. Port already in use

**Symptoms:** `bind: address already in use` on `up`.
**Diagnostics:** `sudo ss -ltnp | grep -E ':(80|443|5000|8080|9000|8081|8083)'`.
**Cause:** another process (or a previous stack) holds the port.
**Resolution:** stop the other process, or change the host port mapping in
`docker-compose.yml`. Common: system nginx/apache on `80`/`443` → stop it, Caddy
owns the edge.

---

## 3. `JWT could not be verified` / `realm-public.pem` problems

**Symptoms:** 401 at `:5000` with a fresh token; core log
`JWT could not be verified`.
**Diagnostics:**

```bash
ls -ld openhim-config/realm-public.pem                       # file, not "d..." directory?
head -1 openhim-config/realm-public.pem                       # -----BEGIN PUBLIC KEY-----
diff <(curl -fsS http://localhost:8083/realms/openhie | jq -r .public_key) \
     <(grep -v '^-----' openhim-config/realm-public.pem | tr -d '\n')   # empty = in sync
```

**Causes & fixes:**

| Cause | Fix |
|---|---|
| PEM is a directory (Docker created the mount target before the file) | `docker compose stop openhim-core && rm -rf openhim-config/realm-public.pem && ./keycloak/extract-realm-pubkey.sh && docker compose up -d --force-recreate openhim-core` |
| PEM empty | `./keycloak/extract-realm-pubkey.sh` then force-recreate `openhim-core` |
| PEM **stale** (realm was rebuilt → new RSA key) | same: re-extract + force-recreate + `docker compose restart` the 4 mediators |
| `openhim-core` was `restart`ed not `--force-recreate`d | force-recreate (entrypoint only reads the mount at boot) |

**Verification:** the `diff` above is empty; a fresh token POST returns 201.

---

## 4. 401 at `:5000` with a valid-looking token

**Diagnostics:** decode the token (jwt.io / `get-jwt-client-token` prints it) —
check `iss` and `aud`.
**Cause:** `iss` ≠ `authentication_jwt_issuer`.

- Local: token `iss` must be exactly `http://localhost:8083/realms/openhie`.
- VPS: `KEYCLOAK_PUBLIC_URL` / `KEYCLOAK_ISSUER` in the **root `.env`** must
  match, and clients must request tokens from that same host
  (`KEYCLOAK_URL=https://keycloak.<DOMAIN>`).

**Resolution:** align the root `.env` values; `docker compose --profile vps up -d
--force-recreate keycloak openhim-core`; re-extract the realm key.
**Verification:** `curl .../.well-known/openid-configuration | jq .issuer` equals
`KEYCLOAK_ISSUER`; POST returns 201.

---

## 5. 403 at `:5000` (or `:5000/ingest`)

**Cause:** the OpenHIM Client exists but lacks the channel's role.
**Diagnostics:** OpenHIM Console → Clients → the client → roles.
**Resolution:**

- Hospital: re-run `./keycloak/onboard-hospital.sh <nhfr> "<name>"` (step 5/5
  fixes the Client role `np-fhir-clients`).
- `/ingest`: set `OPENHIM_CHANNEL_ROLE=np-fhir-clients` in
  `fhir-intake-mediator/.env` (to reuse hospital clients) + `up -d
  --force-recreate fhir-intake-mediator`.

**Verification:** POST returns 201/200.

---

## 6. 404 at `:5000/<path>`

**Cause:** no channel matched the URL.
**Diagnostics:** OpenHIM Console → Channels — is the expected channel present and
**Enabled**? `docker compose logs <mediator> | grep -i "channel"`.
**Resolution:** `docker compose restart <mediator>` — `syncChannels()` re-upserts
on boot. If the mediator itself isn't registered, fix §1 first.
**Verification:** Channels tab lists the channel; request routes.

---

## 7. Mediator missing under Console → Mediators

**Cause:** `OPENHIM_PASSWORD` in `<svc>/.env` ≠ the OpenHIM root password.
**Diagnostics:** `docker compose logs <svc> | grep -i "openhim"` →
"OpenHIM registration failed".
**Resolution:** set the correct password in all four `*/.env`,
`docker compose up -d --force-recreate` them (a plain `restart` won't reload
`.env`).
**Verification:** Mediators tab shows it green/heartbeating.

---

## 8. `502` + `JeMPI register failed` / timeout

**Diagnostics:**

```bash
grep -E '^JEMPI_BASE_URL' mediator/.env admin-mediator/.env
curl "$(grep -h '^JEMPI_BASE_URL=' mediator/.env | cut -d= -f2-)/countRecords"   # from host
docker exec mediator wget -qO- "$JEMPI_BASE_URL/countRecords"                     # from container
```

**Causes & fixes:**

| Cause | Fix |
|---|---|
| `JEMPI_BASE_URL` still `10.8.0.1` but no tunnel | switch to `http://202.51.71.81:50000/JeMPI` + `docker compose up -d --force-recreate mediator admin-mediator` |
| host reaches JeMPI, container hangs (tunnel) | `sudo iptables -t nat -A POSTROUTING -s 172.16.0.0/12 -o wg0 -j MASQUERADE; sudo sysctl -w net.ipv4.ip_forward=1` |
| WireGuard down | `sudo wg-quick up wg0`; check `wg0.conf` `AllowedIPs` includes `10.8.0.0/24` |
| JeMPI linker stuck (reads work, writes hang) | on the JeMPI host: `~/JeMPI/devops/linux/docker/d-stack-3-reboot.sh` (restarts services; **resets JeMPI data store** — `DEMO.md` §0) |
| only `admin-mediator` fails | it needs its **own** `JEMPI_BASE_URL` — set it (`SETUP-WINDOWS.md` §4) |

**Verification:** both `curl`s return `{"goldenRecords":N,...}`; a Patient POST
returns 201.

---

## 9. `422` at `:5000/ingest`

**Cause:** 0 or >1 `Organization` with `identifier=nhfr|<clientID>`.
**Diagnostics:**
`curl -k "https://localhost:8081/fhir/Organization?identifier=http://mohp.gov.np/fhir/NamingSystem/nhfr|<nhfr>" | jq '.total'`.
**Resolution:** `./keycloak/create-org.sh <nhfr> "<name>"` (creates exactly one,
412s if two exist — clean up duplicates by hand in the Tester UI).
**Verification:** `total` == 1; `/ingest` returns 201.

---

## 10. Patient created but no Health ID / golden UID in the response

**Diagnostics:** OpenHIM Console → Transactions → the request → orchestrations.
**Causes:**

| Observation | Cause | Fix |
|---|---|---|
| only `JeMPI register` orchestration, then failure | JeMPI returned no golden UID and no `exists` | check JeMPI health (§8); check demographics aren't empty |
| `JeMPI register` → `crCandidates` → still 502 | deterministic dup couldn't resolve to a golden UID | JeMPI data-consistency issue — inspect on the JeMPI host |
| response is the raw OpenHIM envelope, not a Patient | mediator reply lacked `application/json+openhim` | should not happen in current code; `docker compose restart mediator` |
| `nepal-health-id` present but `jempi-golden-uid` missing | partial write | re-POST — the conditional update is idempotent |

**Verification:** response `identifier[]` has both systems; Console shows the
3-step orchestration trail.

---

## 11. Duplicate patients not being flagged for review

**Cause (by design):** JeMPI's own review queue is always empty here
(`crRegister` is deterministic-only). Review is owned by `admin-mediator`.
**Diagnostics:**

```bash
curl -sS -u admin-portal:<pw> "https://localhost:5000/admin/review/tasks?status=OPEN" | jq '.counts'
docker compose logs --tail 50 admin-mediator | grep -i scan
```

**Resolution:** run a scan: `curl -sS -u admin-portal:<pw> -X POST
"https://localhost:5000/admin/review/scan" | jq`. Check the returned
`skipped` / `skippedCommonOnly` — a pair is not queued if nothing was comparable
or no *rare* field (dob/nid/phone) agreed
(`admin-mediator/src/lib/scoring.js`).
**Verification:** `queued` > 0 and `GET .../tasks?status=OPEN` lists the pair
with a `score` and `band`.

---

## 12. `MERGE_PARTIAL` on an admin merge

**Cause:** JeMPI relinked but HAPI reconciliation didn't finish.
**Diagnostics:** the merge response carries
`{status:"MERGE_PARTIAL", detail:"...retry..."}`; `docker compose logs
admin-mediator | grep -i "HAPI reconciliation"`.
**Resolution:** **retry the same merge** — every HAPI step is idempotent
(`admin-mediator/src/services/mergeService.js`). `POST
/admin/review/tasks/:id/merge` again with the same `survivorUid`.
**Verification:** status becomes `MERGED`; the losing Patient is `active:false`
with a `replaced-by` link; clinical records point at the survivor.

---

## 13. Keycloak realm gone after a stop

**Cause:** `docker compose down` was used.
**Resolution:** the `--import-realm` safety net recreates the realm +
`demo-client` on next boot. Re-run `extract-realm-pubkey.sh` + force-recreate
`openhim-core`, then `onboard-hospital.sh` per hospital (keypairs on disk are
reused). Full detail: [23 §6](23-rollback-disaster-recovery.md).
**Prevention:** use `docker compose stop` / `start`, never `down`.

---

## 14. `.env` change had no effect

**Cause:** used `docker compose restart` (does not reload `env_file`).
**Resolution:** `docker compose up -d --force-recreate <svc>`.
**Verification:** `docker exec <svc> sh -c 'echo $THE_VAR'` shows the new value.

---

## 15. Console browser calls fail with a network error

**Cause:** the OpenHIM Core self-signed cert is untrusted by the browser.
**Resolution:** open `https://<host>:8080/heartbeat` (or `https://api.<DOMAIN>/heartbeat`)
and click through the warning. VPS: also confirm the Console env points at
`api.<DOMAIN>:443` ([17 §6](17-nginx-domain-ssl.md)).

---

## 16. Caddy / SSL

| Symptom | Fix |
|---|---|
| `caddy` not in `docker compose ps` | add `--profile vps` |
| ACME / `obtain certificate` failures in `caddy` logs | the subdomain doesn't resolve to this host yet, or `:80` blocked — fix DNS + `ufw allow 80/tcp` |
| client still sees a cert warning on transactions | using `:5000` (self-signed) — switch to `https://openhim.<DOMAIN>` |
| Console loads but every action fails | Console still on the default API host — set `OPENHIM_CONSOLE_*` env + force-recreate |

---

## 17. `onboard-hospital.sh` fails at step 4/5

**Symptom:** `FAIL: token sub is '<uuid>', expected '<nhfr>'`.
**Cause:** Keycloak rejected the hardcoded-`sub` protocol mapper.
**Resolution (fallback):** leave the OpenHIM `clientID` as the Keycloak
service-account UUID; add to `mediator/.env`:
`FACILITY_REGISTRY_JSON={"<uuid>":"<nhfr>"}`; `docker compose up -d
--force-recreate mediator`.
**Verification:** a Patient POST as that hospital comes back with
`meta.tag` `source-facility` = the NHFR code.

---

## 18. HAPI 500s / slow under load

**Diagnostics:** `docker compose logs fhir | grep -iE "pool|timeout|deadlock"`;
`docker stats fhir hapi-db`.
**Cause:** Hikari pool (`maximum-pool-size: 10`) exhausted — often stuck mediator
retries against a down JeMPI holding HAPI connections, or a large bundle.
**Resolution:** fix the upstream cause (§8); raise `HAPI_TIMEOUT_MS` in mediator
`.env` only if genuinely large payloads; consider bumping the pool size in
`hapi-config/application.yaml` + `docker compose up -d --force-recreate fhir`.

---

## 19. Permission denied on scripts / files

| Symptom | Fix |
|---|---|
| `./keycloak/*.sh: Permission denied` | `chmod +x keycloak/*.sh` |
| `bad interpreter: /bin/bash^M` | CRLF line endings — `sed -i 's/\r$//' keycloak/*.sh` or re-clone with `--config core.autocrlf=input` (`.gitattributes` should prevent this) |
| `EACCES` writing `openhim-config/realm-public.pem` | `sudo chown "$USER" openhim-config -R` |
| docker commands need `sudo` | add your user to the `docker` group ([04 §5](04-linux-installation.md)) |

---

## 20. Diagnostic bundle (attach when asking for help)

```bash
docker compose ps
docker compose logs --tail 100 openhim-core mediator fhir-intake-mediator admin-mediator patient-portal-mediator
curl -k -s https://localhost:8080/heartbeat
curl -fsS http://localhost:8083/realms/openhie/.well-known/openid-configuration | jq .issuer
curl -s "$(grep -h '^JEMPI_BASE_URL=' mediator/.env | cut -d= -f2-)/countRecords"
ls -l openhim-config/realm-public.pem
grep -H '^KEYCLOAK\|^DOMAIN\|^VPS_IP' .env 2>/dev/null
```
