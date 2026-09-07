# 26 — GUI / Script / Manual Matrix

Which install & operate tasks support which method, and how to verify. Reflects
what actually exists in this repo.

| Operation | Automated script | Manual CLI | GUI | Verification |
|---|---|---|---|---|
| Host prep (packages, Docker, clone, seed `.env`) | **Yes** — `keycloak/deploy-vps.sh` | **Yes** — [07 §1](07-manual-setup.md) | No | `docker compose version`; `/opt/openhie` is a git repo; four `*/.env` exist |
| Start / stop the stack | **Yes** — `docker compose up -d` / `stop` | Same command | No | `docker compose ps` all `Up` |
| Boot persistence | **Yes** — `restart: unless-stopped` + `systemctl enable docker` | Same | No | reboot → `docker compose ps` all `Up` |
| OpenHIM root password change | No | No (login required) | **Yes** — Console first-login / Users | Console → Mediators all green after propagation |
| Propagate OpenHIM password to mediators | Partly — `deploy-vps.sh` seeds blank | **Yes** — `sed` + `up -d --force-recreate` ([07 §3](07-manual-setup.md)) | No | Console → Mediators: 4 green |
| Keycloak realm create | **Yes** — `keycloak/setup.sh` (+ auto `--import-realm`) | **Yes** — `kcadm.sh` ([07 §4a](07-manual-setup.md)) | **Yes** — Admin Console → Create realm | `.../.well-known/openid-configuration` → issuer |
| Demo client + user | **Yes** — `setup.sh` | **Yes** — `kcadm.sh` ([07 §4b](07-manual-setup.md)) | **Yes** — Clients / Users | password-grant token succeeds |
| Realm public key → OpenHIM | **Yes** — `keycloak/extract-realm-pubkey.sh` | **Yes** — `curl \| jq \| fold` ([07 §5](07-manual-setup.md)) | No | `diff` of live key vs PEM is empty; token POST → 201 |
| Facility Organization | **Yes** — `keycloak/create-org.sh` | **Yes** — `curl PUT` ([07 §6a](07-manual-setup.md)) | **Yes** — HAPI Tester → Organization → Create | `?identifier=nhfr\|<code>` → `total` 1 |
| Keycloak `private_key_jwt` client + keypair | **Yes** — `keycloak/create-jwt-client.sh` | **Yes** — `openssl` + `kcadm.sh` ([07 §6b](07-manual-setup.md)) | **Yes** — Clients → Create + Keys tab ([08 §2b](08-gui-setup.md)) | `get-jwt-client-token.sh` returns a JWT |
| Token `sub` → NHFR mapper | **Yes** — in `onboard-hospital.sh` | **Yes** — `kcadm.sh` ([07 §6c](07-manual-setup.md)) | **Yes** — Client scopes → dedicated → Add mapper ([08 §2c](08-gui-setup.md)) | decoded token `sub` == NHFR code |
| OpenHIM Client (JWT `sub` → Client) | **Yes** — `mediator/scripts/create-hip-client.js` | Awkward (salted-token API) | **Yes** — Console → Clients → + Client ([08 §3c](08-gui-setup.md)) | Console → Clients shows ID + role |
| Full hospital onboarding (all of the above) | **Yes** — `keycloak/onboard-hospital.sh <nhfr> "<name>"` | **Yes** — [07 §6](07-manual-setup.md) | Partly ([08 §2, §3, §4](08-gui-setup.md)) | synthetic Patient POST → 201 with `nepal-health-id` + `source-facility` tag |
| System (BFF) clients — admin / portal | **Yes** — `create-admin-client.js` / `create-portal-client.js` | Via the script (Basic-auth hash) | **Yes** — Console → Clients (Basic) | `GET /admin/review/tasks` / portal call authenticates |
| OpenHIM channels | **Yes** — mediator `syncChannels()` on every boot | Not needed | **Yes** — Console → Channels → + Channel | Console → Channels lists all four Enabled |
| `admin_review` database + schema | **Yes** — `admin-mediator` `migrate()` on boot | `psql` DDL ([06 §6.10](06-automated-setup.md)) | No | `\dt` lists `review_tasks` |
| JeMPI connectivity | Partly — `deploy-vps.sh` doesn't set it | **Yes** — edit `JEMPI_BASE_URL` + `up -d --force-recreate` ([05 §9](05-vps-deployment.md)) | No | `curl <base>/countRecords` from host **and** container |
| JeMPI linker rules + `dob` index | No | **Yes** — on the JeMPI host: `use.sh` + linker env + Dgraph schema regen ([11 §8](11-mpi-jempi.md)) | No | `/configuration \| jq .rules.link`; `dob` field indexed |
| Reverse proxy / TLS | **Yes** — `docker compose --profile vps up -d` (Caddy auto-ACME) | Edit `Caddyfile` + `caddy reload` | No (Caddy is config-driven) | `caddy` logs "certificate obtained"; `curl https://openhim.<DOMAIN>/...` no `-k` |
| DNS records | No | No (external DNS provider) | **Yes** — DNS provider console | `dig +short` returns the VPS IP for all four names |
| Firewall | Partly — none set by scripts | **Yes** — `ufw` ([05 §6](05-vps-deployment.md)) | **Yes** — VPS provider security groups | off-box `nc -vz <ip> 5000/8080/9000` fail |
| Backup | No (none shipped) | **Yes** — [21 §3](21-backup-restore.md) | Partly — Keycloak realm export via Admin Console; Mongo/PG via a DB GUI | `pg_restore -l` / `mongorestore --dryRun` succeed |
| Restore | No | **Yes** — [21 §4](21-backup-restore.md) | Partly — same GUIs | known Patient resolves post-restore |
| Upgrade (code) | No | **Yes** — `git pull` + `up -d --build` ([22 §2](22-upgrade-redeployment.md)) | No | smoke tests ([22 §6](22-upgrade-redeployment.md)) |
| Upgrade (images) | No | **Yes** — `docker compose pull` + `up -d` ([22 §3](22-upgrade-redeployment.md)) | No | `docker compose ps` healthy; HAPI migration clean |
| Rollback (code) | No | **Yes** — `git checkout <commit>` + `up -d --build` ([23 §1](23-rollback-disaster-recovery.md)) | No | smoke tests pass on the old version |
| Full reset | No | **Yes** — `docker compose down -v --rmi all` ([23 §5](23-rollback-disaster-recovery.md)) | No | fresh realm + empty DBs; rebuild per [05](05-vps-deployment.md) |
| Duplicate scan / merge | Partly — `SCAN_ON_BOOT` env | **Yes** — `POST /admin/review/scan` + `.../merge` (curl) | **Yes** — `admin_portal` UI (**not in this repo**) | queue populates; merge → `MERGED`, loser retired |
| Verify a Patient's Health ID | No | **Yes** — `GET /fhir/Patient?identifier=...` | **Yes** — HAPI Tester → Patient → Search ([08 §4b](08-gui-setup.md)) | both `nepal-health-id` + `jempi-golden-uid` present |
