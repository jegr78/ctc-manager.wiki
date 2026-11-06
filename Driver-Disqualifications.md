# Driver disqualifications

A driver disqualification removes race-position points for that race leg. Following drivers advance for race scoring. Qualifying and fastest lap bonuses remain, including those earned by the disqualified driver. The recorded finishing position stays unchanged as evidence.

For the standard 20/17/14/12 scale, disqualifying P3 gives that driver zero race points and P4 the 14 points for effective P3. Several DSQs advance following drivers by the number of disqualified drivers ahead. Existing unrelated position gaps remain unchanged. Clear a DSQ to restore the race points without changing the saved positions.

## Record or clear a DSQ

1. Enter and save the driver results in the race result editor.
2. Choose **Review DSQ** beside the concrete driver result.
3. Select **Disqualified (DSQ)** or **Classified**, enter an internal correction reason and save.
4. Review the separate **Team penalty points** totals. The 2027 rule assigns 20 team penalty points per DSQ, entered manually as part of the team's complete total. A DSQ action never adds, removes or offsets those totals automatically.
5. Regenerate affected graphics and the public site, then explicitly publish the corrected result.

The Manager immediately recalculates driver points and reaggregates every leg into the match or playoff totals used by standings and subsequent decisions. A decided playoff must be reopened before a DSQ can change its results. The action sends no Discord message and does not rewrite an already generated graphic.

The form checks the current revision, complete result fingerprint and management generation. Reload after another manager changes the result, after a restore, or after restarting the application. Correct duplicate or invalid finishing positions before recording a DSQ. Native result edits retain the same driver result and its history.

## Permanent evidence and public results

Every correction keeps its previous and new status, recorded position at the time, concrete result/race/driver and pairing ownership, revision, trusted manager, internal reason, fingerprint and timestamps. Clearing a DSQ retains earlier revisions. Ordinary deletion, participant reassignment, quick-score replacement, guest removal or source-driver merging cannot erase or move this history. Results-only CSV and Sheets overwrites of history-bearing races are rejected before mutation. Use the native result editor for corrections.

Public results, default graphics and driver history show **DSQ** in place of a numeric classification. Classified drivers show their effective position. The editor and correction history retain the original position. Driver rankings count the appearance and any retained bonuses; a DSQ cannot count as the driver's best finishing position. Internal reasons and manager identities stay in management and administrative backups.

Custom scorecard templates can use `row.homeDisqualified` and `row.awayDisqualified`. Provisional templates can use `row.disqualified` and `row.classificationLabel`; their numeric position is the effective classification. Existing custom templates remain operator-owned and should be reviewed before publishing a correction.

## Backup and audit

V38 adds the result flag and immutable history table. Backup schema 16 includes all 48 entity tables and validates DSQ state, result/driver ownership, pairing context, revision chains and correction metadata before a live-data wipe. Schema versions 1 through 15 default missing flags to false and never invent history. Restores preserve exact recorded positions, points, revision IDs and timestamps.

The [Data Audit](Data-Audit) reports inconsistent DSQ history with safe record IDs. It does not repair the evidence, disclose private reasons or rewrite stored points. See also [Team penalty points](Team-Penalty-Points) and [Backup and Restore](Backup-and-Restore).
