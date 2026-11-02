# 26. Script, CLI and GUI Matrix

| Operation | Script (`single_stack/scripts`) | CLI / API | GUI |
| --- | --- | --- | --- |
| Start, stop, status | — | `docker compose up -d / stop / ps` | — |
| Keycloak client administrator | `create-realm-client-admin.sh` | `kcadm.sh` | Keycloak → Users ([07](07-manual-setup.md)) |
| Realm policy and SMART scopes | `apply-realm-config.sh` | `kcadm.sh` | Keycloak → Client policies, Client scopes |
| OpenHIM mediator role | `create-mediator-role.sh` | OpenHIM API `POST /roles` | — |
| OpenHIM mediator user | — | — | Console → Users (only the Console keeps both password hashes in step) |
| Change an OpenHIM password | — | not supported safely | Console → Profile / Users |
| Platform client (onboarding, identity, admin portal) | `onboard-client.sh` | Keycloak + OpenHIM APIs | Keycloak → Clients; Console → Clients |
| Hospital or laboratory | `onboard-facility.sh` | HAPI `PUT Organization?identifier=…` + the above | Manual steps in [07](07-manual-setup.md) |
| HAPI channels | `apply-hapi-channels.sh` | OpenHIM API `/channels` | Console → Channels |
| Mediator channels | automatic at mediator start | — | Console → Channels (view) |
| Token for testing | `get-hospital-token.sh` | Keycloak token endpoint | — |
| DPoP proof | `dpop-proof.sh` | — | — |
| Trace a request | — | OpenHIM API `/transactions` | Console → Transaction log |
| Duplicate scan, merge, dismiss | — | `/admin/review/*` through OpenHIM ([16](16-api-reference.md)) | Administration portal |
| Inspect a golden record | — | JeMPI API | JeMPI web interface |
| Backfill Health IDs, migrate MRN systems | `docker compose exec identity-mediator node dist/scripts/…` | — | — |
| Backup and restore | — ([21](21-backup-restore.md)) | `pg_dump`, `mongodump`, `kc.sh export` | — |
| End-to-end verification | `tor/evidence/run_e2e.py`, `export_openhim.sh` | — | — |
