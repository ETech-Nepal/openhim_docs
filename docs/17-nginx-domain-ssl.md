# 17. Reverse Proxy, Domain and TLS (Caddy)

The platform uses Caddy, not nginx. Caddy runs only in the `vps` (domain, HTTPS) and `vps-ip` (raw IP, HTTP test) Compose profiles.

## Deployment Modes

**Compose deployment modes**

| Mode | Compose profile | Front door | Use |
| --- | --- | --- | --- |
| Domain and HTTPS | `vps` (`caddy`) | Port 443 on four subdomains of `$DOMAIN` | Real deployment |
| Raw-IP test | `vps-ip` (`caddy-ip`) | Port 80 HTTP, Keycloak only | Short test on a trusted network or VPN |
| Local | None | Direct host ports | Development and verification |

**Caddy subdomains in domain mode**

| Host | Proxies to (internal) | Purpose |
| --- | --- | --- |
| `keycloak.<DOMAIN>` | `keycloak:8080` | Token endpoint and administration console |
| `openhim.<DOMAIN>` | `openhim-core:5001` | Client transaction traffic: `/fhir`, `/transform/cdrs`, `/admin` |
| `api.<DOMAIN>` | `openhim-core:8080` (self-signed, verification skipped inside) | OpenHIM Core API for the Console |
| `console.<DOMAIN>` | `openhim-console:80` | Console user interface |

## Step 2: Create DNS Records (Domain Mode)

Create four A records pointing to the VPS public IP and let them resolve before the first start of the `vps` profile. Caddy requests certificates at start-up; a name that does not resolve fails and may hit Let's Encrypt rate limits.

**DNS records**

| Record | Proxies to (internal) | Purpose |
| --- | --- | --- |
| `keycloak.<DOMAIN>` | `keycloak:8080` | Token and JWKS endpoints; paths under `/admin` answer `404`, so the administration console is not published |
| `openhim.<DOMAIN>` | `openhim-core:5001` | Client traffic: `/fhir`, `/transform/cdrs`, `/admin` |
| `api.<DOMAIN>` | `openhim-core:8080` | Core API for the Console |
| `console.<DOMAIN>` | `openhim-console:80` | Console user interface |

Verification: `dig +short keycloak.<DOMAIN> openhim.<DOMAIN> api.<DOMAIN> console.<DOMAIN>` returns the VPS IP for all four names.

## Step 6: Console API Address (Domain Mode)

The Console calls the Core API from the user's browser, so it must be told the public API host. Set on the `openhim-console` service:

```yaml
    environment:
      OPENHIM_CONSOLE_PROTOCOL: "https"
      OPENHIM_CORE_MEDIATOR_HOSTNAME: "api.<DOMAIN>"
      OPENHIM_MEDIATOR_API_PORT: "443"
```

```bash
docker compose --profile vps up -d --force-recreate openhim-console
```

Left at defaults, the Console loads but every API call fails, which resembles a login problem.
