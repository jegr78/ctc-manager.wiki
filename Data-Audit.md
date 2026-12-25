# Data Audit

The Data Audit page at `/admin/data-audit` (sidebar group **Data**) checks the stored league data
for inconsistencies that older versions could write. It only reads. Opening the page runs the
audit in a read-only transaction and changes no record, no slug and no Discord state.

A green build does not show that historical data is correct. Open the page after each update that
fixes a consistency rule, and before any repair.

## Running it

1. Open **Data → Data Audit**. The page runs the audit on every load.
2. Read the summary: the number of findings per resolution.
3. Work through the sections. Each one names the issues whose fixes it depends on.

On production the page follows the same admin login as every other admin page. No setting enables
or disables it.

## Report format

Each finding has four columns:

| Column | Content |
| ------ | ------- |
| Record | The affected car, match, race, matchday, roster place, team, playoff matchup or URL, with its id |
| Resolution | How the correction can be found (see below) |
| Evidence | The stored values and their effect on integrity |
| Proposed correction | Review guidance, including when no repair is needed |

Resolutions:

- **Reconstructible from authoritative data**: the correct value follows from other stored data,
  for example match totals from the scored races. Recomputing it is a later action that still
  needs a review.
- **Needs an individual decision**: the data allows more than one correct answer, for example
  which of two matches for the same pairing keeps the results.
- **Cannot be inferred; do not invent a value**: a legacy playoff decision made before outcomes
  were recorded, or a stored file that is missing. Keep the recorded winner.

The page lists only records that need a correction or a decision. Unknown car categories, drivetrains
and years are valid and do not appear.

## Sections

| Section | Checks |
| ------- | ------ |
| Stale match and matchup aggregates | Stored totals that differ from the scored races; stored totals without any scored race (quick score or legacy); decided matchups whose totals are stale |
| Race points inconsistent with their scoring scheme | Stored result points that differ from the phase's current race scoring; shared qualifying positions; walkovers that keep driver results |
| Pairing and walkover inconsistencies | Several matches of two teams on one matchday, in either orientation; races whose orientation does not swap the match teams; a match that pairs a team with itself; several byes or several matches without an opponent for one team on a matchday |
| Phase and group inconsistencies | Matchdays and roster places in a group of another phase; roster places of teams outside the season; matches of teams off the phase roster or outside their group; phases with matches but no roster; matchdays of one phase that share a sort order; matches between two groups; matchdays that still belong to one group although the phase shares them; Swiss rounds without a group; races on another matchday than their match, in two containers, or outside the playoff's phase |
| Ambiguous active season | More than one season marked active |
| Succession collisions and cycles | Succession cycles; successors from another season; several teams replaced by one; replaced teams that still hold a roster place |
| Playoff winners and advancement | Winners that are not participants; legacy decisions; winners that trail without a reason; winners that did not advance or were replaced in the next slot; slots filled from undecided matchups; decided matchups after undecided ones; wrong round links; shared bracket positions; inconsistent byes and walkovers; the same checks for the way of beaten teams through placement rounds |
| Ambiguous public URLs | Base slugs shared by profiles of different organisations or by drivers; a parent and its sub-teams may share one, and their URL lists them; slugs of deleted profiles; profiles without a stored slug that collide |
| Inconsistent race settings | Equal Conditions with a numeric multiplier, negative multipliers or missing modes; missing numeric values remain incomplete drafts |
| Inconsistent season lobby rules | Missing or conflicting owning season/profile, disallowed race start/slipstream or tyre choices and ambiguous settings; no private pick text or repairs |
| Car metadata without valid review evidence | Invalid accepted/proposed years or accepted years without source and review evidence; unknown years remain valid |
| Inconsistent seasonal car pools | Invalid definitions, empty or overlapping frozen membership, draft members, foreign race references, selections outside membership, bye selections and repeated entry use by the effective home team; snapshots remain unchanged |
| Inconsistent confidential pick history | The first inconsistent channel binding, original target, immutable revision/decision sequence, state pointer, approved setup or pending reservation. Binding checks cover references, numeric IDs, scope uniqueness and shared match-channel conflicts. Expired deadlines remain valid history; no payload text is displayed and no Discord lookup or repair occurs |
| Incident history and delivery review | Canonical pairing/race ownership, original attribution, window decisions, sequential revisions and frozen pointers. Reports the first inconsistent row using a safe identity, without private payload text, repairs or Discord calls |
| Organisation lineup overlaps and lineup submissions | A driver fielded for several teams of one organisation on one matchday; unreadable or gapped lineup revision history |
| PSN IDs shared by two drivers or unknown to their driver | An alternative PSN ID that is the PSN ID of another driver; a lineup that shows a PSN ID its driver does not have |
| Trailer music without its file | Music library entries whose audio file is missing |

## Repairs

The audit proposes corrections but never applies them. Make an unambiguous correction through the
normal admin pages, for example by re-saving a race's results. Repair ambiguous records only
after a decision for each record. Keep the original race and driver history and the previous
values; the audit itself does not keep a history.


## Team penalty history

The audit checks captured race and pairing identity, participants, revision sequence, nonnegative totals and correction metadata. Valid deductions participate in the aggregate comparison. Invalid history is reported with its race ID and the affected aggregate comparison is skipped. The audit does not repair revisions or publish private reasons or manager identities. See [Team penalty points](Team-Penalty-Points).

The pairing audit also checks regular-season walkovers. A forfeiting team must be a direct participant, and a bye cannot carry a walkover marker. Findings require an explicit review of the original decision; the audit neither guesses a team nor changes the saved marker.

## Phase tie-break

The pairing audit reports tied matches without a tie-break winner in a phase with the tie-break, stored tie-break winners that break the rule (no tie, a walkover, a bye, a team outside the match or a phase without the tie-break) and winners that differ from the winner of the deciding race. The playoff audit checks tie-break decisions the same way. A decision by tie-break needs no reason. The audit never sets or changes a winner. See [Phase tie-break](Phase-Tie-Break).

## Season lobby rules

The separate lobby rules section reports race start/slipstream choices that conflict with the saved owning season profile, missing references or ambiguous settings. Findings use record IDs without private selection text. Audit remains read-only; compare authoritative records before making any correction.

The lobby audit also checks known tyre family/compound consistency, dry mandatory subsets and saved One-Make permissions. Findings contain record IDs, never private selection text. Unclassified historical native wording is preserved and does not grant a new Sports permission. See [Tyre selections](Tyre-Selections).

## Driver disqualifications

The read-only audit checks DSQ state against its permanent history, recorded result/driver and race ownership, revision chains and private metadata shape. Ambiguous finishing positions and inconsistent point totals are reported with record IDs. Valid DSQs keep their bonus points and do not produce a false result-points or stale-aggregate finding. Invalid DSQ history skips unsafe aggregate comparison. The audit never repairs or discloses internal reasons or manager identities. See [Driver disqualifications](Driver-Disqualifications).

## Catalog images

The **Car and track gallery images** section lists gallery entries whose stored file is missing,
with the image ID and path. The audit keeps the row. Upload the picture again and delete the empty
entry in the car or track editor.

## Track layout metadata

The **Track environment** section reports invalid persisted layout options or metadata versions
under the affected track ID. Unverified times and unknown rain remain valid unknown states.
The audit does not infer choices from other layouts, normalize stored labels or repair records.
Review the concrete layout and its stored metadata before making corrections.
