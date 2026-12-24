# Backup & Restore

> Available since v1.10. Accessible at `/admin/backup`.

## Overview

CTC Manager provides database backup and restore for admins. A backup captures all
48 operative entity tables (seasons, matchdays, races, results, drivers, teams, etc.) and the
referenced uploaded files, including logos, car/track images and saved race attachments, into a single ZIP. An import replaces the live
database in one transaction and accepts only supported backup schema versions.

The feature lives at `/admin/backup`. Every import is preceded by an automatic backup-before-import
ZIP stored at `<import-backups-dir>/<timestamp>/` for 24-hour manual recovery. The directory name is the import time plus the first eight characters of the audit id, so two imports in the same second keep separate archives.

## Export

![Backup page](https://raw.githubusercontent.com/jegr78/ctc-manager/master/.screenshots/77/01-backup-page.png)

1. Sign in to the admin area and click **Backup** in the sidebar — you land on `/admin/backup`.
2. Click **Export Backup**. A ZIP file (`ctc-backup-<ISO-instant>.zip`) is streamed to your browser
   immediately — no full-dataset buffering, so very large leagues download progressively.
3. Store the ZIP in a safe location. The ZIP layout is:
   - `manifest.json` (first entry) — schema version + per-table row counts + export timestamp.
   - `data/<entity>.json` files — one per entity, JSON-serialized via the dedicated `backupObjectMapper`.
   - `uploads/` contains files actually referenced by entities, including team/season logos, car/track images and FILE race attachments. Unreferenced generated files are not exported. Use the normal Generate Settings action so its PNG is saved as a race attachment.

## Import

![Preview screen](https://raw.githubusercontent.com/jegr78/ctc-manager/master/.screenshots/77/02-preview-screen.png)

1. On `/admin/backup`, choose your backup ZIP via **Import Backup** and submit. Archives may be up to
   4 GB (`app.backup.max-archive-size`). The import needs free space for several copies of the archive.
2. Review the preview screen: per-table row counts (current vs. backup), the schema-version match
   indicator, and the upload-file count. The database is NOT touched until you confirm.
3. Check the **I understand** confirmation and click **Execute Import**. The entire database is
   wiped and replaced inside a single transaction. The previous `uploads/` tree is preserved at
   `<import-backups-dir>/<timestamp>/uploads-old/` for 24-hour manual recovery.

While an import is in flight, every admin page shows a yellow read-only banner; any write attempt
on another admin page is rejected with HTTP 503 until the import completes.

A save that started before the import finishes first: the import waits up to 30 seconds
(`app.backup.writer-drain-timeout`) for such requests. If one is still running after that, the import
aborts before the auto-backup and before any table or upload changes, and asks you to try again.

![Read-only banner during import](https://raw.githubusercontent.com/jegr78/ctc-manager/master/.screenshots/77/03-import-banner.png)

## Schema Version

The backup format carries a `schema_version` integer (currently `30`). The import accepts versions
`1` through `30` and rejects any other version BEFORE any database write.

Every data file must hold exactly the rows the manifest announces for its table. A missing data file,
a manifest-only archive or a changed row count rejects the backup at preview and again before the
import wipes any table. The only permitted gaps are tables an older version did not export: a version `1` backup has
neither the Discord tables nor `site_slugs`, a version `2` backup has no `site_slugs`. The error names every table that does not match. An archive
with two entries of the same name is rejected as unsafe.

Versions 1 through 3 may omit the three season car pool files and default missing season fields
to fixed cars and draft state. Schemas 4 and later require those files even when empty. It preserves entry,
clause and member IDs, frozen mode/state and saved race references. Restore never reevaluates
membership against the current car catalog.

Preflight checks complete category selections, same-season ownership, frozen membership, byes
and duplicate entry use by the effective home team before replacing data. Malformed scalar fields
and duplicate IDs fail immediately. Schema 4 retains at most 100,000 compact reference rows;
archives exceeding that validation budget are refused before replacement. Legacy fixed-only rows
are validated without retention. See [Season car pools](Season-Car-Pools).

Schema 5 also retains confidential-pick aggregates, immutable revisions and management decisions,
including original receipts, target identities and deadline overrides. Versions 1 through 4 may omit
these three history tables and default absent collection/enrollment flags to false. Private-history
validation checks typed payloads, references, sequential versions, replayed state and pending
reservations before replacing data, with a 100,000-value validation budget. Byes do
not consume car or track choices.

Schema 6 also stores exact season/team/guild/channel bindings. Versions 1 through 5 may omit the
binding file and restore without channel grants. Preflight checks binding references, numeric IDs,
team/channel scope uniqueness and shared match-channel conflicts. A committed restore invalidates
pending interaction generations, so members must start their interaction again.

Schema 7 retains immutable publication attempts and confirmed field masks. Versions 1 through 6
may omit both publication files. Restore preserves exact captured content, unresolved deliveries
and season catalog memberships without querying Discord or resending messages. Legacy-only
publication receipts do not activate the private-archive gate.

The delivered confidentiality capability supports valid private-history archives under the complete
preflight and writer-admission rules. Invalid ownership, history pointers and publication evidence
are rejected before any wipe. Disabling the Gateway does not clear immutable history. Schema 22
drops the season and race activation flags; restore ignores them in schemas 5 through 21.
Restored sessions are invalidated; reconnecting never registers commands or resends public outputs.
Follow the [operator rollout checklist](Discord-Integration#operator-rollout-checklist) before accepting real submissions.

Schema 8 adds five permanent incident tables for canonical contexts, reporting windows, cases,
revisions and events. All five files are required even when empty. Versions 1 through 7 restore
without incident records or invented windows. Preflight verifies exact ownership, original party
snapshots, sequential immutable decisions and cutoff evidence before replacing live data. Preflight
enforces the archive's existing per-entry limits and a 100,000-reference budget.
No restore sends incident messages. See [Incident reporting](Incident-Reporting).

Schema 9 adds incident delivery operations with exact immutable revision references, operation
identifiers, claims, known failures, uncertain outcomes and confirmed message identities. Schema 8
may omit this file. Restoring any reporting window persistently pauses external delivery, even for
new work later queued in that context. Historical review reasons remain stored, but operational
review grants are excluded from export and reset on import. Review every unresolved operation
against Discord and explicitly resume the context before external work can continue. Preflight
rejects forged pause/review fields and foreign revision or destination references before wipe.

Schema 10 adds permanent incident thread-publication mappings and the explicit private stewards
parent, staff-role allowlist and forum-tag configuration. All 43 entity tables round-trip. The
archive preserves original facts, immutable revision ownership, each successful starter/message
and both thread identities. Preflight rejects contradictory destinations, source/chunk counts,
step order, reused remote identities and forged operational approvals before any wipe. The
read-only Data Audit applies the same consistency rules without repairing evidence.

Schemas 1 through 9 invent no thread mapping. Every restored context stays paused and previous
operational review grants reset. Each later disclosure step needs fresh remote proof, including
work that may have happened after the backup point. A current case marker with conflicting
remotely published facts remains unresolved. See [Incident reporting](Incident-Reporting) for
known-ID adoption, bounded active/archived searches and resumption controls.

Schema 11 adds ruling aggregates, immutable ruling revisions and exact publication attempts.
All entity tables round-trip, including prior confirmed text, known bot-message IDs, uncertain
corrections and internal management attribution. New disclosures retain their captured pairing
and concrete race/leg captions. Schemas 1 through 10 invent neither ruling history nor captions.
Preflight validates current and historical confirmation pointers, exact payloads/nonces and
reserved incident-message identities before wipe. Restored contexts stay paused; unresolved
ruling work needs fresh remote review before resumption. Previous operational grants reset.

The schema version is bumped manually when the on-disk wire shape changes incompatibly (added /
removed / renamed entity fields, FK changes).

## Recovery

If an import fails or you need to revert to the pre-import state:

1. The pre-import automatic backup is at `<import-backups-dir>/<timestamp>/auto-backup-before-import.zip`.
2. The previous `uploads/` tree is at `<import-backups-dir>/<timestamp>/uploads-old/`.
3. `<import-backups-dir>` is `data/<profile>/import-backups/` on a host JVM and `/app/data/import-backups/` (volume `ctc-data`) in a container.
4. Both are retained for 24 hours. Step-by-step recovery is documented in the operator runbook:

[`docs/operations/import-runbook.md`](https://github.com/jegr78/ctc-manager/blob/master/docs/operations/import-runbook.md)

The runbook covers: re-importing the pre-import auto-backup, manually restoring the `uploads-old/`
tree, and verifying integrity via the `data_import_audit` table.

## Screenshots

All screenshots are stored in the main repository under `.screenshots/77/` and embedded here via
stable `raw.githubusercontent.com/jegr78/ctc-manager/master/` URLs:

- [01-backup-page.png](https://raw.githubusercontent.com/jegr78/ctc-manager/master/.screenshots/77/01-backup-page.png)
- [02-preview-screen.png](https://raw.githubusercontent.com/jegr78/ctc-manager/master/.screenshots/77/02-preview-screen.png)
- [03-import-banner.png](https://raw.githubusercontent.com/jegr78/ctc-manager/master/.screenshots/77/03-import-banner.png)

The wiki repo does NOT carry binary screenshot copies — the URLs point at the main repo's master
branch, so when screenshots are re-captured in a future phase, this wiki page auto-updates without
any wiki-side change.


## Team penalty revisions

Schema 13 adds immutable team penalty corrections with captured race, pairing and participant identity. Restore validates the complete revision sequence, full nonnegative penalty totals, current context and correction metadata before any wipe. Schemas 1 through 12 may omit `race-penalty-revisions.json` when they declare no such rows. Older schemas cannot carry penalty history. See [Team penalty points](Team-Penalty-Points).

Schema 14 retains the explicit season lobby profile, start type and race slipstream in settings, confidential selections and immutable publication captures. Archives through schema 13 normalize absent fields to the previous profile, checked grid start and Real slipstream without changing legacy hashes, masks, request manifests or template evidence. Current archives require known explicit choices and owning-profile consistency before wipe. See [Season lobby rules](Season-Lobby-Rules).

## Regular-season walkover markers

Backups preserve the forfeiting team and the match's saved scores. New exports store the team UUID. Imports also accept the older embedded-team reference, reading only its ID and retaining the canonical team-table data. Missing or null markers remain supported for old archives. Every supported archive version rejects malformed references, a nonparticipant or missing team, and a bye carrying a walkover before any live-data wipe. Ordinary valid walkovers do not prevent a penalty backup from being restored.

Schema 15 adds typed Racing Intermediate/Wet availability and Sports compounds. Mandatory tyres remain dry available subsets; Sports requires the captured CTC 2027 profile and the saved explicit One-Make with its concrete car. Native settings, revisions, corrections and publication captures are checked before wipe at preview and execute. Schemas 1 through 14 keep the original typed RS/RM/RH array contract; historical native wet-tyre text remains valid. Restore preserves exact legacy text, receipts, fingerprints, confirmed masks, hashes and frozen template/request bytes. See [Tyre selections](Tyre-Selections).

## Driver disqualifications

Schema 16 adds typed driver DSQ flags and immutable result-specific history as the 48th table. Preview and execute validate flags, current result/driver and pairing ownership, unique race/driver results, revision/state chains and exact microsecond timestamps before any wipe. Schemas 1 through 15 default missing flags to false and may omit the empty history file. They cannot carry DSQ state or history. Restore keeps recorded positions, points, private reasons, actors, fingerprints and timestamps without recalculation or publication changes. See [Driver disqualifications](Driver-Disqualifications).


## Season rule documents

Schema 18 preserves each season's optional Rulebook and Racing Etiquette URLs. Native editing,
archive staging, execution and generation use the same HTTPS validation. Schemas 1–17 restore
absent/null links without adopting another season's documents; undeclared non-null document
fields are rejected. See [Season rule documents](Season-Rule-Documents) for configuration and
stable historical document versions.

## Track layout metadata

Schema 19 preserves the ordered time-of-day labels, explicit rain capability and metadata version
for each concrete track layout. All 48 exported entity tables remain. Archives through schema 18
default these fields to empty times, unknown rain and version zero. They cannot silently carry
non-default undeclared layout metadata. Invalid current metadata is rejected before live rows are
deleted. A restore invalidates previously opened metadata forms, which must be reloaded.

Saved pick revisions and publication snapshots retain their original values even when current
layout metadata changes. See [layout setup](GT7-Sync#layout-time-and-weather-options).


Schema 20 also preserves layout source provenance, the last imported-value fingerprint and manual
protection. Configured schema 19 layouts restore as manually maintained; pristine layouts remain
eligible for source defaults. Archives through 18 remain empty/Unknown. Invalid source JSON,
source/hash pairs, override types or changed source-managed values are rejected before wipe.
All 48 entity tables remain. A restore invalidates open source-import previews too.

Schema 21 retains the nullable immutable incident disclosure presentation version across all 48
tables. Archives through schema 20 may omit this field and restore legacy formatting. Only version
1 on a disclosure with complete frozen captions is accepted; receipts cannot gain presentation
metadata. Preview and execute reject unsupported or disguised versions before any wipe. Restored
work remains paused and requires the existing fresh review; no historical message is rewritten.

Schema 23 adds the season's drivers per team and three lineup tables: submissions, their immutable
revisions and the per-leg window decisions, 51 tables in total. Archives through schema 22 restore
six drivers per team and no lineup history; an older archive that carries lineup rows or another
lineup size is rejected before any wipe. Preview and execute check revision numbering, applied
revisions, request identities, actor reasons and lineup payloads. A restore invalidates open
`/lineup` dialogs.

Schema 24 adds the car and track image galleries, 53 tables in total. The archive contains each
gallery file under `uploads/`. Archives through schema 23 restore without gallery images; an older
archive that carries image rows is rejected before any wipe. Preview and execute also reject unknown
kinds, GT7 images without a source key, manual images with one, two GT7 images for one slot, images
of a missing car or track and images whose file is absent from the archive.

Schema 25 adds GT-Engine layout maps as a third image source for tracks. An archive through schema 24
that carries a GT-Engine map is rejected before any wipe, as are GT-Engine images on cars, without a
source key or twice for one track.

Schema 26 adds the music library (54 tables) with its MP3 files under `uploads/` and the optional track
short name. Archives through schema 25 restore without music and without short names; an older
archive that carries either is rejected before any wipe, as are music rows whose file is missing.

Schema 27 adds the car image kind *Cutout* and the automatic source, which allows one automatic cutout
per car. Archives through schema 26 that carry either are rejected before any wipe.

Schema 28 adds the phase tie-break setting, the tie-break winner of a match and the tie-break marker of a
playoff matchup. Archives through schema 27 restore without tie-breaks; an older archive that carries
tie-break data is rejected before any wipe, as is a stored decision outside a tied, played pairing of a
phase with the tie-break. See [Phase tie-break](Phase-Tie-Break).

Schema 29 stores race start times as UTC instants (for example `2026-07-01T19:30:00Z`). Archives
through schema 28 hold London wall-clock times; the restore converts them to UTC, and a schema 29
archive with a start time without zone is rejected before any wipe.

Schema 30 adds the season [info graphics](Info-Graphics) and the info graphics webhook. Archives
through schema 29 restore without them.

Schema 31 adds the PSN ID chosen for a driver in a match. Archives through schema 30 restore without a
choice, so their matches show the current ID. An invalid ID is rejected before any wipe.

Schema 32 adds placement rounds and the way of beaten teams in a bracket. Archives through schema 31
restore without them. Matchdays that an older archive keeps per group are merged after the restore.

Schema 33 adds the race distance unit of a season. Archives through schema 32 restore every season in
laps, and an unknown unit is rejected before any wipe.

Rendered matchday trailers are not part of backups; render them again after a restore.
