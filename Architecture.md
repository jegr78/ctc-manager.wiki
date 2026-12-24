# Architecture

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Java 25 |
| Framework | Spring Boot 4.x |
| Build | Maven |
| Admin UI | Thymeleaf (server-side rendering) |
| Database | MariaDB (prod/local/docker), H2 in-memory (dev) |
| Migrations | Flyway |
| Unit Tests | JUnit 5, Mockito |
| E2E Tests | Playwright, Jsoup |
| External API | Google Sheets API v4 |

## Package Structure

```
org.ctc
├── admin          # Admin controllers, form DTOs, admin services and validation
├── backup         # ZIP backup export, preview and replace-all restore
├── dataimport     # CSV/Google Sheets scorecard import, fuzzy driver matching
├── discord        # Bot gateway, /picks, /lineup, /incidents, /stats, posts and webhooks
├── domain         # JPA entities, repositories and services (scoring, standings, picks, lineups, incidents, stats)
├── gt7sync        # GT7 car/track sync and track environment metadata
├── integration    # Outbound policy shared by external clients
├── media          # Image downloads, galleries and car cutouts
├── racecast       # racecast league service API and kept broadcast graphics
├── sim            # Matchday simulation for the sim profile
├── sitegen        # Static site generation and Pages publication
├── trailer        # Matchday trailer rendering
└── util
```

## Data Model

### Core Racing Hierarchy

```
Season
 └── SeasonPhase (REGULAR, PLAYOFF, PLACEMENT; race and match scoring)
      ├── SeasonPhaseGroup
      ├── Matchday (shared by the groups; per group only in Swiss phases)
      │    └── Match (home team vs away team, walkover, tie-break winner)
      │         └── Race (leg: track, car, settings)
      │              ├── RaceResult (per driver: position, quali, fastest lap)
      │              └── RaceLineup (driver, team, guest flag, PSN ID in this match)
      └── Playoff
           └── PlayoffRound
                └── PlayoffMatchup (team vs team, legs are Races)
```

### Teams and Drivers

```
Team
 └── Team (sub-teams, self-referencing parent organisation)

Driver (PSN ID, nickname, alternative PSN IDs)
 └── SeasonDriver (driver ↔ season roster place with team)

SeasonTeam (team ↔ season, with successor)
```

`RaceLineup` is the source of truth for who drove for which team in a race. `SeasonDriver` is the roster and the fallback for seasons without races. A start for a team of another organisation is a guest row.

### Supporting Entities

| Entity | Purpose |
|--------|---------|
| `Car` | Gran Turismo car master data (name, manufacturer, GT7 ID, image) |
| `Track` | Gran Turismo track master data (name, GT7 ID, image) |
| `RaceAttachment` | Files or links attached to a race |
| `AttachmentType` | Enum: FILE, LINK |
| `SeasonFormat` | Enum: LEAGUE, SWISS |

### Entity Relationships

```
Season ──1:N──> SeasonPhase ──1:N──> Matchday ──1:N──> Match ──1:N──> Race
SeasonPhase ──1:N──> Playoff ──1:N──> PlayoffRound ──1:N──> PlayoffMatchup ──1:N──> Race
Season ──1:N──> SeasonDriver ──N:1──> Driver
Season ──1:N──> SeasonTeam ──N:1──> Team
Race ──N:1──> Track
Race ──N:1──> Car
Race ──1:N──> RaceResult ──N:1──> Driver
Race ──1:N──> RaceLineup ──N:1──> Driver, Team
Race ──1:N──> RaceAttachment
Team ──1:N──> Team (sub-teams)
```

## Spring Profiles

| Profile | Database | Port | Purpose |
|---------|----------|------|---------|
| `dev` | H2 in-memory | 9090 | Development, tests |
| `dev,demo` | H2 in-memory | 9090 | Like dev, auto-imports all GT7 cars and tracks with images |
| `local` | MariaDB (localhost) | 9091 | Local MariaDB development |
| `docker` | MariaDB (container `db`) | 8080 | Docker Compose deployment |
| `prod` | Cloud DB (env vars) | 8080 | Production deployment |

## OSIV (Open Session in View)

OSIV is **intentionally enabled** (`spring.jpa.open-in-view=true`). The Hibernate session stays open until the HTTP request completes, allowing Thymeleaf templates to render lazy-loaded entity fields without requiring eager fetching or DTOs for every view. This is the correct approach for a server-side rendered admin application.

## Scoring System

### Race Points (by finishing position)

| Position | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th | 9th | 10th | 11th | 12th |
|----------|-----|-----|-----|-----|-----|-----|-----|-----|-----|------|------|------|
| Points   | 20  | 17  | 14  | 12  | 10  | 8   | 7   | 6   | 5   | 4    | 3    | 2    |

### Bonus Points

| Category | 1st | 2nd | 3rd |
|----------|-----|-----|-----|
| Qualifying | 3 | 2 | 1 |
| Fastest Lap | 2 | - | - |
