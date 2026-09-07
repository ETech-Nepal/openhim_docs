# 08 — GUI Setup

Operations that can be done through a web UI instead of the CLI. Three GUIs are
involved:

| GUI | URL (local) | URL (VPS domain) | Credentials |
|---|---|---|---|
| OpenHIM Console | `http://<host>:9000` | `https://console.<DOMAIN>` | `root@openhim.org` / `openhim-password` (first run) |
| Keycloak Admin Console | `http://<host>:8083` | `https://keycloak.<DOMAIN>` | `admin` / `admin` (`KC_BOOTSTRAP_ADMIN_*`) |
| HAPI FHIR Tester UI | `http://<host>:8081/` | not exposed via Caddy | none (unauthenticated) |

> **Screenshot Required: OpenHIM Console login screen** — navigate to
> `http://<host>:9000`; capture the login form with the email field showing
> `root@openhim.org`; caption "OpenHIM Console first login".

---

## 1. Accept the OpenHIM self-signed certificate

The Console's browser calls fail silently until the Core API cert is trusted.

1. Open `https://<host>:8080/heartbeat` (or `https://api.<DOMAIN>/heartbeat`).
2. Click through the browser warning (**Advanced → Continue / Proceed**).
3. You should see a small JSON `{"master":...}` heartbeat body.

> **Screenshot Required: browser certificate warning for `:8080/heartbeat`** —
> show the "Your connection is not private" page and the Advanced link; caption
> "Trust the OpenHIM Core self-signed cert before using the Console".

---

## 2. Keycloak: realm, client, mapper (GUI equivalent of `setup.sh` / parts of `onboard-hospital.sh`)

### 2a. Create the realm

1. Admin Console → top-left realm dropdown → **Create realm**.
2. **Realm name:** `openhie`. **Enabled:** on. **Create**.

> **Screenshot Required: Keycloak "Create realm" dialog** — field `Realm name` =
> `openhie`; caption "Create the openhie realm".

### 2b. Create a hospital client (private_key_jwt)

1. Realm `openhie` → **Clients** → **Create client**.
2. **Client type:** OpenID Connect. **Client ID:** the NHFR code, e.g.
   `3130400221`. **Next**.
3. **Client authentication:** ON. **Authentication flow:** enable **Service
   account roles**, disable **Standard flow**. **Next → Save**.
4. **Credentials** tab → **Client Authenticator:** *Signed Jwt*. Set **Signing
   algorithm** = `RS256`.
5. **Keys** tab → **Use JWKS URL:** OFF → **Import Key** → paste the public key
   from `keycloak/keys/<nhfr>.pub.pem` (generated with `openssl genrsa` +
   `openssl rsa -pubout`, see [07 §6b](07-manual-setup.md)).

### 2c. Force the token `sub` to the NHFR code

1. Client → **Client scopes** → `<client-id>-dedicated` → **Add mapper → By
   configuration → Hardcoded claim**.
2. **Name:** `sub-as-nhfr`. **Token Claim Name:** `sub`. **Claim value:** the
   NHFR code. **Claim JSON Type:** String. **Add to access token:** ON. **Add to
   ID token / userinfo:** OFF. **Save**.

> **Screenshot Required: Keycloak "Hardcoded claim" mapper form** — Token Claim
> Name `sub`, Claim value `3130400221`, Add to access token ON; caption "Lock the
> token subject to the facility's NHFR code".

### 2d. Demo user (optional)

**Users → Add user** → username `demo`, email `demo@example.com`, first/last
name set, **Email verified** ON, **Required user actions** empty → **Create** →
**Credentials → Set password** `demo123`, **Temporary** OFF.

---

## 3. OpenHIM Console

### 3a. Change the root password (GUI equivalent of `SETUP.md` §2b)

1. Log in `root@openhim.org` / `openhim-password`.
2. You are prompted to set a new password on first login (or **Users** → your
   user → **Edit** → set password). Record it, then propagate it to the four
   mediator `.env` files ([07 §3](07-manual-setup.md)).

### 3b. Confirm mediators & channels (GUI equivalent of `syncChannels()`)

1. **Mediators** tab → all of `NP FHIR MPI Orchestrator`, `NP FHIR Intake
   Mediator`, `NP Patient Admin Review Mediator`, `NP Patient Portal Mediator`
   show green / heartbeating.
2. **Channels** tab → `NP FHIR Orchestrator` (`^/fhir(/.*)?$`), `NP FHIR Intake`
   (`^/ingest/?$`), `NP Patient Admin Review` (`^/admin/.*$`), `NP Patient
   Portal` (`^/patient-portal/.*$`) all present and **Enabled**.

> **Screenshot Required: OpenHIM Console Mediators tab** — all four mediators
> listed with a green heartbeat indicator; caption "All mediators registered and
> heartbeating".

### 3c. Create a Client (GUI equivalent of `create-hip-client.js`)

1. **Clients** → **+ Client**.
2. **Client ID:** the token `sub` (the NHFR code for a hospital;
   `admin-portal` / `patient-portal` for a BFF).
3. **Client Name:** free text.
4. **Roles:** add the matching role — `np-fhir-clients` (hospital / intake),
   `np-admin-clients` (admin BFF), `patient-portal-clients` (portal BFF).
5. **Authentication:**
   - Hospital (JWT): no password — OpenHIM maps the JWT `sub` to this Client ID.
   - BFF (Basic): choose **Basic** and set the password (must match the BFF's
     `OPENHIM_CLIENT_PASSWORD`).
6. **Save**.

> **Screenshot Required: OpenHIM Console "Add Client" form** — Client ID
> `3130400221`, role `np-fhir-clients` added, no password; caption "Register a
> hospital as an OpenHIM Client (JWT sub → Client ID)".

### 3d. Inspect a transaction / orchestration trail

1. **Transactions** tab → click a row.
2. **Orchestrations** panel lists each downstream call in order — for a Patient
   write: `JeMPI register` → `HAPI read Patient by Health ID` → `PUT HAPI
   Patient` (`DEMO.md` §6).

> **Screenshot Required: OpenHIM Console transaction detail with orchestrations**
> — a Patient POST expanded, showing the three orchestration steps; caption "The
> orchestration trail is the live flow diagram".

### 3e. Edit a channel's allowed roles

**Channels** → the channel → **Edit** → **Access Control** → add/remove roles in
**Allowed roles and clients** → **Save**. (Only needed if you change the role
model; the mediator re-asserts its own `allow` list on every boot.)

---

## 4. HAPI FHIR Tester UI

`http://<host>:8081/` → **Local Tester**.

### 4a. Create / find an Organization (GUI equivalent of `create-org.sh`)

1. **Server Home** → resource **Organization** → **Search**.
2. Add search param `identifier` =
   `http://mohp.gov.np/fhir/NamingSystem/nhfr|3130400221` → **Search**.
3. To create: **Create** → paste the Organization JSON from
   [07 §6a](07-manual-setup.md) → **Create/Update**.

### 4b. Verify a Patient's Health ID (demo-proof)

1. Resource **Patient** → **Search** → `identifier` =
   `http://mohp.gov.np/fhir/NamingSystem/nepal-health-id|<id>` (or search by
   `http://mohp.gov.np/fhir/NamingSystem/bima-insurance-number|<imis>`).
2. Open the result: confirm it carries **both** `nepal-health-id` and
   `jempi-golden-uid` identifiers and a `meta.tag` `source-facility`.
3. Follow the linked **Encounter** search (`subject=Patient/<id>`).

> **Screenshot Required: HAPI Tester Patient read showing both identifiers** —
> the `identifier` array with `nepal-health-id` and `jempi-golden-uid`, and
> `meta.tag` `source-facility`; caption "Generated Health ID + JeMPI golden UID
> on a persisted Patient". Use synthetic data only (e.g. Demo Patient).

> ⚠️ The Tester UI is **unauthenticated read/write** on the FHIR store and is
> only bound to `127.0.0.1` in compose. Do not expose `8081`.

---

## 5. Provider / VPS GUIs (external — placeholders)

> **Screenshot Required: VPS provider firewall rules** — the cloud console's
> security-group / firewall page showing inbound rules for `22` (restricted),
> `80`, `443` only; caption "Only SSH, HTTP and HTTPS inbound for the `vps`
> profile".

> **Screenshot Required: DNS A-record management** — the DNS provider's record
> editor with four A records (`keycloak`, `openhim`, `api`, `console`) pointing
> at the VPS IP; caption "Four A records must resolve before the first
> `--profile vps up`".

> **Screenshot Required: certificate issuance in Caddy logs** — terminal output
> of `docker compose logs -f caddy` showing "certificate obtained successfully"
> once per subdomain; caption "Caddy obtains Let's Encrypt certs on first boot".
