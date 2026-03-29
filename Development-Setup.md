# Development Setup

## Prerequisites

| Requirement | Version |
|-------------|---------|
| JDK | 25+ |
| Maven | 3.9+ (or use included `mvnw` wrapper) |
| Docker | Optional, for local/production deployment |
| `gh` CLI | For GitHub PR workflow |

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

```bash
./mvnw verify
```

Runs all unit tests, integration tests, and verification checks.

## Git Workflow

### Branch Strategy

- **Default branch:** `master`
- **Feature branches:** `feature/<short-description>`
- **Fix branches:** `fix/<short-description>`
- Always branch from `master`

### Pull Request Flow

1. Create a feature branch:
   ```bash
   git switch -c feature/my-feature master
   ```

2. Implement changes, then run tests:
   ```bash
   ./mvnw verify
   ```

3. Commit with a descriptive German commit message:
   ```bash
   git add <files>
   git commit -m "Beschreibung der Aenderung"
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
