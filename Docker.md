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
| `app` | Built from Dockerfile | 8080:8080 | CTC Manager application |
| `db` | `mariadb:13` | 3307:3306 | MariaDB database |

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

The app uses a 2 GiB limit, MariaDB 1 GiB, and the JVM heap at most half the app allowance.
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

The Tailnet owner manages grants and node-key expiry in the Tailscale admin console. Host setup changes no shared access policy and stores no node auth key. See the [host setup guide](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/host.md) for prerequisites, verification and CTC-only removal steps. The accepted real Mac cutover is recorded below.

### complete recovery units

The [recovery guide](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/recovery.md) covers full application recovery alongside the existing ZIP import/export. Units contain the application database, all persistent app files, original configuration and required app secrets. Capture checks the expected backup device and actual destination filesystem, stops only CTC, and restores the previous app state afterward. The update coordinator can hold the app stopped across capture and activation.

`restore-check --recovery PATH` uses a supported matching installed release, a separate internal Docker network and fresh run-owned volumes. It has no host port or Tailscale listener. Restored credentials stay configured while the recovery profile disables external integration reads and writes. The check verifies database records, files, authenticated admin pages and local graphics. Historical images without the supported recovery capability fail explicitly.

Live `restore` requires this installation's ID and an unused `recovery-` storage generation. It keeps the old volumes and configuration, verifies the independent target before activation, and leaves integrations paused. Review pending external work before explicitly running `resume-integrations --confirm INSTALLATION_ID`. Completed units stay immutable; private restore receipts and diagnostics are separate installation state.

The final filesystem flush runs as the application owner, so restored mode-0700 directories stay private without adding filesystem access bypass capabilities. Docker CI verifies private-root ownership, exact file contents, credential access and propagation of a real syncfs I/O error. Release verification explicitly installs the selected Playwright Chromium before testing, including resumed releases.

Native qualification restored synthetic domain data and a generated team card. The subsequent real Mac cutover was accepted in [issue #300](https://github.com/jegr78/ctc-manager/issues/300).

## Exact release updates

The private deployment launcher supports `update-check --release VERSION` and
`update --release VERSION`. Both select one published GitHub release, verify its deployment
archive and immutable images, and reject an incompatible database major or app ownership.
Create the initial complete backup first so the installation has its canonical identity.

An update holds the shared installation lock and keeps the application continuously stopped
from its final backup through isolated restore proof and activation. The candidate first starts
with integrations paused. A pre-activation failure can resume the unchanged source. A failure
after possible migrations stops the candidate and requires the complete pre-update unit in
fresh storage; it never starts the old image against a possibly migrated database.

Keep `state/protected-recovery.json`, its protected unit and referenced releases. The matching
trusted installed management tools restore older units and switch `current` consistently.
Inspect unresolved update/operation journals before any retry. No automatic update timer is
installed. See the [update runbook](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/updates.md).

## scheduled local backups

The [backup runbook](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/backups.md)
uses the existing complete capture and isolated restore proof. Install one daily user service/timer
from the selected verified release. It targets 03:45 Europe/Berlin with up to 15 minutes of jitter.
There is no remote repository, notification hook or separate monitoring service to configure.

Retention keeps the newest backup on each of two Berlin calendar days and the first successful
backup of the newest Berlin calendar month. A monthly stand can also be a daily stand. The last
proven unit remains protected until the next successful maintenance proof. Pending update recovery
stays protected until a verified backup of the active image exists. No weekly stands are kept.

`maintenance` records capture, its exact isolated proof and the last attempt in private state.
Failed or interrupted runs cannot prune backups. `doctor` checks the expected device, freshness
and the retained proof; `prune --dry-run` previews retention. Errors return nonzero and remain in
the local systemd journal. Inspect the journal and installation lock before retrying.

Observe a scheduled invocation and its complete recovery proof before accepting the setup. Keep
the existing courtside services and timers untouched. The real Mac cutover and its verified local backup have passed.

## native Mac migration

The [migration guide](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/migration.md)
covers the supported native MariaDB 13.0 and Flyway 6 source. Export preserves original provenance,
private configuration and exact checksums. An unrecorded old application version remains null.
The existing local observer must prove global connection visibility without new grants.

Rehearsal uses the existing isolated recovery policy and fresh storage. It checks every original
column and file before and after the actual target migrations, then creates and proves a supported
complete recovery unit. Original exports remain separate. Cutover accepts only its exact proof and
the empty paused qualification installation; it adds no migration service or application accounts.

A durable authority receipt precedes target HTTP activation. Before that boundary the unchanged
source can remain authoritative after a verified failure. After possible target writes, preserve and
reverse-migrate the latest complete state into independent storage. Never restart the stale Mac
database as rollback. Validate private ingress, real data, credentials and a new local backup before
marking the box authoritative and resuming the intended integrations.

## real migration acceptance

The native Mac cutover was accepted on 2026-11-01 with the published 1.26.0 release. All 26 original table projections matched after migration to Flyway 21 and 31 tables. The accepted data included 562 cars, 121 tracks, 33 teams, 287 drivers, four seasons and 715 original files. Credentials and integration identities matched without publishing their values.

The Box is authoritative, intended outgoing integrations are resumed, and the native Mac application remains stopped. Private HTTPS, authenticated records and original artwork passed. A fresh complete local backup and independent restore proof passed before acceptance. A separate subsequent synthetic Box write was successfully reverse-restored onto Mac Docker in isolation without changing the native source.

Daily local backup is enabled with two daily stands and one monthly stand. Failures remain in the local journal. No off-host backup or notification service is required. The old Mac database must not be restarted as rollback after Box writes.

## operating the shared Box

The Box also provides Pi-hole DNS for the home LAN. Routine CTC installation, updates and tests do not reboot the host. A CTC-only daemon restart passed in 16.31 seconds after correcting the dedicated rootless unit's readiness and shutdown ordering. Application and database containers restarted automatically with their original identities and volumes. LAN DNS, courtside, Mailpit and shared Serve configuration stayed intact. A complete host boot test remains unperformed.

Use the [operator runbook](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/operations.md) for routine commands, exact release updates, disk-full handling, local recovery, private keys and CTC-only shutdown. The [acceptance record](https://github.com/jegr78/ctc-manager/blob/master/docs/deployment/acceptance.md) documents observed measurements and limits. `bash deploy/tests/acceptance.sh` runs the existing fixture suites together without operating the installed service.

A measured complete maintenance run took 60.697 seconds. CTC stop through healthy restart took 17.863 seconds, the SQL dump 0.112 seconds and the isolated restore proof 39.836 seconds. These observations are not a recovery SLA. Retention remains two daily backups and one monthly backup, with unresolved update recovery protected.
