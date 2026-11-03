# Incident reporting

Permanent incident records belong to their original match and concrete race. Regular and playoff
views of the same pairing share one incident context. Management explicitly prepares reporting
and confirms its deadline. This foundation does not enable live Discord incident submission,
send notices, create discussion threads or publish cases to the website.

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
