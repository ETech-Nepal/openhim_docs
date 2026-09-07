# 06 — Automated Setup (scripts)

Every setup script in the repo, with its exact behaviour. For each operation the
**manual** equivalent is [07 — Manual setup](07-manual-setup.md) and the **GUI**
equivalent (where one exists) is [08 — GUI setup](08-gui-setup.md).

Idempotency, destructive actions and recovery are called out per script.

---

## 6.1 `keycloak/deploy-vps.sh`

| Field | Value |
|---|---|
| Path | `keycloak/deploy-vps.sh` |
| Purpose | Bootstrap a fresh VPS: install prerequisites, clone the repo, seed `.env` files, write the root `.env`, then **stop and print** the remaining manual steps |
| Solves | The "nothing is installed" gap before `docker compose up` |
| Prereqs | `sudo` access; Debian/Ubuntu (`apt-get`); internet |
| Permissions | Runs `sudo apt-get`, `sudo systemctl`, `sudo usermod`, `sudo mkdir/chown` |
| Required input | Exactly one of `VPS_IP=<ip>` (test profile) or `DOMAIN=<zone>` (HTTPS profile) as an env var |
| Overrides | `REPO_URL` (default `https://github.com/ETech-Nepal/openhim.git`), `BRANCH` (default `main`), `DEST` (default `/opt/openhie`) |
| Files created | `$DEST` (clone); `<svc>/.env` from `.env.example` for the four mediators (only if absent); `openhim-config/realm-public.pem` placeholder; `$DEST/.env` with `DOMAIN=` **or** `VPS_IP=`/`KEYCLOAK_PUBLIC_URL=`/`KEYCLOAK_ISSUER=` lines (only if not already present) |
| Files modified | none in place — only appends missing lines to `$DEST/.env` |
| Packages installed | Any missing of: `docker.io`, `docker-compose-v2`, `git`, `jq`, `curl`, `openssl`, `wireguard` |
| Services | `systemctl enable --now docker`; adds `$USER` to the `docker` group |
| DB / network / firewall | none — it does not touch iptables/ufw and does not start compose |
| Commands run internally | `apt-get update/install`, `systemctl enable --now docker`, `usermod -aG docker`, `git clone` / `git pull --ff-only`, `cp`, `mkdir`, `touch`, `grep`, `echo >>` |
| Expected output | Install log (or "Prerequisites present"), clone/update log, `made/keep <svc>/.env` lines, then a boxed "Edit these, THEN start" (domain) or "Raw-IP test profile" (ip) block |
| How to run | Copy just this file to the VPS (or `curl` it), then: `DOMAIN=hie.example.org ./deploy-vps.sh` or `VPS_IP=203.0.113.10 ./deploy-vps.sh` |
| Verify success | `$DEST` exists and is a git repo; `docker compose version` works; `$DEST/.env` has the expected line(s); four `<svc>/.env` files exist |
| Common failures | Both `DOMAIN` and `VPS_IP` set → exits 2; neither set → exits 2; `apt-get` lock held → wait/retry; group change not effective until re-login (the script warns) |
| Recovery | Re-run — it is designed to be re-runnable; `git pull --ff-only` fails loudly if the working tree diverged (resolve by hand) |
| Safe to re-run | **Yes.** |
| Destructive | **No.** It never deletes anything and never overwrites an existing `<svc>/.env`. |
| Security notes | Adds `$USER` to `docker` (root-equivalent) — expected for a deploy user. Writes issuer URLs to `$DEST/.env` in clear (not secret). Leaves `OPENHIM_PASSWORD` blank; you fill it in doc 05 §12. |

### Method A (automated)

```bash
scp keycloak/deploy-vps.sh deploy@<vps-ip>:~
ssh deploy@<vps-ip>
DOMAIN=hie.example.org ./deploy-vps.sh          # or VPS_IP=203.0.113.10 ./deploy-vps.sh
cd /opt/openhie
# then follow the printed steps (== doc 05 §11 onward)
```

### Method B (manual)

Doc 05 §3, §7, §8 done by hand: `apt-get install`, Docker install, `git clone`,
`cp */.env.example */.env`, `touch openhim-config/realm-public.pem`, create the
root `.env`.

---

## 6.2 `keycloak/setup.sh` (and `setup.ps1`)

| Field | Value |
|---|---|
| Path | `keycloak/setup.sh` |
| Purpose | Idempotently create the `openhie` realm + `demo-client` (public, direct-access-grant) + user `demo`/`demo123` for password-grant demo tokens |
| Solves | Bootstrapping Keycloak when the auto-import (`--import-realm` from `realm-export.json`) did not run or you want the demo user re-provisioned |
| Prereqs | `docker compose up -d keycloak` done; `curl`; container name `keycloak` |
| Env / args | none. Talks to Keycloak on `http://localhost:8083` (kcadm inside the container uses `http://localhost:8080`) |
| Files | none written to disk |
| Services | Creates realm, client, user via `kcadm.sh` inside the `keycloak` container |
| Commands run | `kcadm.sh config credentials` (master, `admin`/`admin`), `get/create realms`, `get/create clients`, `get/create users`, `set-password`, `update users/<id>` (sets `email`, `firstName`, `lastName`, `emailVerified=true`, `requiredActions=[]`) |
| Expected output | `== Realm: openhie ==` / `already exists`, then `Done. Demo user sub (register this as the OpenHIM clientID): <uuid>` and a token curl snippet |
| Verify | `curl -fsS http://localhost:8083/realms/openhie/.well-known/openid-configuration \| jq .issuer` returns `http://localhost:8083/realms/openhie` |
| Common failures | `Waiting for Keycloak` never ends → keycloak container not up / not on 8083; `Account is not fully set up` on a later token grant → the `update users` step did not run (re-run) |
| Recovery | Re-run; every step is create-if-absent |
| Safe to re-run | **Yes.** |
| Destructive | **No** — but note it always calls `set-password` for `demo` (resets it to `demo123`) |
| Security | Uses the bootstrap admin `admin`/`admin`. Change `KC_BOOTSTRAP_ADMIN_PASSWORD` for anything but local dev (`keycloak/README.md`). |

**GUI equivalent:** [08 §2](08-gui-setup.md) (Keycloak Admin Console → Create
realm; Clients → Create; Users → Add user).

---

## 6.3 `keycloak/extract-realm-pubkey.sh` (and `.ps1`)

| Field | Value |
|---|---|
| Path | `keycloak/extract-realm-pubkey.sh` |
| Purpose | Write `openhim-config/realm-public.pem` = the running realm's RS256 public key, PEM-wrapped |
| Solves | OpenHIM verifies JWTs against this file at boot (not a live Keycloak call). It must be refreshed whenever the realm's keypair changes (realm rebuild). |
| Prereqs | Keycloak up on `:8083`; `curl`, `jq`, `fold` |
| Args | `$1` = realm name (default `openhie`) |
| Files created | `openhim-config/realm-public.pem` (**overwrites**) |
| Commands run | `curl -fsS http://localhost:8083/realms/<realm>` → `jq -r .public_key`; wrap in `-----BEGIN/END PUBLIC KEY-----` with `fold -w64` |
| Expected output | `Wrote openhim-config/realm-public.pem for realm openhie` + the two follow-up commands |
| Verify | `openssl pkey -pubin -in openhim-config/realm-public.pem -noout` exits 0 |
| After running | `docker compose up -d --force-recreate openhim-core` then `docker compose restart mediator admin-mediator patient-portal-mediator fhir-intake-mediator` |
| Common failures | `realm-public.pem` is a **directory** (Docker created the mount target before the file existed) → `docker compose stop openhim-core; rm -rf openhim-config/realm-public.pem; ./keycloak/extract-realm-pubkey.sh; docker compose up -d --force-recreate openhim-core` (`SETUP-WINDOWS.md` §6) |
| Safe to re-run | **Yes** (idempotent overwrite) |
| Destructive | Overwrites the PEM — that is the intent. Not otherwise destructive. |

**Manual equivalent:** [07 §5](07-manual-setup.md).

---

## 6.4 `keycloak/create-org.sh` (and `.ps1`)

| Field | Value |
|---|---|
| Path | `keycloak/create-org.sh <nhfr-id> "<facility name>"` |
| Purpose | Conditional-update a HAPI `Organization` keyed on `identifier=http://mohp.gov.np/fhir/NamingSystem/nhfr\|<nhfr-id>` |
| Solves | One `Organization` per NHFR code (HAPI 412s if two match); `Organization.id` stays a server UUID |
| Prereqs | HAPI reachable (`FHIR_BASE_URL`, default `http://localhost:8081/fhir`); `curl`, `jq` |
| Env | `FHIR_BASE_URL`, `ACCESS_TOKEN` (optional — set both to go through OpenHIM) |
| Commands run | `curl -X PUT "${FHIR}/Organization?identifier=<sys>\|<nhfr>"` with an Organization body (`active:true`, `identifier[].type.coding = FI`, `name`) |
| Expected output | The created/updated `Organization` JSON (`jq .`) |
| Verify | `curl "$FHIR/Organization?identifier=<sys>\|<nhfr>" \| jq '.entry\|length'` == 1 |
| Common failures | `412` → two Organizations already carry that NHFR identifier (clean up by hand); HAPI not reachable → check `docker compose ps fhir` |
| Safe to re-run | **Yes** (conditional update). |
| Destructive | Replaces the matched Organization's content with the script's body — so custom fields you added by hand are lost on re-run. |

Also invoked internally by `onboard-hospital.sh` step 1/5.

**GUI equivalent:** HAPI Tester UI ([08 §4](08-gui-setup.md)).

---

## 6.5 `keycloak/create-jwt-client.sh` (and `.ps1`)

| Field | Value |
|---|---|
| Path | `keycloak/create-jwt-client.sh <client-id>` |
| Purpose | Generate an RSA-2048 keypair and create/update a Keycloak `private_key_jwt` (client-jwt) client with the public key registered |
| Prereqs | Keycloak up; `openssl`, `base64`; container `keycloak` |
| Files created | `keycloak/keys/<client-id>.key.pem`, `keycloak/keys/<client-id>.pub.pem` (**reused** if the private key already exists) |
| Commands run | `openssl genrsa 2048`, `openssl rsa -pubout` (PEM + DER→base64), `kcadm.sh config credentials`, `get/create clients` with `clientAuthenticatorType=client-jwt`, `attributes."jwt.credential.public.key"`, `token.endpoint.auth.signing.alg=RS256`, `use.jwks.url=false`; reads back `service-account-user` id |
| Expected output | Private-key path + `Service-account sub (register as OpenHIM clientID): <uuid>` + the `create-hip-client.js` and `get-jwt-client-token.sh` follow-ups |
| Verify | `./keycloak/get-jwt-client-token.sh <client-id>` returns a non-empty JWT |
| Safe to re-run | **Yes** — reuses the keypair and re-uploads the public-key attribute |
| Destructive | **No** (keypair is reused, not regenerated) |
| Security | The private key is left on disk in `keycloak/keys/` (gitignored). Hand it off and delete your copy. |

---

## 6.6 `keycloak/onboard-hospital.sh` (and `.ps1`)

| Field | Value |
|---|---|
| Path | `keycloak/onboard-hospital.sh <nhfr-id> ["Facility Name"]` |
| Purpose | One command to fully onboard a hospital: Organization + keypair + Keycloak client + `sub`→NHFR protocol mapper + OpenHIM Client, then verify the token `sub` |
| Prereqs | Containers up (doc 05 §11); OpenHIM root password propagated (§12); realm key extracted (§14); `python3` (reads the JWT `sub`) |
| Steps (internal) | 1/5 `create-org.sh`; 2/5 `create-jwt-client.sh`; 3/5 delete any old `sub-as-nhfr` mapper, create `oidc-hardcoded-claim-mapper` forcing `claim.name=sub`, `claim.value=<nhfr>`, access-token-only; 4/5 `get-jwt-client-token.sh` → decode `sub`, **fail if != nhfr**; 5/5 `docker exec ... mediator node scripts/create-hip-client.js` with `HIP_CLIENT_SUB=<nhfr>` |
| Files created | `keycloak/keys/<nhfr>.key.pem` (+ `.pub.pem`) |
| Services touched | HAPI (Organization), Keycloak (client + mapper), OpenHIM (Client via the API) |
| Expected output | `== 1/5 ==` … `== 5/5 ==`, `token sub = <nhfr>`, `✓ created/updated OpenHIM client '<nhfr>'`, then a summary box with the private-key path |
| Verify | `TOKEN=$(./keycloak/get-jwt-client-token.sh <nhfr>)`; a Patient POST to `:5000/fhir/Patient` returns 201 with `nepal-health-id` |
| Common failures | Fails at **4/5** "token sub is '<uuid>', expected '<nhfr>'" → Keycloak rejected the `sub` override. Fallback: leave the OpenHIM clientID as the Keycloak UUID and add `FACILITY_REGISTRY_JSON={"<uuid>":"<nhfr>"}` to `mediator/.env` + `docker compose up -d --force-recreate mediator` (`keycloak/SETUP.md` §6) |
| Recovery | Re-run — every internal step is idempotent |
| Safe to re-run | **Yes.** |
| Destructive | Re-runs `create-org.sh` (see 6.4 note) and re-`set-password` is not involved; deletes and recreates only the one protocol mapper it owns |
| Security | Produces a long-lived RSA private key on disk. Distribute securely, delete local copy. The OpenHIM Client it creates has **no password** — JWT-only. |

**Manual equivalent:** [07 §6](07-manual-setup.md). **GUI (partial):**
[08 §2, §4](08-gui-setup.md).

---

## 6.7 `keycloak/get-jwt-client-token.sh` (and `.ps1`)

| Field | Value |
|---|---|
| Path | `keycloak/get-jwt-client-token.sh <client-id>` |
| Purpose | Build a `client_assertion` JWT signed with `keycloak/keys/<client-id>.key.pem`, do the `client_credentials` grant, print the access token |
| Prereqs | `keycloak/keys/<client-id>.key.pem` exists (from `create-jwt-client.sh` / `onboard-hospital.sh`); `openssl`, `curl`, `jq` |
| Env | `KEYCLOAK_URL` (default `http://localhost:8083`) — set to the public Keycloak host on a VPS from an external machine |
| Output | The raw access token on stdout (or `null` on failure — inspect with the JSON error) |
| Verify | `echo "$TOKEN" \| cut -c1-20` non-empty; decode with `jwt_sub` / jwt.io — `sub` == the NHFR code, `iss` == `KEYCLOAK_ISSUER` |
| Safe to re-run | **Yes** — read-only, mints a fresh 60 s-lifetime assertion each call |
| Destructive | **No.** |

Also: `keycloak/token-server.mjs` — a local HTTP helper on `:4099`; `GET
/token/<client-id>` returns the full token JSON. Run `node keycloak/token-server.mjs`.
Same key material, no CLI signing in Postman.

---

## 6.8 `mediator/scripts/create-hip-client.js`

| Field | Value |
|---|---|
| Path | `mediator/scripts/create-hip-client.js` |
| Purpose | Idempotently create/update an OpenHIM **Client** whose `clientID` = the Keycloak token `sub`, with role `OPENHIM_CHANNEL_ROLE` (default `np-fhir-clients`), no password |
| Run as | `docker exec -e HIP_CLIENT_SUB=<sub> -e HIP_CLIENT_NAME="<name>" mediator node scripts/create-hip-client.js` |
| Prereqs | `mediator/.env` has correct `OPENHIM_API_URL` + `OPENHIM_PASSWORD` |
| Commands | OpenHIM API `GET /clients`, then `POST` or `PUT /clients/<id>` |
| Output | `✓ created` / `✓ updated OpenHIM client '<sub>' (role: np-fhir-clients)` |
| Verify | OpenHIM Console → **Clients** shows a Client with that ID and role |
| Safe to re-run | **Yes.** |
| Destructive | Overwrites the Client's `name`/`roles` on update. |

Analogous scripts for the two **system** (BFF) clients, which authenticate with
Basic auth (`passwordAlgorithm: 'bcrypt'`, `passwordHash` = `bcrypt.hashSync(pw, 10)`)
rather than JWT:

| Script | Run as | Client ID (default) | Role | Password env |
|---|---|---|---|---|
| `admin-mediator/scripts/create-admin-client.js` | `docker exec -e ADMIN_CLIENT_PASSWORD=<pw> admin-mediator node scripts/create-admin-client.js` | `admin-portal` (`ADMIN_CLIENT_ID`) | `np-admin-clients` (`OPENHIM_CHANNEL_ROLE`) | `ADMIN_CLIENT_PASSWORD` (must equal the BFF's `OPENHIM_CLIENT_PASSWORD`) |
| `patient-portal-mediator/scripts/create-portal-client.js` | `docker exec -e PORTAL_CLIENT_PASSWORD=<pw> patient-portal-mediator node scripts/create-portal-client.js` | `patient-portal` (`PORTAL_CLIENT_ID`) | `patient-portal-clients` (`OPENHIM_PORTAL_CHANNEL_ROLE`) | `PORTAL_CLIENT_PASSWORD` |

Both are idempotent (`GET /clients` then `POST`/`PUT`). For a Keycloak (prod)
path the portal client's `clientID` is set to the BFF token's `sub` and the
password fields dropped (comment in `create-portal-client.js`).

---

## 6.9 Mediator channel auto-registration (not a script — startup behaviour)

Each mediator's `src/openhim.js` calls `registerMediator()` then `syncChannels()`
on boot: it **upserts** its channel(s) via the OpenHIM API on **every** start,
because OpenHIM only materialises `defaultChannelConfig` on the first
registration of a URN. So there is no manual "add the channel" step (unlike
`README.md` §2, which predates `syncChannels`).

| Mediator | Channel | URL pattern | Methods | Role |
|---|---|---|---|---|
| mediator | `NP FHIR Orchestrator` | `^/fhir(/.*)?$` | GET POST PUT DELETE | `np-fhir-clients` |
| fhir-intake-mediator | `NP FHIR Intake` | `^/ingest/?$` | POST | `np-fhir-intake-clients` |
| admin-mediator | `NP Patient Admin Review` | `^/admin/.*$` | GET POST | `np-admin-clients` |
| patient-portal-mediator | `NP Patient Portal` | `^/patient-portal/.*$` | GET | `patient-portal-clients` |

Verify: OpenHIM Console → **Channels** lists all four; **Mediators** shows all
heartbeating.

---

## 6.10 `admin-mediator` database bootstrap (startup behaviour)

`admin-mediator/src/db/pool.js` `migrate()` runs before the server starts: it
connects to the `postgres` database on `hapi-db`, `CREATE DATABASE admin_review`
if absent, then applies the `review_tasks` `CREATE TABLE IF NOT EXISTS` +
indexes. No manual DB step. Verify:
`docker exec hapi-db psql -U admin -d admin_review -c '\dt'` lists `review_tasks`.
