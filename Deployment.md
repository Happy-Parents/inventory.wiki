# Local deployment

Deploys are run **from a developer machine**, not from CI. GitHub Actions
(`.github/workflows/ci.yml`) only runs Brakeman, bundler-audit, importmap
audit, RuboCop, and the test suites — it has no deploy job. Whoever runs
`bin/kamal deploy` builds the image locally, pushes it to GHCR, and SSHes to
the VPS to swap containers.

The tool is [Kamal 2](https://kamal-deploy.org) (2.12.0, pinned in `Gemfile.lock`),
configured by `config/deploy.yml`.

## What the target looks like

| | |
|---|---|
| Server | `194.163.162.189` (`koi-contabo`, Contabo Cloud VPS 4, Hub Europe), Ubuntu 24.04, single host |
| SSH | user `deployer`, key `~/.ssh/koi_vps_deployer_contabo`, no sudo, in the `docker` group |
| Registry | `ghcr.io/happy-parents/inventory` |
| Hostname | `inventory.happy-parents.ua`, proxied by Cloudflare |
| Containers | `kamal-proxy`, `inventory-web-<sha>`, `inventory-db` |

## Prerequisites

- Ruby + `bundle install` (Kamal runs through `bin/kamal`)
- Docker with buildx. The builder is pinned to `arch: amd64`; on an Apple
  Silicon machine that means emulated builds, which are slow but correct.
- `config/credentials/production.key` — gitignored, **only** on developer
  machines and in the password manager. Everything else is derived from it.
- The SSH key at `~/.ssh/koi_vps_deployer_contabo`.

No `docker login` is needed: Kamal logs in to GHCR itself using
`KAMAL_REGISTRY_USERNAME` / `KAMAL_REGISTRY_PASSWORD`.

## Deploying

```bash
bin/kamal deploy
```

That is the whole command. Everything below is what it does.

### Commit first

The image tag is the git revision (`Kamal::Configuration#git_version`). If the
working tree is dirty, Kamal appends a random suffix:

```
ghcr.io/happy-parents/inventory:20b511868471f0a2dafdc1547245a9ca838532fc
ghcr.io/happy-parents/inventory:<sha>_uncommitted_9f2c1ab4d0e7c5f1   # dirty tree
```

An `_uncommitted_` image is deployable but not reproducible — nobody can tell
later what was in it. Commit before deploying.

## What happens, in order

Traced from `kamal-2.12.0/lib/kamal/cli/main.rb#deploy`:

1. **`pre-connect` hook** — not used here.
2. **Build and push** (`kamal:cli:build:deliver`). Runs the `pre-build` hook
   (not used), builds `Dockerfile` for amd64, pushes to GHCR. The Dockerfile is
   multi-stage: gems and bootsnap precompile in a throwaway `build` stage,
   assets precompile with `SECRET_KEY_BASE_DUMMY=1`, and the final image runs as
   the non-root `rails` user (uid 1000).
3. **Acquire the deploy lock** on the server — concurrent deploys are blocked.
4. **`pre-deploy` hook → `bin/preflight --remote`.** Ours. A non-zero exit
   raises `HookError` and aborts the deploy *before* anything on the server
   changes. See [Pre-deploy checks](#pre-deploy-checks).
5. **Ensure `kamal-proxy` is running.**
6. **Detect and stop stale containers.**
7. **Boot the new app container** (`kamal:cli:app:boot`) — `pre-app-boot` hook,
   start `inventory-web-<sha>`, wait for it to report healthy, hand traffic over
   in kamal-proxy, `post-app-boot` hook. The old container keeps serving until
   the new one is healthy, so a failed boot leaves production untouched.
8. **Prune** old containers and images.
9. **Release the lock**, then the **`post-deploy` hook** (not used).

## Pre-deploy checks

`.kamal/hooks/pre-deploy` runs `bin/preflight --remote` on every `deploy`,
`redeploy` and `rollback`. Kamal only recognises a hook at
`.kamal/hooks/<name>` with **no extension** — the shipped `*.sample` files are
inert.

It checks, all read-only:

- every secret in `.kamal/secrets` resolves to something non-empty (reports
  lengths, never values)
- the decrypted production credentials **parse as YAML** and contain the keys
  the deploy needs — `credentials:show` does not validate YAML, so a file
  mangled by a stray keystroke otherwise looks healthy right up until every
  lookup raises and Kamal injects empty strings
- the origin certificate parses, is not expiring, and the encrypted private key
  decrypts and matches it
- ssh works, the accessory containers are up, `kamal.postgres_password`
  actually authenticates against the live database, and how old the newest R2
  backup is

Run it by hand any time:

```bash
bin/preflight            # local checks only
bin/preflight --remote   # plus server, database auth, backup freshness
```

Bypass for a one-off:

```bash
bin/kamal deploy --skip-hooks
```

## Secrets

`.kamal/secrets` is a shell file evaluated on the **deploying machine** at
deploy time. Nothing in it is a literal value, so it is safe in git.

| Variable | Source |
|---|---|
| `RAILS_MASTER_KEY` | `cat config/credentials/production.key` |
| `KAMAL_REGISTRY_USERNAME` | credentials `kamal.registry_username` |
| `KAMAL_REGISTRY_PASSWORD` | credentials `kamal.registry_password` (GHCR PAT, `write:packages`) |
| `POSTGRES_PASSWORD` | credentials `kamal.postgres_password` |
| `DB_PASSWORD` | same value as `POSTGRES_PASSWORD` — they must match |
| `TLS_CERTIFICATE_PEM` | `cat config/tls/origin.crt` (public, committed in the clear) |
| `TLS_PRIVATE_KEY_PEM` | `encrypted:show config/tls/origin.key.enc`, decrypted with `production.key` |

Note the shape of this: **everything traces back to
`config/credentials/production.key`.** Lose it and you cannot deploy, cannot
decrypt the TLS key, and cannot boot a restored database. It belongs in a
password manager.

`POSTGRES_PASSWORD` only takes effect when the accessory's data directory is
first created. Rotating it in credentials later also needs an `ALTER ROLE`
inside Postgres — `bin/preflight --remote` catches the mismatch before it
reaches a deploy.

## What ends up running

| Container | Contents |
|---|---|
| `kamal-proxy` | ports 80/443, TLS termination, health-gated traffic switching |
| `inventory-web-<sha>` | Thruster → Puma on port 80; Solid Queue runs in-process (`SOLID_QUEUE_IN_PUMA=true`) |
| `inventory-db` | `postgres:17`, published only on `127.0.0.1:5432` |

Environment injected from `config/deploy.yml`: `DB_HOST=inventory-db`,
`DB_USERNAME=hp_inventory`, `RAILS_MAX_THREADS=5`. The thread count is not
arbitrary — Solid Queue runs inside Puma and needs its own worker threads plus
two connections, so anything below 5 makes it warn and throttle.

Persistence:

- `inventory_storage:/rails/storage` — Active Storage uploads. **Not backed
  up**; see [Production database backups](Production-database-backups).
- `~deployer/inventory-db/data` — Postgres data directory.

`asset_path: /rails/public/assets` bridges fingerprinted assets between
versions, so in-flight requests during a rollout do not 404.

## Migrations

`bin/docker-entrypoint` runs `./bin/rails db:prepare` whenever the command is
`./bin/rails server` — so **migrations apply automatically on every deploy**,
as the new container boots and before it reports healthy.

`db:prepare` creates four databases on first boot: primary, `_cache`, `_queue`
and `_cable`. That is why the Postgres role needs `CREATEDB`.

## Health checks and TLS

`/up` (`rails/health#show`) is what kamal-proxy polls. Three things in
`config/environments/production.rb` exist specifically to keep it working:

- `silence_healthcheck_path = "/up"` — keeps the logs readable
- the `force_ssl` redirect is skipped for `/up`; a 301 there would fail the
  check and abort every deploy
- DNS-rebinding protection is skipped for it too (commit `d68fafc`)

TLS is terminated at kamal-proxy with a **Cloudflare Origin CA certificate**
(valid to 2041), supplied explicitly through the secrets above. Kamal's
automatic Let's Encrypt (`ssl: true`) is deliberately *not* used: ACME
validates over port 443, and Cloudflare terminates TLS at its own edge and
never forwards the challenge to this origin. Cloudflare's SSL/TLS mode must be
**Full (Strict)**. `forward_headers: true` keeps the real client IP and scheme
that Cloudflare sends.

## Everyday commands

```bash
bin/kamal deploy                 # build, push, roll out
bin/kamal redeploy               # deploy without proxy boot or pruning (still builds)
bin/kamal redeploy -P            # -P/--skip-push: reuse the pushed image, no build
bin/kamal app details            # what is running
bin/kamal app logs -f            # or the alias: bin/kamal logs
bin/kamal console                # rails console in the running container
bin/kamal shell                  # bash in the running container
bin/kamal dbc                    # rails dbconsole
bin/kamal config                 # resolved configuration
bin/kamal audit                  # deploy history from the server
```

The last four are aliases defined in `config/deploy.yml`.

## Verifying a deploy

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://inventory.happy-parents.ua/up   # 200

# Bypass Cloudflare and check the origin itself
curl -s -o /dev/null -w '%{http_code}\n' -k \
  --resolve inventory.happy-parents.ua:443:194.163.162.189 \
  https://inventory.happy-parents.ua/up

# The certificate the origin serves should match the repo's
echo | openssl s_client -connect 194.163.162.189:443 \
  -servername inventory.happy-parents.ua 2>/dev/null \
  | openssl x509 -noout -fingerprint -sha256
openssl x509 -in config/tls/origin.crt -noout -fingerprint -sha256
```

## Rolling back

```bash
bin/kamal app containers          # list versions present on the server
bin/kamal rollback <sha>
```

Rollback re-runs the `pre-deploy` hook. It swaps the container back but **does
not roll back migrations** — if the bad deploy migrated the schema, restore
from a backup instead.

## When a deploy fails

| Symptom | What to do |
|---|---|
| `Hook 'pre-deploy' failed` | Read the `FAIL` lines; fix and redeploy. Nothing on the server changed. |
| Deploy hangs on a lock | `bin/kamal lock release` — a previous run died holding it |
| New container never becomes healthy | `bin/kamal app logs`; old container is still serving |
| Registry auth errors | `kamal.registry_password` PAT expired — it needs `write:packages` |
| Empty secret values | `bin/preflight` will name which one |

## First deploy to a fresh server

```bash
bin/kamal setup
```

Installs Docker, boots the accessories, then runs a normal deploy. Afterwards
the backup system has to be reinstalled separately — restore
`~/.config/rclone/rclone.conf` and run `bin/backup-install`; see
[Production database backups](Production-database-backups).

## Known gaps

- **No CI deploy.** Deploys depend on one machine having `production.key` and
  the SSH key.
- **Active Storage is on a local volume** and is not backed up. There are no
  attachments yet; when that changes, point `config.active_storage.service` at
  R2 rather than trying to back up the volume.
- **Single server.** `SOLID_QUEUE_IN_PUMA` is fine for one host; a second one
  means splitting jobs onto a `job` role.
- **README is out of date** — it still describes a `.cpanel.yml` Passenger
  deploy as "the path the currently hosted instance uses". That file no longer
  exists and the VPS is the live target.
