# Features

## Seasons

- [Tyre selections](Tyre-Selections) allow Racing or Sports for explicit CTC 2027 One-Makes, with one family per race and dry mandatory subsets.
- [Season lobby rules](Season-Lobby-Rules) preserve previous seasons and enable the confirmed 2027 start/slipstream choices and Flag Rules. Qualifying remains ten minutes.
- [Info graphics](Info-Graphics) hold a season's text slides such as Quick Facts and the race-day cheat sheets, rendered in the broadcast design and posted to Discord, racecast and the website on request.
- [Season rule documents](Season-Rule-Documents) provide separate optional HTTPS Rulebook and Racing Etiquette links for every season and its archived pages. Saving configuration and publishing the generated snapshot remain separate actions.

- **League format:** Traditional league with all teams competing across matchdays
- **Swiss format:** Swiss-system tournament with automatic pairing (see [Swiss Pairing](#swiss-pairing))
- Each season has eligible cars and tracks. [Season car pools](Season-Car-Pools) support fixed cars or named category entries with combined clauses and exact frozen membership. Race setup selects one member car and consumes the whole entry for its effective home team. Admin summaries, public matchdays and settings graphics show both the concrete car and saved entry label
- **Race distance:** a season states its races in laps (the default) or minutes. The race form, setup graphics, trailers and picks use that unit. A change keeps the stored numbers. The lobby settings graphic names the GT7 room mode to match: "Practice / Qualifier / Endurance Race" for minutes, "Practice / Qualifier / Race" for laps. Custom settings templates show the distance with its unit through `raceDistance`, custom lobby templates show minutes through `v.timeLimit`
- **Title:** graphics, trailers, `/stats` and career pages use the season description when it names the year, such as "Season 1 - 2023". Otherwise they use the name with its year
- Season drivers are assigned to teams per season via `SeasonDriver`
- A team can leave a season once it holds no place in any of the season's phases and nothing in the season references it: no match, lineup, season driver, playoff place or team replacement. Other teams do not block it. When the last sub-team leaves, its parent leaves too, unless the parent is still referenced

## Matchdays

- A season is divided into matchdays (race days)
- Each matchday contains one or more races
- Race lineups define which drivers from each team compete. The matchday page shows per match how many races have both lineups, such as "Lineups 1/2", and links to the first race without one. A match with only a quick score needs no lineup
- In a phase with groups, all groups share one matchday. The group of a match comes from its teams, and the standings of a group count the matches of its teams. A match needs two teams of one group, and the forms offer only the teams of the phase
- The pages of a match, race and matchday show phase, matchday and group. Matchday graphics show every pairing with its group; each graphic is also available for a single group
- Settings, lobby settings, lineup, provisional and race result graphics name matchday, group and race number below the title, such as "MD 1 · Group 1 · Race 2". The group appears only in a phase with groups, the number only when a match has several races. Match result graphics name matchday and group
- The races of a match are numbered only when it has several. A match or final with one race shows no "Race 1", on pages, graphics, trailers, Discord and racecast. A playoff matchday is called "Final", and with two races "Final - Race 1" and "Final - Race 2"
- The stream overlay names matchday, group and race number in its bottom bar. The yellow panel stays empty: racecast writes the session there, such as Qualifying or Race. The bar covers the GT7 HUD, so a custom template should keep its position, size and slant
- A match can move to another matchday of its phase together with its races, lineups and results. Picks, incidents, penalties, disqualifications, published settings and a Discord channel keep it in place
- Swiss phases with groups keep separate rounds per group, because each group advances on its own

### Power Rankings

- A season has a stand for Pre Season, every matchday and every round of its playoffs and placement brackets. Open a stand from the list or move with the arrows
- Sort the teams with the buttons or by dragging, change ratings if needed, then use **Save Rankings**. Downloading the PNG or preparing social media saves too. Every stand can be opened and changed again later
- Each stand has its own team ratings. A matchday means the state after it. Pre Season holds the ratings the teams start with, and a team that joins later gets its own at the stand before. The season page only shows ratings
- A stand that is not saved yet starts with the order and ratings of the stand before it, Pre Season with the order of the ratings
- Team cards show points, record and rating of the same moment. Settings and lineups of MD 2 use the ratings after MD 1, results of MD 2 those after MD 2
- Each stand shows the teams of its time. A replaced team stays up to the last matchday it played, then its successor takes its place
- The subtitle is the name of the stand unless you enter another one. Discord posts of a matchday and racecast use the rankings of that matchday

### Position and record in graphics

- Overview, pairings, schedule, settings, lineup and overlay graphics show position and record from the table before their matchday. You can generate them again after later results.
- The matchday results graphic includes its own matchday.
- Before the first result, position and record stay empty. A bye alone does not count as a result.
- "Before" follows the **Sort order** of the matchdays. A new matchday gets the next free number, and two matchdays of a phase cannot share one. The Data Audit lists older ones that do.
- Settings and lineup graphics show both team cards with points and record before the matchday, race and match results with those after it. Every team needs a generated card once; the graphics fill in the figures themselves. A card starts the season with 0 points and 0 - 0 - 0.
- A match without driver results shows its quick score in the match result graphic.
- Playoff graphics show the seed. Standings graphics show the current table.
- **Tools → Team Cards** offers the current table or "Before Matchday N" under **Points and record**. Cards of a matchday are rendered when you download them, so a corrected result needs no new card. The Discord team cards post shows both teams before their matchday.
- **Standings** lead from matchday to matchday with the previous and next links, or directly through "After Matchday N". Team standings and driver ranking stop at that matchday. When byes of later matchdays already count, the current table follows as "Current table". The public website has the same pages for the team standings after the next publication.

## Teams replaced during a season

When a team takes over another team's place, the season keeps both. The phase roster lists the replaced team below its successor with "Replaced by X from date" and locks it. Races and lineups keep the original team; the standings count its results for the successor.

## Entering a season by hand

1. Create the season with its phases, groups, teams and drivers. Register the replacement of a team on the season page.
2. Create one matchday per race day. All groups of a phase share it; only a Swiss phase with groups asks for the group.
3. Create the matches and their races.
4. Save the lineup of each race. The lineup of a sub-team also offers drivers registered for the parent team.
5. Enter the results. The results page asks for the lineup first when none is saved.

## Time progression

The race editor distinguishes **Equal Conditions** from a numeric multiplier.
For Equal Conditions, select that mode and leave the multiplier empty. Numeric
0 remains 0x, and existing numeric values such as 60 remain supported. Both the
settings and lobby-settings graphics show the chosen mode. Backup/restore retains
it; older backups without a mode remain numeric, with missing values incomplete.
Custom settings templates should use `timeProgressionDisplay` for a complete
mode-aware label. `timeProgressionMultiplier` remains available for numeric
custom templates. Lobby templates can use `v.equalConditionsMode` for the On/Off
indicator and `v.timeSpeed` for the mode-aware time-progression label.

## Races and Results

[Team penalty points](Team-Penalty-Points) provide per-race net deductions with an official-score zero floor, immutable internal correction history and unchanged driver points.

- Each race is linked to a track and optionally to cars
- Race results record per driver: finishing position, qualifying position, fastest lap flag
- The results editor rejects shared finishing or qualifying positions, a second fastest lap and a driver entered twice. The form keeps what was typed
- **Clear score** on the match edit page makes a match with a quick score unplayed again
- A match may be saved before its opponent is known. Pages show "TBD", and results or a quick score need both teams. A team can have one bye and one match without an opponent per matchday
- Scoring is automatic based on the [scoring table](Architecture#scoring-system):
  - **Race points:** 20, 17, 14, 12, 10, 8, 7, 6, 5, 4, 3, 2 (positions 1-12)
  - **Qualifying bonus:** 3, 2, 1 (top 3)
  - **Fastest lap bonus:** 2 points
- The race form starts with 0 required pit stops, and an empty field is stored as 0. After a save, the message names everything a setup graphic or the trailer still needs
- Race attachments: upload files or add links (replays, screenshots, etc.)

## Teams and Sub-Teams

- Teams can have a parent-child hierarchy (e.g., "CTC Alpha" and "CTC Bravo" under "CTC")
- Sub-teams allow organizing larger communities into competitive units
- Each team competes as a unit in matchdays and playoffs
- **Brand Colors:** Primary, secondary, and accent color per team (Color Picker + Hex input)
- **Logo Upload:** Team logo stored via `FileStorageService`
- **SeasonTeam:** Per-season team data (rating, optional color/logo overrides)
- Sub-teams inherit colors and logo from their parent team via `getEffective*()` fallback

## Team Cards

- Generate 1080x1920px team card PNGs (Instagram Story format) from the admin UI
- **Design:** Gradient Fade — vertical gradient with team colors, rating circle, logo, points, and W-L-D record
- **Tool page** at `/admin/tools/team-cards`: season selector, card gallery with thumbnails, single/batch generation, PNG download, ZIP download
- **Rendering:** Thymeleaf HTML template → Playwright headless Chromium screenshot
- **Sandboxed renderer:** all graphics, custom templates included, render without JavaScript and without network access. Images and fonts must be embedded as `data:` URIs, and team names are HTML-escaped
- **Data sources:** Rating from `SeasonTeam`, points and record from `StandingsService`, colors/logo via `getEffective*()` fallback chain (SeasonTeam → Team → Parent Team)
- Requires Chromium installed via Playwright (see [Development Setup](Development-Setup#playwright-setup))

## Matchday Lineups

- Define which season drivers represent their team on a specific matchday
- Supports roster rotation across matchdays

### PSN ID in a match

Drivers change their PSN ID, also within a year. The race lineup offers every alternative PSN ID of a driver in the column **PSN ID in this match**, guests included.

- Without a choice, the match shows the current ID and follows later renames
- A changed ID applies to every race of the match that has the driver in its lineup. The next lineup of the match takes it over
- To choose an ID, the driver has to be in the lineup. Otherwise the save is rejected
- The race page, the results editor, lineup and result graphics, the public matchday page and the live page show the chosen ID. Rankings, profiles and `/stats` show the current one
- Graphics that already exist keep the earlier ID until you generate them again
- Lineup and result graphics show the driver's nickname below the ID. A driver without a nickname gets the shown ID there
- For a decided playoff matchup or a walkover you can still change the PSN ID of drivers in the saved lineup

## Drivers

- Identified by **PSN ID** (PlayStation Network) and an optional nickname
- Assigned to teams per season via `SeasonDriver`
- Driver profiles track participation across seasons
- **Alternative PSN IDs** hold earlier or other IDs of the same person. Imports and the search find the driver by them
- The driver list shows teams and alternative PSN IDs and filters by team. A parent team also finds the drivers of its sub-teams
- **Find duplicates** lists profiles with similar PSN IDs, nicknames or alternative IDs. It changes nothing; each pair opens the merge preview in either direction. Two drivers registered in the same season carry a warning
- Merging drivers keeps the PSN IDs chosen for matches and never sets one. Choose the former ID in the lineup where an old match should show it

## Standings and Rankings

### Season Standings
- Calculated from aggregated race results per team
- Updated automatically after each race result import
- Deleting a race, clearing its results, removing a scored guest from a lineup or merging drivers re-sums the match from its remaining races. A match without any scored race counts as unplayed again, not as a 0:0 draw
- A phase without match scoring still counts its games, wins, draws and losses but awards no match points. Without race scoring the phase accepts no race results; the results form says so

### All-Time Team Standings
- Sum every phase of every season: regular, placement and playoff
- A playoff matchup counts once it has a winner, as one game however many races it had. The winner gets the playoff phase's win points and the loser its loss points. Points for and against are the summed race points of all races
- A tie-break win counts as a win with the phase's full win points; see [Phase tie-break](Phase-Tie-Break)
- A bye is a win with 0:0 race points. A walkover credits the regular walkover score once and gives the forfeiting team no match points
- A running or reopened matchup does not count

### All-Time Driver Rankings
- Cross-season rankings based on cumulative driver performance
- Managed by `DriverRankingService`

### Buchholz Tiebreaker (Swiss Format)
- When teams are tied on points in Swiss format seasons, the Buchholz score (sum of opponents' points) is used as a tiebreaker
- Only opponents from the same phase count, and in a group view only opponents from that group. A placement or playoff match never changes a regular phase's Buchholz

## Playoffs

- Support for **2-team**, **4-team** or **8-team** brackets with one or two races per round
- **Placement matches:** beaten teams can play on for 3rd place or for every place, also in an existing bracket. In a bracket of eight, the winners of the second losers' round play for 5th and its losers for 7th place
- **Placement phase:** its own bracket starts at a lower place, such as 5th, for teams that missed the playoffs. Only the winner of a bracket for place 1 is champion
- **Best-of** format: each matchup consists of several races
- Bracket structure:
  - 8 teams: Round of 8 -> Quarterfinals -> Semifinals -> Final
  - 4 teams: Semifinals -> Final
- Bracket visualization in the admin UI
- Playoff results can be imported via the data import flow
- **Winner rules:** auto-determine needs results for every existing race. A race the round allows but nobody added is not needed. A manual winner who does not lead on points after every race (early completion, tie, adjudication) needs a reason, which the matchup shows. Race points stay unchanged
- **Decided matchups are locked:** results, lineups, races and imports of a matchup with a winner are rejected until it is reopened
- **Reopening** needs a reason and is blocked while a later matchup has results or a winner. It removes the advancement into the next round and the revoked team's lineups there, and keeps schedules and results. Every decision and reopening is kept in the matchup's decision history
- **Seeding freezes** once any matchup has results or a winner, and the seeding page then becomes read-only. Before that, an empty slot is cleared on save, and an all-empty save removes the seed numbers
- **Bye:** a matchup with a single team and no races can advance that team on a bye. It is rejected while an earlier matchup still feeds the open slot
- **Walkover:** a matchup with both teams and no results can be decided for the opponent of the team that forfeits. Reopening clears the bye or walkover
- **Tie-break:** a phase can award a tied pairing to the team whose driver wins the first race with results. Determine winner then decides tied playoff matchups itself; see [Phase tie-break](Phase-Tie-Break)

## Swiss Pairing

Use **Maintain round pairings** from the Swiss season overview, or **Maintain Swiss rounds** in a Swiss phase with League or Groups layout. Select the concrete group for a grouped phase. **Create round manually** records the actual historical opponents, home/away orientation and byes even while earlier rounds are unplayed. **Edit pairings** prefills an existing round.

Save the whole round together. A team place can occur only once; predecessor and replacement teams share that place. Missing participants remain visible. Previously played opponents and repeated byes show warnings but do not block historical entry. New or changed unprotected pairings use the configured alternating races; a bye has one race.

Pairings with results, quick scores, walkovers, lineups, picks, incident or penalty history, linked channels or recorded evidence are locked with a reason. Keep those rows unchanged and establish historical pairings before importing results. Concurrent changes require a reload. Saving a round does not open picks, publish announcements or regenerate later rounds. Data Audit reports invalid historical rounds without repairing them.

- Automatic round generation via `SwissPairingService`
- Pairs teams with similar point totals
- **Rematch avoidance:** teams that already faced each other are not paired again
- Each pairing gets the phase's configured number of races, every second race with home and away reversed. A bye stays a single race
- The next round needs an outcome for every pairing of the current one: a bye, a walkover, results or a score. A walkover pairing shows `w/o` and takes no quick score
- Generates balanced matchups for fair competition

## Cars and Tracks

- **Layout options:** Maintain ordered times of day and verified rain availability per concrete track layout. Discord uses configured times with a manual fallback for unverified layouts. Existing pick history remains unchanged. See [layout setup](GT7-Sync#layout-time-and-weather-options).

- **Master data:** Full GT7 car and track catalog (importable via [GT7 Sync](GT7-Sync))
- Official car categories and drivetrains, accepted model years and proposed-year evidence are editable per field. Manual overrides include explicitly unknown years
- [GT7 Sync](GT7-Sync) selects existing-car metadata updates separately from new imports, preserves identities/images/relationships, and requires fresh review when source or local data changes. Backup/restore keeps the metadata and review decisions
- **Season pools:** Configure fixed cars or combined category entries, preview local eligibility and freeze disjoint membership. Catalog changes preserve frozen choices. Native race setup and deterministic results overwrites retain the selected entry and concrete car; see [Season car pools](Season-Car-Pools)
- **Image upload:** Car and track thumbnails stored locally
- **Image galleries:** Each car and track editor keeps an ordered gallery of larger pictures. Upload several PNG, JPEG or WebP files (10 MB each) with a kind and optional label, move them up or down, or delete them. Cars with a GT7 ID can load all official GT7 car shots with one button. Tracks load their layout map from GT-Engine, singly or all at once from the track list, with the source credited. Graphics take the first picture of a kind. Cars can also hold a cutout, created automatically from the first studio image or uploaded as a PNG, see [Matchday trailer](Matchday-Trailer#car-cutouts). Deleting a car or track removes its gallery
- **Track short names:** An optional short name such as "SPA" (at most 30 characters) that the trailer shows large above the full track name
- **Music library:** MP3 files with title, artist and credit line for matchday trailers, under Tools > Music. Play a track in the list or edit its texts
- **Social media share kit:** Download matchday pairings as 16:9 and 4:5 graphics with proposed post texts for X, Bluesky, Facebook, YouTube Community and Instagram; see [Social media share kit](Social-Media-Share-Kit)
- **Matchday trailer:** Render a 1080p YouTube trailer of a matchday or playoff round with downloads for the video, the PNG layers and a suggested YouTube text; see [Matchday trailer](Matchday-Trailer)
- Cars linked to race results, tracks linked to races

## Data Audit

Detailed guide: [Data Audit](Data-Audit).

- Read-only check at `/admin/data-audit` for stale aggregates, duplicate or reversed pairings, phase and group inconsistencies, succession problems, playoff decisions and advancement, and ambiguous public URLs
- Every finding carries its evidence and review guidance, marked as reconstructible, needing a decision, or not inferable
- Seasonal pool checks report foreign references, invalid membership, overlaps and duplicate whole-entry use. Unknown car years are valid and not reported

## Race Attachments

- Attach files (screenshots, replays) or links (YouTube, Twitch) to any race
- Two attachment types: `FILE` (uploaded) and `LINK` (URL reference)
- Generated race graphics appear here with the time they were last generated on the race page. **Regenerate** on the race page replaces a graphic in place; a disabled button names what is missing
- Downloads carry the file extension
- Managed via `FileStorageService`

## Backup & Restore

> Available since v1.10. Detailed guide: [Backup & Restore](Backup-and-Restore).

- Full database backup/restore at `/admin/backup` — captures all 55 entity tables and referenced uploaded files into a single ZIP
- **Export:** streaming ZIP download (`ctc-backup-<ISO-instant>.zip`) with `manifest.json` (schema version + per-table row counts) + `data/<entity>.json` + `uploads/`
- **Import:** preview screen with row-count diff and schema-version check; replace-all transaction — database is only touched after explicit confirmation
- **Schema-version gate:** accepts schema versions 1 through 33 and rejects any other version with HTTP 400 before any DB write
- **Auto-backup-before-import:** every import is preceded by an automatic ZIP at `<import-backups-dir>/<timestamp>/auto-backup-before-import.zip`, retained for 24 hours along with the previous `uploads-old/` tree
- **Import lock:** while an import runs, every admin page shows a yellow read-only banner; concurrent writes are rejected with HTTP 503
- **Audit log:** every import is recorded in the `data_import_audit` table
- Operator runbook for manual recovery: [`docs/operations/import-runbook.md`](https://github.com/jegr78/ctc-manager/blob/master/docs/operations/import-runbook.md)

## Incident reporting

Prepare reporting from a regular match or playoff pairing through native management forms.
Explicit channel binding and future deadline confirmation precede reporting. Private `/incidents`
dialogs resolve current match roles, collect four source fields and require explicit confirmation.
Reporters can retrieve their own cases, edit or withdraw before cutoff. Permanent cases retain
their original race, creator, party, revisions and withdrawal history. Backups and the read-only
audit cover incident integrity. First submissions atomically request a detail-free public receipt. A bounded worker closes due
windows and recovers persisted work. Unknown sends require management reconciliation; restored
contexts pause external delivery. Active frozen cases receive linked match and private stewards discussions after cutoff, with
separately stored step outcomes, current permission checks and verified recovery. Long facts stay
complete and personal submitting-account metadata stays internal. Command registration and
activation are explicit operator actions. Native case details retain complete report and ruling
history. Management saves local drafts, previews and explicitly approves exact ruling versions
for the stored match incident thread. Corrections retain internal history and edit the known bot
post. Uncertain outcomes require verified review; rulings never change scores automatically.
Schema 11 preserves all evidence and requires fresh review after restore.
See [Incident reporting](Incident-Reporting).

[Driver disqualifications](Driver-Disqualifications) preserve the recorded position, remove race points and advance following drivers. Bonuses remain, and the separate team penalty total is entered manually. Native corrections keep immutable internal history; public results, graphics and rankings use the effective classification.

## Admin navigation

Ordinary links share the CTC palette across unvisited, visited, hover and keyboard-focus states. Entity names in frozen membership use the standard detail-link treatment; buttons and navigation keep their component styling.


## Team-only walkovers

Select the forfeiting team in the match editor. The winner receives the phase's race-position points for places 1 through 6 once per match. CTC Standard yields 81:0. Qualifying and fastest-lap bonuses do not apply.

A walkover gives neither team's drivers any points, appearances, wins, podiums or other individual credit. Existing driver results remain stored as historical evidence, but rankings and public driver profiles exclude them while the walkover applies. Clear the walkover to restore the ordinary result calculation where history protections permit it. New driver-result entry and imports require clearing the walkover first.

Admin views, public match pages, standings and result graphics use the same team score and retain the w.o. marker. Multiple races do not multiply it. Data Audit reports retained driver rows and conflicting saved totals without changing them. Previously generated images and published site snapshots require explicit regeneration and publication.

For playoff races, use the playoff matchup's walkover action. A regular pairing used as its historical anchor cannot receive another walkover. Historical conflicts remain visible in Data Audit. Final Discord posting is explicit and sends one team overview; provisional driver graphics are unavailable for walkovers.
