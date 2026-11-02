# screenshots/

Captured on 2 November 2026 with a headless browser from the verification deployment
(release `74c064e`, real JeMPI on the same host). Synthetic data only; no tokens, keys or
passwords are visible. The Keycloak temporary-administrator banner was hidden before capture.

| File | Screen | Used in |
| --- | --- | --- |
| `openhim-console-login.png` | OpenHIM Console sign-in | [08](../08-gui-setup.md), [05](../05-vps-deployment.md) |
| `openhim-console-mediators.png` | Mediators with heartbeats | 08, 05 |
| `openhim-console-channels.png` | Channels | 08, 05 |
| `openhim-console-clients.png` | Roles and clients | 08, 05 |
| `openhim-console-transactions.png` | Transaction log | 08 |
| `openhim-console-tx-patient-new.png` | Trace: new patient (JeMPI register, candidates, HAPI read, HAPI create) | 08, [ARCHITECTURE-AND-DFD](../../ARCHITECTURE-AND-DFD.md) |
| `openhim-console-tx-patient-known.png` | Trace: known patient (HAPI update with If-Match) | — |
| `openhim-console-tx-cdrs.png` | Trace: CDRS request (validation, identity, dispatch) | 08, 05 |
| `keycloak-clients.png` | Realm `openhie` clients | 08, 05 |
| `keycloak-hospital-client-settings.png` | Facility client settings | — |
| `keycloak-hospital-client-credentials.png` | Signed JWT (RS256) | 08, 05 |
| `keycloak-hospital-client-keys.png` | Imported public key | 08 |
| `keycloak-hospital-client-scopes.png`, `keycloak-client-scopes.png` | Client scopes (first page) | — |
| `keycloak-realm-keys.png` | Realm signing keys | 08 |
| `jempi-dashboard.png`, `jempi-browse.png`, `jempi-golden-record.png` | JeMPI web interface | 08 |
| `admin-portal-signin.png`, `admin-portal-queue.png`, `admin-portal-pair-detail.png`, `admin-portal-merge-confirm.png`, `admin-portal-merged.png` | Administration portal | 08 |

To retake them, bring up the stack, run the end-to-end script
(`tor/evidence/run_e2e.py`), and capture the same pages at 1440×900, scale 1.5.
