# Development Setup

## Prerequisites

| Requirement | Version |
|-------------|---------|
| JDK | 25+ |
| Maven | 3.9+ (or use included `mvnw` wrapper) |
| Docker | Optional, for local/production deployment |
| `gh` CLI | For GitHub PR workflow |
| Playwright Chromium | For team card generation and E2E tests |

## Playwright Setup

Team card generation and E2E tests require a local Chromium browser managed by Playwright.

### Install Chromium (all platforms)

```bash
./mvnw exec:java -Dexec.mainClass=com.microsoft.playwright.CLI -Dexec.args="install chromium"
```

The Chromium binary is downloaded to the platform-specific cache:

| Platform | Cache Location |
| -------- | -------------- |
| macOS | `~/Library/Caches/ms-playwright/` |
| Linux | `~/.cache/ms-playwright/` |
| Windows | `%LOCALAPPDATA%\ms-playwright\` |

### Linux: Additional OS Dependencies

On Linux (Debian/Ubuntu), Chromium requires native shared libraries. Install them via Playwright or manually:

```bash
# Via Playwright (recommended — installs exactly what's needed)
./mvnw exec:java -Dexec.mainClass=com.microsoft.playwright.CLI -Dexec.args="install-deps chromium"

# Or manually (Debian/Ubuntu)
sudo apt-get install -y libnss3 libatk-bridge2.0-0 libdrm2 libxkbcommon0 \
    libgbm1 libpango-1.0-0 libcairo2 libasound2t64 libxshmfence1
```

macOS and Windows include these libraries natively — no extra setup needed.

### Docker

The Dockerfile installs Chromium automatically during the image build. No manual setup required.

## Running the Application

### Development (H2 in-memory database)

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Starts on [http://localhost:9090](http://localhost:9090) with an empty H2 database.

### Development with Demo Data

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev,demo
```

Same as `dev`, but auto-imports all GT7 cars and tracks (with images) at startup for manual testing.

### Local with MariaDB

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

Requires a running MariaDB instance on localhost. Starts on port 9091.

### Docker Compose (App + MariaDB)

```bash
docker compose up --build -d    # Start
docker compose down              # Stop
```

Starts on [http://localhost:8080](http://localhost:8080) with MariaDB on port 3307.

### Running Tests

Owner policy of 2026-11-07: use bounded focused checks on the shared Box; complete verification runs in CI. Do not start routine full Box builds while the separate CPU/RAM-limit setup is installed or bypass its limits.

```bash
./scripts/test-feedback.py unit PickDeadlinePolicyTest
```

Complete reviewed exact-head CI retains unit, H2/MariaDB integration and browser tests together with coverage, security and Docker/native checks. A local full run is only for an explicit request or agreed resource-qualified environment.

The full-site generation suite is `SiteGeneratorFixtureIsolationIT`. It retains all 86 original scenarios and adds a consecutive-scenario isolation regression. Every scenario owns its synthetic records and restores the previous active-season flags, output/upload paths and links. Committed fixtures remain necessary because slug allocation opens its own transaction. Additional seasons, shared scoring definitions, aliases, subteams and newly allocated slugs are included in cleanup. Temporary uploads belong to JUnit temporary directories. Existing `SiteGeneratorServiceIT` remains a separate suite.

For focused diagnosis, select the integration class through the normal Maven lifecycle. A focused run does not replace full verification, and Failsafe failures must be evaluated before reporting success.

The complete CI comparison for PR #374 retained all cases and passed coverage/security gates: Maven 34:23 versus the preceding run's 38:11, with 93.92% line coverage. These are individual CI observations, not a timing guarantee.

### Test startup work

Normal dev startup still seeds and renders the site. `app.seed.generate-site` defaults to true. Maven test JVMs set it to false so fixtures and guest validation remain available without rendering the complete seeded website for every context. Explicit generation scenarios continue running. Use `-Dapp.seed.generate-site=true` only for an intentional startup comparison.

CI retains actual Spring cache size, hits and misses in `target/test-perf/context-loads-<PID>-cache.txt`. These numeric markers do not change cache size or fork counts. H2, MariaDB and genuinely different configurations remain separate; persistent container reuse is not enabled.

Complete CI for [PR #375](https://github.com/jegr78/ctc-manager/pull/375) passed 3,665 unit, 2,458 integration phase and 257 browser cases, with no failures/errors/skips. Its Maven step took 28:40 versus the preceding isolated-fixture run's 34:23 and maintained 93.91% line coverage. These are individual observations rather than medians or timing guarantees. The local representative comparison retained identical seed rows and test counts while eliminating two automatic renders totaling 638 pages.

### Focused local feedback

Use `scripts/test-feedback.py` for the edit/test loop. It uses normal Maven lifecycles and distinguishes selected checks from complete verification:

```bash
./scripts/test-feedback.py unit PickDeadlinePolicyTest
./scripts/test-feedback.py integration MatchdayPickWindowManagementIT --unit PickDeadlinePolicyTest
./scripts/test-feedback.py browser TimeProgressionE2ETest --unit PickDeadlinePolicyTest
```

All focused modes request one test fork. Integration/browser checks require associated `--unit` selectors and cannot silently run the entire unit suite. Check selector names in the current source before copying an example. The opt-in full mode runs `clean verify -Pe2e -Ddocker.available=true`, with all test categories, coverage and security gates. It requires committed, unchanged source. Focused runs do not replace that final verification. The helper validates actual fresh XML cases and deferred Failsafe results, archives stale evidence, and records source/scope plus heap requests in `.test-feedback/`. A per-user lock serializes cooperating runs across worktrees. Default requests are 1,024 MiB per test/compiler JVM and 512 MiB for Maven; they do not change repository-wide fork counts.

Complete code/security review and fixes before requiring the complete green CI aggregate. Focused local evidence is supplementary, not a substitute for CI. Do not launch detached services/scopes to escape the installed CPU/RAM limits. If the host uses a separate or small RAM-backed temporary filesystem, place both Python and Java temporary files on the same SSD filesystem as the checkout's test uploads. Setting `TMPDIR` alone does not change Java's temporary directory. Keep the 3-GiB staging check and atomic upload-swap guard unchanged. See [local verification](https://github.com/jegr78/ctc-manager/blob/master/docs/local-verification.md) for selectors, receipts, interruption handling and measured examples.

Complete [PR #376 CI](https://github.com/jegr78/ctc-manager/actions/runs/42364740305) passed 3,666 unit, 2,458 integration and 257 browser cases with no failures, errors or skips, 93.90% line coverage and passing security/Docker checks. Maven verification took 23:30 on that runner observation.

### Distributed CI verification

CI prepares one compiled source and a JUnit-discovered inventory, then runs four independent groups: unit/H2 core, two duration-balanced MariaDB groups and browser tests. Nested/inherited methods, parameterized templates and dynamic factories remain in the inventory. Mixed H2/MariaDB roots stay together, and each root belongs to exactly one group.

The required `build-and-test` job checks successful expected workers, exact source/tree/bytecode/run/attempt receipts, every discovered execution ID, fresh XML case totals and all four coverage inputs. It then merges JaCoCo data and runs the existing 82% line gate, SpotBugs and FindSecBugs. Source and bytecode identities are checked again afterward. Missing, failed, skipped, duplicate or incompatible evidence cannot certify the build. CI is the complete merge verification authority; the opt-in full local command is unchanged.

Artifact names include the Actions attempt. Rerun the complete workflow when needed; evidence from different attempts cannot be mixed. CodeQL, Docker/native checks, release eligibility and docs-only path behavior remain required. See [CI test partitions](https://github.com/jegr78/ctc-manager/blob/master/docs/ci-partitions.md) for inventory maintenance, measurement inputs and balancing.

Complete [PR #377 CI](https://github.com/jegr78/ctc-manager/actions/runs/42369985229) passed all 6,387 actual cases: 3,672 unit, 2,458 integration and 257 browser, with 93.91% line coverage and every required check green. Complete CI elapsed was 12:54; an earlier complete run on the identical source tree took 17:29, compared with serial 24:56. Summed CI runner minutes were 36:53 and 42:01, compared with serial 30:53. Separate CodeQL/migration jobs are excluded consistently from those sums. These individual observations meet the CI timing target, with higher runner use; they are not timing guarantees.

For a needed local filesystem-sensitive check, use an ignored private temporary directory:

```bash
mkdir -p -m 700 .test-feedback/tmp
CTC_TEST_TMP="$PWD/.test-feedback/tmp"
TMPDIR="$CTC_TEST_TMP" JAVA_TOOL_OPTIONS="-Djava.io.tmpdir=\"$CTC_TEST_TMP\"" ./scripts/test-feedback.py unit PickDeadlinePolicyTest
```

The Java property is inherited by Maven test forks. Temporary files and upload-swap targets must share a filesystem for the required atomic rename. The production guard also applies to synthetic test data.

### Browser caches and bounded Box feedback

[PR #378](https://github.com/jegr78/ctc-manager/pull/378) is merged. Browser cache keys use the resolved matching Playwright/driver/driver-bundle versions, OS release and architecture, with separate browser sets for CI and release. Docker installs and smoke-tests Chromium before copying the application JAR. The measured cold application image took 306.302 seconds; the application-only rebuild took 85.058 seconds with that stage cached. A dependency-change probe correctly reran browser installation. Final-source Docker/native acceptance is green.

Final reviewed [CI 42377517177](https://github.com/jegr78/ctc-manager/actions/runs/42377517177) passed all 6,389 actual cases: 3,674 unit, 2,458 integration and 257 browser, with no failures/errors/skips and 93.90% line coverage. Coverage, static/security, CodeQL, Docker/native and migration checks all passed. Complete elapsed time was 14:44 versus serial 24:56; summed CI runner use was 36:54 versus 30:53. These individual observations include setup/scheduling and consistently exclude separate CodeQL/migration workflows from the runner sum.

The owner moved the main load to CI on 2026-11-07. The local full run was stopped, not reported as passing or as a full-build timing. Routine full Box builds and the old below-45-minute local-full target are withdrawn for this workflow. A bounded real check passed 26 pure unit cases across two classes in 6.649 seconds, both on fork 1, using 512-MiB test and 256-MiB Maven heap requests. All 24 lightweight workflow fixtures passed. Heap requests are not host-wide limits. Focused integration/browser modes require explicit associated unit selectors; empty/whitespace/separator-only input cannot silently start the full unit suite.

The separate CPU/RAM-limit installation remains outside this change. Run checks in the normal execution context, respect installed limits, and do not use detached services/scopes to bypass them. No deployment or owner-database changes were made. The Build performance initiative #369 and all its children are complete.

## Git Workflow

### Branch Strategy

- **Default branch:** `master`
- **Feature branches:** `feature/<short-description>`
- **Fix branches:** `fix/<short-description>`
- Always branch from `master`

### Pull Request Flow

1. Create a feature branch:
   ```bash
   git fetch origin && git switch -c feature/my-feature origin/master
   ```

2. Implement changes, then run a focused local check:
   ```bash
   ./scripts/test-feedback.py unit PickDeadlinePolicyTest
   ```

3. Commit with a descriptive Conventional Commit message:
   ```bash
   git add <files>
   git commit -m "fix(scope): describe the change"
   ```

4. Push and create a PR:
   ```bash
   git push -u origin feature/my-feature
   gh pr create --assignee jegr78
   ```

5. After CI passes, merge with squash:
   ```bash
   gh pr merge --squash
   ```

6. Clean up:
   ```bash
   git switch master && git pull && git branch -d feature/my-feature
   ```

### CI Checks

After creating a PR, verify the CI build:

```bash
gh run list --branch feature/my-feature
gh run view <run-id>
gh run view --log-failed    # If CI fails
```

PRs must have a green CI build before merging.

## Documentation Updates

When adding a new feature, update all relevant documentation:

1. **CLAUDE.md** -- Project instructions for AI-assisted development
2. **README.md** -- User-facing project overview
3. **Wiki** -- Detailed documentation pages (this wiki)

## Daily dependency and security checks

Renovate may propose updates every day, including major versions. It has no hourly or concurrent PR limits and requires no dashboard approval for majors. Major upgrades remain reviewed PRs. Existing patch automerge requires successful checks. The hosted Renovate service controls actual execution times.

CodeQL runs daily at 02:00 UTC. Scheduled and manual scans fail for any open, undismissed HIGH or CRITICAL finding. Push and PR scans retain their new-finding baseline checks. API failures fail the gate.

The Dependency Security workflow submits the resolved Maven dependency graph, including transitive libraries, to GitHub after relevant trusted master pushes and daily at 01:30 UTC. Dependabot alerts and security updates use that graph. Renovate OSV checks supplement it for supported direct Maven dependencies.

The production MariaDB reference includes a version tag and immutable digest so Renovate can propose database updates. Deployment still selects an exact release. Database-major transitions require an explicit migration procedure.

The first successful graph submission on 2026-10-31 increased the recorded Maven inventory from 50 to 197 packages. Both the trusted push and manual Dependency Security runs passed. GitHub reported no open Dependabot alerts after submission.

The first separate manual CodeQL scan passed with the all-open HIGH/CRITICAL gate. Run it after an active push analysis finishes because both share the same workflow concurrency group.
