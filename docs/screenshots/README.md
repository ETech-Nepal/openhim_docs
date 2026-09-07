# Screenshots — capture index

The coding environment cannot capture external GUIs (VPS provider consoles, DNS
managers, browsers). Each placeholder below says **what to capture, how to get
there, what must be visible, and the caption**. Save each as
`docs/screenshots/<slug>.png` and reference it from the doc noted.

**Never capture:** real patient names/identifiers, real HID values tied to a real
person, tokens, API keys, DB passwords, private keys, production secrets. Use
synthetic data only (`Demo Patient`, `PAT-DEMO-000001`, `HID-DEMO-000001`).

| Slug | Doc | Screen | Navigate to | Must be visible | Highlight | Caption |
|---|---|---|---|---|---|---|
| `openhim-console-login` | 08 §0 | OpenHIM Console login | `http://<host>:9000` | email + password fields, "OpenHIM Console" branding | email `root@openhim.org` | OpenHIM Console first login |
| `openhim-cert-warning` | 08 §1 | Browser TLS warning | `https://<host>:8080/heartbeat` | "Your connection is not private" + Advanced link | the Advanced/Proceed link | Trust the OpenHIM Core self-signed cert before using the Console |
| `keycloak-create-realm` | 08 §2a | Keycloak "Create realm" | Admin Console → realm dropdown → Create realm | Realm name field | value `openhie` | Create the openhie realm |
| `keycloak-hardcoded-claim-mapper` | 08 §2c | Hardcoded claim mapper form | Client → Client scopes → `<id>-dedicated` → Add mapper → Hardcoded claim | Token Claim Name, Claim value, Add to access token toggle | `sub` / `3130400221` / ON | Lock the token subject to the facility's NHFR code |
| `openhim-mediators-tab` | 08 §3b | OpenHIM Console → Mediators | Console → Mediators | all four mediators + green heartbeat indicators | the heartbeat column | All mediators registered and heartbeating |
| `openhim-add-client` | 08 §3c | OpenHIM Console → Add Client | Console → Clients → + Client | Client ID, Roles, Authentication | Client ID `3130400221`, role `np-fhir-clients` added, no password | Register a hospital as an OpenHIM Client (JWT sub → Client ID) |
| `openhim-transaction-orchestrations` | 08 §3d | Transaction detail | Console → Transactions → a Patient POST → Orchestrations | the ordered orchestration list | `JeMPI register` → `HAPI read Patient by Health ID` → `PUT HAPI Patient` | The orchestration trail is the live flow diagram |
| `hapi-tester-patient-identifiers` | 08 §4b | HAPI Tester Patient read | `http://<host>:8081/` → Patient → Search by `nepal-health-id` | `identifier[]` + `meta.tag` | `nepal-health-id` + `jempi-golden-uid`; `source-facility` tag | Generated Health ID + JeMPI golden UID on a persisted Patient (synthetic) |
| `vps-provider-firewall` | 08 §5 | VPS provider firewall / security group | cloud console → networking → firewall | inbound rules list | rows for 22 (restricted), 80, 443 only | Only SSH, HTTP and HTTPS inbound for the `vps` profile |
| `dns-a-records` | 08 §5 / 17 §4 | DNS A-record editor | DNS provider → the zone → records | four A records | `keycloak`, `openhim`, `api`, `console` → VPS IP | Four A records must resolve before the first `--profile vps up` |
| `caddy-cert-issuance` | 08 §5 / 17 | Terminal — Caddy logs | `docker compose logs -f caddy` | log lines | "certificate obtained successfully" once per subdomain | Caddy obtains Let's Encrypt certs on first boot |
| `keycloak-jwks` | keycloak/ | Keycloak realm keys / JWKS | Admin Console → Realm settings → Keys, or `.../protocol/openid-connect/certs` | RS256 signing key row / JWKS JSON | the active RS256 key | The realm RS256 key OpenHIM verifies tokens against (also in `keycloak/jwks-public-key.png`) |

Existing image assets already in the repo (not screenshots to re-take):
`keycloak/jwks-public-key.png`, `openhie-auth-setup.pdf`,
`keycloak/openhie-auth-setup.pdf`, `keycloak/openhie-auth-setup-windows.pdf`,
`openhie-auth-setup-windows.pdf`.
