# 17 — Reverse Proxy, Domain, DNS, SSL

**There is no nginx in this project.** The reverse proxy is **Caddy 2**
(`caddy:2-alpine`), used **only on a VPS**, behind Compose profiles. Local runs
talk to host ports directly.

Source: `docker-compose.yml` (`caddy`, `caddy-ip` services), `Caddyfile`,
`Caddyfile.ip`, `SETUP-WINDOWS.md` §10, `keycloak/SETUP.md` §9.

---

## 1. Which proxy runs when

| `docker compose` invocation | Proxy | Front door |
|---|---|---|
| `up -d` (no profile) | none | direct host ports (`9000`, `8080`, `5000`, `8083`, `8081`) |
| `--profile vps up -d` | `caddy` | `:80` + `:443`, HTTPS on 4 subdomains of `$DOMAIN` |
| `--profile vps-ip up -d` | `caddy-ip` | `:80` HTTP, **Keycloak only** |

Run **one** profile — both Caddy services bind `:80`.

---

## 2. `Caddyfile` (profile `vps`)

```
keycloak.{$DOMAIN}  { reverse_proxy keycloak:8080 }
openhim.{$DOMAIN}   { reverse_proxy openhim-core:5001 }          # client tx: /fhir, /ingest (plain HTTP inside)
api.{$DOMAIN}       { reverse_proxy https://openhim-core:8080 { transport http { tls_insecure_skip_verify } } }
console.{$DOMAIN}   { reverse_proxy openhim-console:80 }
```

- `$DOMAIN` comes from the **root `.env`** (`docker compose` substitutes it and
  the `caddy` service passes it through as the `DOMAIN` env var).
- Caddy obtains and renews Let's Encrypt certificates **automatically** on boot
  (HTTP-01). Certs persist in the `caddy-data` volume.
- `openhim.<DOMAIN>` fronts port **5001** — the plain-HTTP transaction port —
  so Caddy is what gives clients a real cert; they no longer need `-k`.
- `api.<DOMAIN>` proxies to OpenHIM's self-signed `:8080` with
  `tls_insecure_skip_verify` (the self-signed cert is only inside the Docker
  network).

## 3. `Caddyfile.ip` (profile `vps-ip`, test only)

```
http://{$VPS_IP} { reverse_proxy keycloak:8080 }
```

Plain HTTP. `VPS_IP` from the root `.env`. Only Keycloak is fronted; OpenHIM
keeps its direct `:5000` (self-signed). Use on a trusted network / WireGuard
only; move to the `vps` profile before anything real.

---

## 4. DNS records (domain mode)

Create **four A records**, all pointing at the VPS public IP, and let them
resolve **before** the first `--profile vps up` (Caddy fails ACME on an
unresolved name and Let's Encrypt rate-limits repeats):

| Host | Purpose |
|---|---|
| `keycloak.<DOMAIN>` | token endpoint + admin console |
| `openhim.<DOMAIN>` | client transaction traffic (`/fhir`, `/ingest`) |
| `api.<DOMAIN>` | OpenHIM Core API (used by the Console from the browser) |
| `console.<DOMAIN>` | OpenHIM Console UI |

Verify: `dig +short keycloak.<DOMAIN> openhim.<DOMAIN> api.<DOMAIN> console.<DOMAIN>`
→ all return the VPS IP.

> **Screenshot Required: DNS provider A-record editor** — the four records with
> name/type/value; caption "All four subdomains must resolve before Caddy's first
> boot".

---

## 5. TLS / HTTPS

| Aspect | Behaviour |
|---|---|
| Certificate authority | Let's Encrypt (ACME HTTP-01), automatic via Caddy |
| Renewal | automatic (Caddy), no cron needed |
| Storage | `caddy-data` volume — survives `stop`/`start` and recreation; lost only to `docker compose down -v` |
| HTTPS enforcement | Caddy redirects `:80` → `:443` for every configured site by default |
| Internal hops | Caddy → `openhim-core:5001` (HTTP), Caddy → `openhim-core:8080` (self-signed HTTPS, verify skipped), Caddy → `keycloak:8080` (HTTP), Caddy → `openhim-console:80` (HTTP) — all on the private Docker network |
| Keycloak proxy awareness | `KC_PROXY_HEADERS: xforwarded` + `KC_HOSTNAME=$KEYCLOAK_PUBLIC_URL` so tokens carry the public `https://` issuer |

**Issuer consistency (critical):** `KEYCLOAK_PUBLIC_URL` (→ `KC_HOSTNAME`, the
token `iss`) and `KEYCLOAK_ISSUER` (→ OpenHIM `authentication_jwt_issuer`) must
be identical apart from `/realms/openhie`. Any mismatch → every transaction
`401`.

---

## 6. Console → API address (domain mode)

The Console is a browser app; it calls the Core API **from the user's browser**,
so it must be told the public API host. Set on the live `openhim-console`
service (shape from the commented block in `docker-compose.yml`):

```yaml
    environment:
      OPENHIM_CONSOLE_PROTOCOL: "https"
      OPENHIM_CORE_MEDIATOR_HOSTNAME: "api.<DOMAIN>"
      OPENHIM_MEDIATOR_API_PORT: "443"
```

```bash
docker compose --profile vps up -d --force-recreate openhim-console
```

Left at defaults, the Console loads but every API call fails (looks like a login
problem).

---

## 7. Upload limits / timeouts / WebSockets

- No explicit body-size or timeout directives are set in `Caddyfile` — Caddy 2
  defaults apply (no hard request-body cap by default; the mediators cap JSON at
  `50mb` in `express.json`). **Requires confirmation** if very large
  DocumentReference payloads are expected — add
  `request_body { max_size ... }` if so.
- No WebSocket routes — the stack is request/response only.

---

## 8. Config test & reload

```bash
docker exec caddy caddy validate --config /etc/caddy/Caddyfile
docker exec caddy caddy reload --config /etc/caddy/Caddyfile     # zero-downtime reload
docker compose --profile vps logs -f caddy                        # watch cert issuance / errors
```

Editing `Caddyfile` on the host + `docker exec caddy caddy reload ...` applies
changes without recreating the container.

---

## 9. Firewall alongside the proxy

`vps` mode: open only `22` (restricted), `80`, `443`. Compose still publishes
`5000/8080/9000` on all interfaces and Caddy does **not** remove them — the host
firewall (`ufw`) is the only thing keeping them off the internet
(`SETUP-WINDOWS.md` §10g). See [05 §6](05-vps-deployment.md).

---

## 10. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `caddy` missing from `docker compose ps` | `--profile vps` omitted |
| Caddy logs `obtain certificate` / ACME failure | name does not resolve to this host yet, or `:80` blocked — fix DNS + firewall |
| Caddy container exits immediately | `DOMAIN` (or `VPS_IP`) unset in the **root** `.env` |
| `address already in use` on `:80` | both `vps` and `vps-ip` started — run one |
| Console loads but every action fails | Console still pointed at the default API host — set the env in §6 |
| Client still gets a cert warning on `openhim.<DOMAIN>` | using `:5000` (self-signed) instead of the Caddy name; use `https://openhim.<DOMAIN>` |
