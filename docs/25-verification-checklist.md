# 25 — End-to-End Verification Checklist

Run top to bottom on a fresh deployment. Each item has the check command and the
pass condition.

## Host / infrastructure

- [ ] **Linux server prepared** — `docker compose version` → v2.x;
      `id -nG | grep -w docker`
- [ ] **Required packages installed** — `jq --version && openssl version &&
      python3 --version` all succeed
- [ ] **Docker enabled at boot** — `systemctl is-enabled docker` → `enabled`
- [ ] **Application files deployed** — `/opt/openhie/docker-compose.yml` exists;
      `git -C /opt/openhie rev-parse HEAD` prints a commit
- [ ] **Env configured** — four `*/.env` exist with a non-blank
      `OPENHIM_PASSWORD`; root `.env` has `DOMAIN` (or `VPS_IP`) +
      `KEYCLOAK_PUBLIC_URL` + `KEYCLOAK_ISSUER` for a VPS
- [ ] **`realm-public.pem` is a file** —
      `ls -ld openhim-config/realm-public.pem` (not `d...`), non-empty
- [ ] **Firewall configured** — `sudo ufw status` shows only 22/80/443
      (`vps`) or the restricted `vps-ip` set

## Containers & databases

- [ ] **All containers up** — `docker compose ps` (add `--profile vps`): every
      service `Up`; `fhir`, `hapi-db`, `keycloak`, `openhim-core`,
      `openhim-console` report `healthy`
- [ ] **HAPI reachable** — `curl -fsS http://127.0.0.1:8081/fhir/metadata` →
      CapabilityStatement
- [ ] **HAPI DB connected** —
      `docker exec hapi-db psql -U admin -d hapi -c 'select 1'` → `1`
- [ ] **`admin_review` DB created** —
      `docker exec hapi-db psql -U admin -d admin_review -c '\dt'` lists
      `review_tasks`
- [ ] **OpenHIM Mongo up** — `docker compose logs mongo-db | tail` no errors;
      `curl -k https://localhost:8080/heartbeat` returns JSON

## Auth chain

- [ ] **Realm exists** —
      `curl -fsS http://localhost:8083/realms/openhie/.well-known/openid-configuration | jq .issuer`
      equals `KEYCLOAK_ISSUER`
- [ ] **Realm key in sync** —
      `diff <(curl -fsS http://localhost:8083/realms/openhie | jq -r .public_key)
      <(grep -v '^-----' openhim-config/realm-public.pem | tr -d '\n')` is empty
- [ ] **OpenHIM root password propagated** — Console → **Mediators**: all four
      green
- [ ] **Channels present** — Console → **Channels**: `NP FHIR Orchestrator`,
      `NP FHIR Intake`, `NP Patient Admin Review`, `NP Patient Portal`, all
      Enabled
- [ ] **Hospital onboarded** —
      `TOKEN=$(./keycloak/get-jwt-client-token.sh <nhfr>)` non-empty; decoded
      `sub` == `<nhfr>` (or `FACILITY_REGISTRY_JSON` fallback in place)
- [ ] **Organization exists** —
      `curl -k "https://localhost:8081/fhir/Organization?identifier=http://mohp.gov.np/fhir/NamingSystem/nhfr|<nhfr>" | jq '.total'`
      == 1

## MPI / JeMPI

- [ ] **JeMPI reachable from host** — `curl <JEMPI_BASE_URL>/countRecords` →
      `{"goldenRecords":N,"interactions":M}`
- [ ] **JeMPI reachable from container** —
      `docker exec mediator wget -qO- "$JEMPI_BASE_URL/countRecords"` → same JSON
- [ ] **`admin-mediator` has its own `JEMPI_BASE_URL`** —
      `docker exec admin-mediator sh -c 'echo $JEMPI_BASE_URL'` non-empty
- [ ] **(JeMPI host) linker rules applied** —
      `curl -s <JEMPI_BASE_URL>/configuration | jq '.rules.link'` shows the 2
      deterministic clauses + `dob` (not `city`) in probabilistic
- [ ] **(JeMPI host) `dob` indexed** —
      `curl -s <JEMPI_BASE_URL>/configuration | jq '.demographicFields[] |
      select(.fieldName=="dob")'` shows `indexGoldenRecord`/`indexInteraction`

## Patient ID / HID

- [ ] **Health ID generator works** —
      `docker exec mediator node -e "import('./src/fhir/healthId.js').then(m=>{const
      id=m.generateHealthId();console.log(id,m.isValidHealthId(id))})"` →
      11 digits + `true`
- [ ] **Patient registration** — POST a synthetic Patient to
      `:5000/fhir/Patient` → `201`/`200` with an opaque UUID `id`
- [ ] **Health ID (Patient ID) generated** — response `identifier[]` has
      `nepal-health-id` (11 digits, Damm-valid)
- [ ] **HID / golden UID generated** — response `identifier[]` has
      `jempi-golden-uid`
- [ ] **Provenance stamped** — response `meta.tag` has `source-facility` ==
      `<nhfr>` even if the payload claimed a different `managingOrganization`
- [ ] **Patient search** —
      `GET :5000/fhir/Patient?identifier=...nepal-health-id|<id>` returns that
      one Patient
- [ ] **Patient matching / dedup** — re-POST the **same** demographics → same
      `id`, `nepal-health-id`, `jempi-golden-uid`; no new record
- [ ] **Orchestration trail** — Console → Transactions → the write shows
      `JeMPI register` → `HAPI read Patient by Health ID` → `PUT HAPI Patient`

## Intake

- [ ] **Raw CDRS row** — POST a synthetic row to `:5000/ingest`
      (`Content-Type: application/json`) → `201`; response is a FHIR result
- [ ] **Intake replay idempotent** — POST the **same** `encounter_number` again
      → no duplicate Encounter
- [ ] **Facility resolution** — the created Patient/Encounter carry
      `managingOrganization` / `serviceProvider` = `Organization/<uuid>`

## Duplicate review

- [ ] **Scan runs** —
      `POST :5000/admin/review/scan` (Basic `admin-portal`) → `200` with
      `scanned`/`queued` counts
- [ ] **Queue readable** —
      `GET :5000/admin/review/tasks?status=OPEN` → `{tasks,counts,thresholds}`
- [ ] **Merge (on a test pair)** —
      `POST :5000/admin/review/tasks/<id>/merge {survivorUid}` → `200 MERGED`;
      loser Patient `active:false` + `replaced-by`; clinical records repointed
- [ ] **Dismiss respected** — a dismissed pair is not re-raised by a rescan

## Reverse proxy / domain / TLS (VPS domain mode)

- [ ] **DNS resolves** — `dig +short keycloak. openhim. api. console.<DOMAIN>`
      all return the VPS IP
- [ ] **Certificates issued** — `docker compose logs caddy | grep -i
      "certificate obtained"` once per subdomain
- [ ] **HTTPS works** — `curl https://openhim.<DOMAIN>/fhir/... ` (no `-k`)
      succeeds
- [ ] **Console → API** — Console at `https://console.<DOMAIN>` loads and
      Transactions populate
- [ ] **Loopback ports closed** — from off-box, `nc -vz <vps-ip> 5000` /
      `8080` / `9000` **fail** (only 80/443 open)

## Operations

- [ ] **Reboot persistence** — `sudo reboot`; after reconnect
      `docker compose ps` (`--profile vps`) all `Up`
- [ ] **Logs accessible** — `docker compose logs --tail 20 mediator` shows
      structured pino output
- [ ] **Health checks** — every mediator `docker exec <svc> wget -qO-
      http://localhost:<port>/health` → `{"status":"ok"}`
- [ ] **Backup tested** — [21 §3](21-backup-restore.md) block runs; `pg_restore
      -l` / `mongorestore --dryRun` on the artifacts succeed
- [ ] **Restore validated** — [21 §4](21-backup-restore.md) into a scratch
      environment; known Patient still resolves
- [ ] **Upgrade procedure documented** — team has [22](22-upgrade-redeployment.md)
- [ ] **Rollback procedure documented** — team has
      [23](23-rollback-disaster-recovery.md); `/opt/openhie/.last-deploy`
      recorded

## Project-specific gotchas confirmed understood

- [ ] `docker compose down` is **never** used for routine ops (wipes the
      Keycloak realm)
- [ ] `.env` changes need `up -d --force-recreate`, not `restart`
- [ ] a realm rebuild requires re-running `extract-realm-pubkey.sh` +
      force-recreating `openhim-core`
- [ ] `admin-mediator` needs its **own** `JEMPI_BASE_URL`
- [ ] the JeMPI `dob` index change needs a **Dgraph schema regen**, not a linker
      restart
- [ ] merges ship **without split** — a wrong merge is effectively irreversible
- [ ] `meta.tag` may accumulate two `source-facility` tags on cross-facility
      dedup (cosmetic, known)
- [ ] the admin duplicate-review **UI** and the **CDRS dump script** are **not
      in this repo**
