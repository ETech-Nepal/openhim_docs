# 23. Rollback and Disaster Recovery

## Rollback

1. Stop the mediators: `docker compose stop identity-mediator transform-mediator`.
2. Restore the previous `OPENHIE_IMAGE_TAG` in `.env` from `.last-deploy`.
3. `docker compose up -d`, then run the verification in "Verification".
4. If the failed upgrade changed a database (for example a HAPI schema migration), restore that database from the pre-upgrade backup ("Backup and Restore"). Database changes do not roll back with the images.

## Full reset (disaster recovery)

When a host is lost, provision a new host with [04](04-linux-installation.md), deploy the same release with [05](05-vps-deployment.md) up to the start of the platform services, restore every store from the latest backup with [21](21-backup-restore.md), then start the mediators and run the [verification checklist](25-verification-checklist.md). Restore `hapi` and `identity` from the same backup, and JeMPI to the same point in time, so that the Health ID register, the clinical record and the MPI agree.

`docker compose down -v` deletes every named volume (clinical data, Health ID register, Keycloak, OpenHIM). Use it only for a deliberate full reset of a test host.
