# CTC Manager Wiki

**Community Team Cup** — Gran Turismo Racing League Manager

CTC Manager is a Spring Boot 4.x administration application for managing a Gran Turismo team-vs-team racing league across multiple seasons. It handles season management, race result import, standings calculation, playoff brackets, and generates a static website for GitHub Pages.

## Quick Links

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | Tech stack, package structure, data model, profiles, scoring |
| [Development Setup](Development-Setup) | Prerequisites, commands, Git workflow |
| [Features](Features) | Seasons, races, teams, drivers, standings, playoffs, Swiss pairing |
| [Data Import](Data-Import) | CSV and Google Sheets import, fuzzy driver matching |
| [Tyre selections](Tyre-Selections) | Racing/Sports families, explicit One-Make permissions and dry mandatory compounds |
| [Season car pools](Season-Car-Pools) | Seasonal car pools, One-Make definitions and frozen membership |
| [Season lobby rules](Season-Lobby-Rules) | Season presets, home-selected start type and race slipstream |
| [Season rule documents](Season-Rule-Documents) | Configure and publish each season's Rulebook and Racing Etiquette links |
| [Info graphics](Info-Graphics) | Quick Facts and race-day cheat sheets per season, for Discord, racecast and the website |
| [Phase tie-break](Phase-Tie-Break) | Award tied matches to the team whose driver wins the race, with TIE-BREAK markers on views and graphics |
| [Team penalty points](Team-Penalty-Points) | Per-race penalty offsets, corrections and official team scores |
| [Driver disqualifications](Driver-Disqualifications) | DSQ corrections, preserved bonuses and effective classification |
| [Backup & Restore](Backup-and-Restore) | Database export/import, schema versioning, recovery |
| [Data Audit](Data-Audit) | Read-only check of historical data for inconsistencies |
| [Discord Integration](Discord-Integration) | Per-match channels, private team picks and management review, confirmed publication, forum threads and pre-flight gates |
| [Incident Reporting](Incident-Reporting) | Private reports, permanent case history, explicit steward rulings and verified delivery recovery |
| [racecast](racecast) | Keys for racecast broadcasts and the match reference that loads a pairing's races |
| [Live scoring](Live-Scoring) | Provisional positions and points during a race, from telemetry or entered by hand, with a public live page |
| [Matchday simulation](Matchday-Simulation) | Local acceptance run of a whole matchday against a Discord stand-in |
| [GT7 Sync](GT7-Sync) | Car and track scraping from gran-turismo.com |
| [Matchday trailer](Matchday-Trailer) | Render the YouTube trailer of a matchday or playoff round, with music library and car cutouts |
| [Social media share kit](Social-Media-Share-Kit) | Graphics in 16:9 and 4:5 with proposed post texts for manual social media posts |
| [Static Site Generation](Static-Site-Generation) | GitHub Pages output, generated pages |
| [Docker](Docker) | Local and production Docker Compose setups |

## At a Glance

- **Tech:** Java 25, Spring Boot 4.x, Thymeleaf, MariaDB/H2, Flyway
- **Admin UI:** Server-side rendered with Thymeleaf
- **Data Import:** CSV files or Google Sheets scorecards
- **Output:** Static HTML site for GitHub Pages
- **Deployment:** Docker Compose (local or production)
