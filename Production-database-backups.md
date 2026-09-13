# Database backups

Nightly off-site backups of the production database to [Cloudflare R2](https://dash.cloudflare.com/0f699f5ca6d49b6d48e23ca18a0da841/r2/default/buckets/hp-inventory-db-backups), with a
weekly automated restore drill.

## How it works

| | |
|---|---|
| What | `hp_inventory_production` only, as a compressed `pg_dump -Fc` archive |
| Where | Cloudflare R2, bucket `hp-inventory-db-backups` |
| When | 02:15 Europe/Kyiv nightly; restore drill Sundays 03:30 |
| Retention | `daily/` 30 days, `monthly/` 365 days, enforced by R2 lifecycle rules |
| Alerting | Healthchecks.io, one check per job |
| Lives in | `/home/deployer/backup/` on the VPS, installed from this repo |

The Solid Cache, Queue and Cable databases are deliberately not backed up.
They are scratch space and `db:prepare` recreates them; the only loss on a
restore is queued jobs, which is acceptable.

Dumps are taken with `docker exec` into the `inventory-db` accessory rather
than from the host, so the `pg_dump` version always matches the running
Postgres and no password handling is needed (the official image trusts
local-socket connections).

## Files

| Repo | On the server | Purpose |
|---|---|---|
| `script/backup-config.sh` | `~/backup/config.sh` | shared settings, sources `secrets.env` |
| `script/backup-db.sh` | `~/backup/backup-db.sh` | nightly dump and upload |
| `script/verify-backup.sh` | `~/backup/verify-backup.sh` | weekly restore drill |
| `script/restore-db.sh` | `~/backup/restore-db.sh` | guided restore |
| `config/backup.crontab` | `deployer`'s crontab | the schedules |
| `bin/backup-install` | — | pushes all of the above |
| — | `~/backup/secrets.env` | Healthchecks URLs, mode 600, generated |

## Installing or reinstalling

```bash
bin/backup-install          # idempotent
bin/backup-install --test   # ...and run one backup immediately
```

Host, SSH user and key are read from `config/deploy.yml`. This is also the
recovery path after a VPS rebuild: bring the server and accessory up, install
rclone, restore `~/.config/rclone/rclone.conf`, then run the installer.

## Restoring

Inspect what is available, then restore into a scratch database:

```bash
ssh deployer@193.169.188.144
cd ~/backup
./restore-db.sh --list
./restore-db.sh                      # newest daily -> hp_inventory_production_restored
./restore-db.sh --file <name> --target some_db
```

Restoring **over production** stops for confirmation and requires the app to be
down, because `--clean` fights open connections:

```bash
bin/kamal app stop
ssh deployer@193.169.188.144 '~/backup/restore-db.sh --target hp_inventory_production'
bin/kamal app boot
```

### Manual restore, if the scripts are unavailable

```bash
rclone lsf "Cloudflare R2 db backups:hp-inventory-db-backups/daily/" | sort | tail -5
rclone copyto "Cloudflare R2 db backups:hp-inventory-db-backups/daily/<file>" /tmp/r.dump
docker cp /tmp/r.dump inventory-db:/tmp/r.dump
docker exec inventory-db pg_restore -U hp_inventory -d hp_inventory_production \
  --clean --if-exists --no-owner /tmp/r.dump
```

## Monitoring

Two [Healthchecks_io](https://healthchecks.io/projects/3e727cc7-c9f9-472d-8640-e3816135c43b/checks/) checks, pinged with `/start`, success and `/fail`. A failed
run alerts immediately with the script output attached; a run that never
happens alerts after the grace period.

| Check | Period | Grace |
|---|---|---|
| `hp-inventory-db-backup` | 1 day | 6 h |
| `hp-inventory-db-verify` | 1 week | 2 days |

Ping URLs are secrets — anyone holding one can forge a success and silence the
alert. They live in the production credentials under `kamal.healthchecks_*`.

The weekly drill fails if the newest backup is more than 48 hours old, so
silently stopped uploads are caught even though the drill itself keeps passing
on an older dump.

## Operational notes

**rclone must not be Ubuntu's package.** `apt`'s rclone 1.60 returns
`NotImplemented: 501` on every R2 upload. The working build is at
`~deployer/bin/rclone`. Because `~/bin` is added to `PATH` by `.profile` and
cron never reads it, a bare `rclone` in a cron job resolves to the broken
`/usr/bin/rclone` — so every script uses absolute paths, and
`bin/backup-install` refuses to install against anything older than v1.61.

**The R2 token can delete objects.** Cloudflare has no write-without-delete
scope, so retention is done with lifecycle rules rather than a prune script,
and bucket versioning is what protects history if the VPS is compromised.

**`config/credentials/production.key` is not in this repo** and exists only on
developer machines. A perfect database restore is worthless without it, because
the app cannot boot and decrypt its credentials. Keep it in a password manager.

## Not covered yet

Active Storage is on the local `inventory_storage` volume and is not backed up.
There are no attachments yet; when that changes, point
`config.active_storage.service` at R2 rather than backing up the volume.
