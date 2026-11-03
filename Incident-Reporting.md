# Incident reporting

Permanent incident records belong to their original match and concrete race. Regular and playoff
views of the same pairing share one incident context. Management explicitly prepares reporting
and confirms its deadline. The private `/incidents` workflow supports confirmed submission,
My reports, editing and withdrawal. Operator activation follows the complete rollout acceptance;
neutral notices, discussion threads and rulings are separate delivery units.

## Prepare a reporting window

1. Open the regular match or playoff pairing and choose **Incident reports**.
2. Bind its configured guild and pairing channel. A standalone playoff pairing needs an explicit
   channel ID. Binding does not open reporting. Shared or ambiguous legacy channels must be resolved.
3. Review the planned start and suggested cutoff. Enter the Berlin deadline and its applicable
   UTC offset, then choose **Open reporting**.
4. To change an open, unexpired deadline, enter the new value and a reason, then choose
   **Change deadline**. Concurrent changes retain your input and require **Reload current state**.

These native controls work without JavaScript. Saved active and withdrawn cases remain visible
with their original reporting party, creator reference and original-race link. Deadline decisions
retain the manager, reason, accepted time and cutoff. The Data Audit reports inconsistent history
without repairing it or copying private payload text into a finding.

## Private reporting in Discord

1. Use `/incidents` in the bound match channel and choose **New report**.
2. Select the concrete race/leg when there is more than one, then choose **Enter report**.
3. Enter involved drivers, replay timestamp, description and optional footage/links. `00:00`
   and free-text replay notation are valid. The modal accepts 2,000 driver characters, 200 replay
   characters, 4,000 description characters and 4,000 optional-link characters.
4. Review the private summary pages, including the automatically resolved reporting party, then
   choose **Confirm report**. The receipt confirms permanent storage and separately shows pending
   neutral-receipt delivery. The later delivery worker sends that notice.
5. Use **My reports** to view only your own accessible cases. Choose **Edit report** to enter a
   complete replacement or explicitly confirm **Withdraw report**. Saved text remains available
   through the authorized paged view; the replacement modal starts empty.

Every acknowledgement, preview, error and receipt is private. Other members do not gain your
case through a shared team/organization role. Current channel access and original-party eligibility
are checked again for reads and mutations. Drafts expire after 30 minutes and reset after restore.
A stale edit requires a reload, and retries recover the original committed request receipt.

The reporting party comes from current relevant role IDs. One matching participant role attributes
that team, including parent-role fallback. An unconfigured opponent role does not invalidate a
known matching team role. One role shared by both participants under one organization attributes
that organization without a subteam question. Opposing roles or an incorrectly shared role are
explained privately with a management action. Original attribution remains unchanged after later
role/label changes. Individual account references stay internal.

## Gateway and command setup

The existing outgoing connection serves both `/picks` and `/incidents`; a second consumer is not
needed. The legacy `app.discord.picks.enabled` setting controls that connection and defaults false.
Incident collection uses its confirmed match window rather than a private-picks season opt-in.

Command registration is an explicit operator action after the complete incident rollout acceptance
in #293. Use the configured existing bot application and guild with Bot authentication to POST
`/applications/{applicationId}/guilds/{guildId}/commands` with this body:

```json
{"type":1,"name":"incidents","description":"Report and manage your own match incidents","options":[]}
```

Report fields are entered only in private modals. The current native management registration button
continues to register `/picks` only. Startup/reconnect never registers commands, and these changes
do not activate a live guild. Keep Forms until the complete incident workflow is deliberately
accepted and activated. See [Discord integration](Discord-Integration) for operator constraints.

## Reporting deadlines

The suggested cutoff is 24 elapsed hours after the first planned race start in Europe/Berlin.
Management must confirm a future cutoff before reporting opens. Missing or ambiguous planned
starts have no automatic replacement. An already-past suggestion cannot open reporting.

A confirmed cutoff remains fixed when a schedule changes. Before expiry, management may change
it with a recorded reason. At or after the cutoff, the server rejects new submissions, edits and
withdrawals even if a notice or closure task has not yet run.

## Preserved cases

Each confirmed report has its own permanent case reference, original creator and reporting-party
snapshot. Corrections append revisions. Withdrawal retains the case and earlier revisions.
A team successor does not become the original reporting party. Saved video links are references;
the manager does not download footage or archive Discord conversations.

Unambiguous results-only imports preserve the existing race and report IDs. Ambiguous leg
mappings reject the full import before race or driver changes. Protected case relationships
cannot be silently reassigned or deleted. Open reporting blocks channel archival; archiving a
closed reporting context preserves its frozen history.

## Backup and restore

Schema 8 exports all 41 entity tables, including the five incident-history tables. These archives
contain private reports and require restricted handling. Restore validates ownership and
immutable history before replacing live data. Supported schema versions 1 through 7 restore
without incident records or invented reporting windows. No restore sends incident messages.

A committed restore resets transient dialogs. Reporters begin a new interaction; permanent case history and original receipts remain stored. No restore sends incident messages.
