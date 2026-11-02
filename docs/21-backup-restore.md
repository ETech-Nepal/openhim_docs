# 21. Backup and Restore

## Backup and Restore

No backup scripts are shipped; the procedures are manual. Schedule them with cron and ship the archive off the host.

**What to back up**

| Item | Store | Recoverable without backup |
| --- | --- | --- |
| Clinical data | PostgreSQL `hapi` (`hapi-db-data`) | No |
| Health ID register and review decisions | PostgreSQL `identity` | No. The register is the only record of issued and retired Health IDs; open review pairs are rebuilt by a scan, merged and dismissed decisions are not |
| OpenHIM configuration and transaction log | MongoDB `openhim-development` (`mongo-data`) | Clients and channels can be recreated; transaction history cannot |
| Keycloak realm and clients | PostgreSQL `keycloak` | Realm is re-imported; client registrations and mappers are not |
| Client private keys | `keys/` | No; keys must be re-issued |
| Configuration | `.env`, `env/*.env`, `hapi-config/`, `jempi-config/`, `mediator-config/`, `openhim-config/` | Recreated manually |
| JeMPI golden records | JeMPI stack (Dgraph and PostgreSQL) | Responsibility of the JeMPI operator; JeMPI ships its own backup and restore scripts (`devops/linux/docker/backup_restore`) |

### Backup Procedure

Prerequisites: stack running; destination with sufficient space.

```bash
STAMP=$(date +%F_%H%M); DEST=/opt/backups/openhie/$STAMP
mkdir -p "$DEST"

docker exec hapi-db pg_dump -U <DB_USER> -Fc hapi          > "$DEST/hapi.dump"
docker exec hapi-db pg_dump -U <DB_USER> -Fc identity      > "$DEST/identity.dump"
docker exec hapi-db pg_dump -U <DB_USER> -Fc keycloak      > "$DEST/keycloak.dump"
docker exec mongo-db mongodump --db openhim-development --archive > "$DEST/openhim.archive"

docker exec keycloak /opt/keycloak/bin/kc.sh export \
  --dir /tmp/kc-export --realm openhie --users realm_file
docker cp keycloak:/tmp/kc-export "$DEST/keycloak-realm"

cp -a .env env "$DEST/"
cp -a keys "$DEST/keys"
cp -a hapi-config jempi-config mediator-config openhim-config keycloak/client-types.json "$DEST/"

chmod -R go-rwx "$DEST"; tar czf "$DEST.tar.gz" -C "$(dirname "$DEST")" "$STAMP"
```

Volume names carry the Compose project prefix `openhim` (for example `openhim_hapi-db-data`); confirm with `docker volume ls`.

> Important: The archive contains database dumps and client private keys. Encrypt it (for example with `gpg -c` or `age`) before it leaves the host.

Verification:

```bash
docker exec -i hapi-db pg_restore -l < "$DEST/hapi.dump" | head
docker exec -i mongo-db mongorestore --archive --dryRun < "$DEST/openhim.archive"
jq -e '.realm=="openhie"' "$DEST/keycloak-realm/openhie-realm.json"
```

### Restore Procedure

1. Stop the writers:

```bash
docker compose stop identity-mediator transform-mediator fhir
```

2. Restore the stores:

```bash
SRC=/opt/backups/openhie/<STAMP>
docker exec -i hapi-db pg_restore -U <DB_USER> -d hapi --clean --if-exists < "$SRC/hapi.dump"
docker exec -i hapi-db pg_restore -U <DB_USER> -d identity --clean --if-exists < "$SRC/identity.dump"
docker exec -i mongo-db mongorestore --drop --archive < "$SRC/openhim.archive"
```

3. Restore the Keycloak realm (delete, then import), and restart Keycloak:

```bash
docker exec keycloak /opt/keycloak/bin/kcadm.sh config credentials \
  --server http://localhost:8080 --realm master --user <KEYCLOAK_ADMIN_USER> --password <KEYCLOAK_ADMIN_PASSWORD>
docker exec keycloak /opt/keycloak/bin/kcadm.sh delete realms/openhie || true
docker cp "$SRC/keycloak-realm" keycloak:/tmp/kc-import
docker exec keycloak /opt/keycloak/bin/kc.sh import --dir /tmp/kc-import
docker compose restart keycloak
```

4. Restore configuration and keys (`.env`, `env/`, `keys/`) from `$SRC`.
5. Start the writers: `docker compose up -d`.

> Warning: `pg_restore --clean` and `mongorestore --drop` replace the current contents of the target database. Writes made after the backup are lost.

Verification: `docker compose ps` all healthy; `select count(*) from hfj_resource;` in `hapi` returns the expected order of magnitude; a known hospital obtains a token and a known Patient is found by Health ID.

> Note: HAPI, the Health ID register and JeMPI can drift apart after a restore. Restore `hapi` and `identity` from the same backup. If HAPI is restored to a point before some merges while JeMPI still has them, identity and clinical data disagree. Restore both to the same point (JeMPI restore is the JeMPI operator's task), or rescan and re-resolve; merges are idempotent.
