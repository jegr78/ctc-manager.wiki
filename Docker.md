# Docker

CTC Manager provides Docker Compose configurations for both local development and production deployment.

## Local Development

**File:** `docker-compose.yml`

Runs the full stack locally: application + MariaDB database.

```bash
docker compose up --build -d    # Build and start
docker compose down              # Stop and remove
docker compose build             # Build image only
```

### Services

| Service | Image | Port (host:container) | Description |
|---------|-------|----------------------|-------------|
| `app` | Built from Dockerfile | 127.0.0.1:8080:8080 | CTC Manager application |
| `db` | `mariadb:13` | 127.0.0.1:3307:3306 | MariaDB database |

Both ports bind to the loopback interface only, so other machines on the network cannot reach them.

### Configuration

The app service uses the `docker` Spring profile (`SPRING_PROFILES_ACTIVE=docker`), which connects to the MariaDB container via the Docker network hostname `db`.

Database credentials (local only):

| Variable | Value |
|----------|-------|
| `MARIADB_DATABASE` | ctcdb |
| `MARIADB_USER` | ctc |
| `MARIADB_PASSWORD` | ctc |
| `MARIADB_ROOT_PASSWORD` | root |

### Health Checks

Both services have health checks configured:

- **MariaDB:** Uses `healthcheck.sh --connect --innodb_initialized` (10s interval, 30s start period)
- **App:** Polls `http://localhost:8080/actuator/health` (15s interval, 60s start period)

The app depends on `db` with `condition: service_healthy`, ensuring MariaDB is fully initialized before the application starts.

## Production Deployment

**File:** `docker-compose.prod.yml`

Uses a pre-built image and connects to an external database via environment variables.

```bash
docker compose -f docker-compose.prod.yml up -d
```

### Services

| Service | Image | Port | Description |
|---------|-------|------|-------------|
| `app` | `ctc-manager:latest` | 8080:8080 | CTC Manager application |

No database service -- production uses an external database.

### Environment Variables

Configure via a `.env` file or shell environment:

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | JDBC connection URL | `jdbc:mariadb://db-host:3306/ctcdb` |
| `DATABASE_USERNAME` | Database user | `ctc` |
| `DATABASE_PASSWORD` | Database password | `secret` |

### Profile

The production profile (`SPRING_PROFILES_ACTIVE=prod`) reads database connection details from the environment variables above.

## Volumes

| Volume | Mount Point | Purpose |
|--------|-------------|---------|
| `ctc-db-data` | `/var/lib/mysql` | MariaDB data persistence (local only) |
| `ctc-data` | `/app/data` | `uploads/` (car/track images, attachments, custom graphic templates), `site/` (generated static site), `backup-staging/`, `import-backups/` (pre-import recovery archives) |
| `ctc-logs` | `/app/logs` | Log files |

All volumes are Docker named volumes, persisted across container restarts and recreation. The `docker` and `prod` profiles point `app.upload-dir`, `ctc.site.output-dir`, `app.backup.staging-dir` and `app.backup.import-backups-dir` below `/app/data`. The uploads directory is deliberately not a mount root: a backup import replaces it by renaming it next to the recovery archive.

Upgrading from the earlier layout (`ctc-uploads`, `ctc-site-output`) needs a one-time copy of the uploads. The commands are in the README section "Docker".

## Permanent private deployment

The production recipe under [deploy/](https://github.com/jegr78/ctc-manager/tree/master/deploy)
is separate from the local and external-database recipes above. It runs authenticated prod
and MariaDB under a dedicated rootless Docker user. It publishes only loopback 9092 and no SQL
port. The host setup adds Tailnet-only HTTPS 9443 without changing courtside's routes.

Use the versioned release deployment archive and its checksum inventory. App and database
images are selected by immutable digest. The launcher refuses unowned configuration, exposed
secrets, a foreign/rootful Docker socket or missing memory enforcement. Google credentials
stay private on the host; a networkless helper creates the app's read-only credential volume.

```sh
/srv/ctc-manager/current/ctc-manager --directory /srv/ctc-manager doctor
/srv/ctc-manager/current/ctc-manager --directory /srv/ctc-manager up
/srv/ctc-manager/current/ctc-manager --directory /srv/ctc-manager status
/srv/ctc-manager/current/ctc-manager --directory /srv/ctc-manager stop
```

The app uses a 3 GB limit with the JVM heap at most a third of it, MariaDB 1 GiB. The rest is
left for Chromium, ffmpeg and the cutout model during trailer rendering; the host needs at least
5 GiB of memory. The image contains ffmpeg and the pinned cutout model (`/opt/ctc/models/cutout.onnx`).
The JVM timezone is Europe/Berlin. Both console and application file logs rotate. Image builds
install matching Playwright dependencies and prove a non-root Chromium screenshot.

Mutations share an installation lock and record operation state. An ambiguous stale lock
requires reconciliation. Do not delete data or restart unrelated services to repair it.
The production stack preserves database, application data and logs when containers are recreated.

Follow the [deployment runbook](https://github.com/jegr78/ctc-manager/blob/master/deploy/README.md)
for protected configuration and commands. [Issue294](https://github.com/jegr78/ctc-manager/issues/294)
tracks host provisioning, complete recovery, updates, scheduled backups, migration and Pages.
The recipe alone does not mean that the real source data has already been migrated.

### Dedicated CachyOS host and private ingress

Run `bash deploy/setup-host.sh --check --backup-uuid UUID` as the host operator from verified operator-owned source. Check is read-only. Use `--apply` to create or validate the dedicated ctc-manager account, private installation/backup paths and rootless Docker user service with lingering.

Setup verifies unique non-root UID/GID values, subordinate IDs, private ownership, cgroup memory support, the expected mounted backup device and free ports. It refuses a different existing Docker unit or an ambiguous deployment lock. It never stops system Docker or changes courtside's subordinate IDs.

The private endpoint is https://jegr-linux-box.taile09c97.ts.net:9443, proxying loopback 9092. Application management uses the existing single-admin Basic authentication. CTC has no Funnel route or SQL host port. Existing courtside 443 Funnel and Mailpit 8443 settings remain intact. Repeating setup validates the existing route.

The Tailnet owner manages grants and node-key expiry in the Tailscale admin console. Host setup changes no shared access policy and stores no node auth key. See the [host setup guide](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/host.md) for prerequisites, verification and CTC-only removal steps.

### recovery units

The [recovery guide](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/recovery.md) covers full application recovery alongside the existing ZIP import/export. A unit contains the application database, all persistent app files, the installation configuration and the app secrets. Capture checks the expected backup device, stops only the CTC app and restores its previous state afterwards.

`restore --unit PATH` works in place. It removes the database and data volumes, restores dump, files and secrets from the unit, starts the release that wrote the unit and leaves integrations paused. Review pending external work before running `resume-integrations --confirm INSTALLATION_ID`. Units written by 1.51.0 or earlier need `--legacy-release`. `storageGeneration` stays the permanent volume prefix; no new generation is created.

## deploying a release

A merge to `master` creates a release when the commits since the last tag contain `feat`, `fix`, `perf`, `chore(deps)` or a breaking change. The release stays a draft until its deployment bundle is uploaded. A release never deploys itself. The operator runs on the box:

```sh
ctc-manager deploy [VERSION|latest]
```

The command downloads and verifies the bundle, refuses older versions, app UID changes and, without `--allow-database-upgrade`, a MariaDB major change. It stops phpMyAdmin and the app, writes a `recovery-update-*` unit and starts the new release with integrations paused. After a healthy start it installs the release's systemd units, the phpMyAdmin unit and `~/.local/bin/ctc-manager`, then restores the previous integration setting.

Any failure after the unit rolls back by itself. A changed Flyway history or database image restores the unit in place, otherwise the deploy switches back to the previous release. Integrations stay paused after a rollback. `deploy VERSION --drill-rollback` runs the whole path on the running version and proves rollback and restore. See the [deploy guide](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/updates.md) and [ADR 0001](https://github.com/jegr78/ctc-manager/blob/master/docs/adr/0001-in-place-deploy.md).

The box switched from 1.51.0 to 1.53.0 with this flow on 2026-11-08, followed by a successful rollback drill.

## scheduled local backups

The [backup runbook](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/backups.md) describes `backup`: capture, isolated restore proof and pruning in one command. One daily user timer runs it at 03:45 Europe/Berlin with up to 15 minutes of jitter; `deploy` installs the unit. There is no remote repository, notification hook or separate monitoring service.

Retention keeps the newest unit, the newest unit on each of two Berlin calendar days, the first unit of the newest Berlin month, the three newest update units and every pinned unit. Pin the unit taken before a historical import with `ctc-manager backup-pin recovery-<id>` and release it with `backup-unpin`; `backup-pins` lists them. A missing or changed pinned unit stops pruning and fails `doctor`. Failed capture or proof never prunes. `doctor` checks the expected device, freshness and the retained proof. Errors return nonzero and stay in the local systemd journal.

## real migration acceptance

The native Mac cutover was accepted on 2026-11-01 with the published 1.26.0 release, see [issue #300](https://github.com/jegr78/ctc-manager/issues/300). All 26 original table projections matched after migration to Flyway 21 and 31 tables. The accepted data included 562 cars, 121 tracks, 33 teams, 287 drivers, four seasons and 715 original files. The Box is authoritative and the retired Mac application stays stopped. The migration tooling was removed afterwards.

## operating the shared Box

The Box also provides Pi-hole DNS for the home LAN. Routine CTC installation, updates and tests do not reboot the host. A CTC-only daemon restart passed in 16.31 seconds after correcting the dedicated rootless unit's readiness and shutdown ordering. Application and database containers restarted automatically with their original identities and volumes. LAN DNS, courtside, Mailpit and shared Serve configuration stayed intact. A complete host boot test remains unperformed.

Use the [operator runbook](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/operations.md) for routine commands, deploys, disk-full handling, local recovery, private keys and CTC-only shutdown. The [acceptance record](https://github.com/jegr78/ctc-manager/blob/master/docs/deployment/acceptance.md) documents observed measurements and limits. `bash deploy/tests/acceptance.sh` runs the existing fixture suites together without operating the installed service.

A measured complete backup run took 60.697 seconds. CTC stop through healthy restart took 17.863 seconds, the SQL dump 0.112 seconds and the isolated restore proof 39.836 seconds. These observations are not a recovery SLA.
