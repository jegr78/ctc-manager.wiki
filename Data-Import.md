# Data Import

The data import system allows importing race results from CSV files or Google Sheets scorecards.

## Import Flow

```
Select Season
  → Select Matchday (or create inline)
    → Select Import Type (Regular / Playoff)
      → Select Source (CSV / Google Sheets)
        → Upload/Configure
          → Preview results
            → Execute import
```

Execute is all or nothing. A parse error in any row, an unknown team, an existing match without
**Overwrite**, a driver that cannot be assigned, or a matchday of another season rejects the whole import. The message lists every
detected error and the database stays unchanged, including races an overwrite would have replaced.

Imported results are scored with the points table of their matchday's phase. A playoff import that
names its matchday by label finds or creates that matchday in the playoff phase, so its races are
scored and ranked as playoff races. A phase without a race scoring rejects the import.

The import also checks its target before it writes anything. A playoff matchup must belong to the
selected season, and its two teams must be the teams on every scorecard. A selected matchday must lie in
the matchup's playoff phase. A playoff matchday is only accepted together with its playoff matchup.
Every scorecard of a playoff import lists exactly the matchup's two teams, and a sub-team counts for its
parent team. **Overwrite** never replaces the races of another playoff matchup on the same matchday.

Scorecards of the same two teams on one matchday form one pairing, whichever team block comes first.
The first race decides the pairing's home team; a later race that lists the teams the other way round is
stored as a reversed race. A re-import in either block order counts as the existing pairing, both for the
duplicate warning and for **Overwrite**.

Configured category races keep their stable race ID, frozen pool entry, concrete car, settings
and effective home team during an overwrite. A single saved race retains its ownership even
when incoming team blocks are reversed. Multiple configured races require an unambiguous
one-to-one mapping through distinct effective home teams and equal race counts. Incomplete or
ambiguous category history rejects the entire import before any deletion or driver creation.
See [Season car pools](Season-Car-Pools) for selection and consumption rules.

## CSV Import

### Supported Format

| Column | Description | Example |
|--------|-------------|---------|
| Team | Team name | CTC Alpha |
| PSN ID | Driver's PlayStation Network ID | RacerX_99 |
| Position | Finishing position (1-based) | 3 |
| Quali | Qualifying position (1-based) | 1 |
| FL | Fastest lap flag (1 = yes, 0 = no) | 0 |

Every qualifying position belongs to one driver. The import rejects a scorecard with a shared qualifying
position, a blank PSN ID or one driver listed twice, also under an alias, before it writes anything.

### Supported Separators

- Comma (`,`)
- Semicolon (`;`)
- Tab

### Example CSV

```csv
Team,PSN ID,Position,Quali,FL
CTC Alpha,RacerX_99,1,2,1
CTC Alpha,SpeedDemon,4,1,0
CTC Bravo,NightRider,2,3,0
CTC Bravo,TurboKing,3,4,0
```

## Google Sheets Import

### Scorecard Format

The Google Sheets scorecard uses a two-team-block layout with a variable number of drivers per team:

```
| Team A Name |          |       |    |    |
| PSN ID      | Position | Quali | FL |    |
| Driver1     | 1        | 2     | 1  |    |
| Driver2     | 4        | 1     | 0  |    |
|             |          |       |    |    |
| Team B Name |          |       |    |    |
| PSN ID      | Position | Quali | FL |    |
| Driver3     | 2        | 3     | 0  |    |
| Driver4     | 3        | 4     | 0  |    |
```

The import accepts only scorecards the result editor would accept, and rejects the whole import otherwise:

- exactly two team blocks, each resolving to a team of the target season
- positions 1 to 12, each finishing position and each driver at most once
- at most one fastest lap

### Rosters and guests

A driver without a roster place in the season gets one with the team they drove for. The import never moves a driver who is already rostered. When a rostered driver starts for a team of another organisation, the lineup row is marked as a guest start; the roster stays as it was.

Overwriting an existing result reuses the races of that match by home team, so their schedule and race setup stay. A playoff matchup whose races lie outside the import target rejects the import.

### Service Account Setup

1. **Create a Google Cloud project** in the [Google Cloud Console](https://console.cloud.google.com/)
2. **Enable the Google Sheets API** (APIs & Services -> Library -> Google Sheets API)
3. **Create a Service Account** (APIs & Services -> Credentials -> Create Credentials -> Service Account)
4. **Download the JSON key file** and configure its path in application properties
5. **Share the spreadsheet** with the service account email address (read access)

### URL Input

Paste the full Google Sheets URL. The system extracts the spreadsheet ID and reads the scorecard via the Sheets API v4.

## Fuzzy Driver Matching

When importing results, the system matches PSN IDs to existing drivers using a multi-step strategy:

| Step | Method | Match Condition |
|------|--------|----------------|
| 1 | Exact match | PSN ID matches exactly |
| 2 | Case-insensitive | PSN ID matches ignoring case |
| 3 | Levenshtein distance | Similarity >= 80%; proposed only |
| 4 | New driver | No match found, creates a new driver record |

A suggested match from step 3 starts without a selection. Confirm the suggested driver or choose **Create new driver**; the import does not run until every suggestion has a decision. A PSN ID that appears in several races needs the same decision in each of them, otherwise the import is rejected.

The lineup stores the PSN ID of the file when it is an alternative ID of the driver, so the match shows it. An overwriting import keeps the ID chosen for the match when the file only names a similar one. See [PSN ID in a match](Features#psn-id-in-a-match).

## Driver Sheet Import

The driver import reads a Google Sheet with one tab per season. Use the link of the original spreadsheet; a published link is rejected.

- The header decides which columns hold the nickname and the alternative PSN IDs, because older tabs keep a rating in the fourth column
- A nickname is filled only while it equals the PSN ID. The newest imported tab wins
- An alternative ID that belongs to another driver, or that has its own row in the tab, is reported and never moved
- An accepted suggestion for a similar name keeps the driver's PSN ID and adds the one from the sheet as alternative ID. Without a decision the import creates a new driver

After the import, **Find duplicates** on the driver page shows profiles that may belong to the same person.

## Playoff Import

- Select "Playoff" as the import type
- Choose the target playoff round and matchup
- Same CSV/Sheets format as regular imports
- Results are linked to the playoff matchup instead of a regular matchday

## Matchday Inline Creation

The matchday dropdown in the import form supports creating a new matchday directly without leaving the import flow. This allows quick imports when the matchday does not yet exist. In a phase with groups the page links to the matchday form instead, because the matchday needs a group.
