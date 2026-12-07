# Incident reporting

Permanent incident records belong to their original match and concrete race. Regular and playoff
views of the same pairing share one incident context. Management explicitly prepares reporting
and confirms its deadline. The private `/incidents` workflow supports confirmed submission,
My reports, editing and withdrawal. Operator activation follows the complete rollout acceptance;
neutral notices and linked post-deadline discussions retain separate delivery state. Management saves versioned ruling drafts and explicitly approves their publication into the known match incident thread.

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
3. Select involved drivers from the concrete race lineup, including guests. Labels show the assigned
   team. Enter replay timestamp, description and optional footage/links. `00:00` and free-text replay
   notation remain valid. The modal accepts 200 replay characters, 4,000 description characters and
   4,000 optional-link characters.
4. Review the private summary pages, including the automatically resolved reporting party, then
   choose **Confirm report**. The receipt confirms permanent storage and separately shows pending
   neutral-receipt delivery. The later delivery worker sends that notice.
5. Use **My reports** to view only your own accessible cases. **Edit report** prefills the latest
   saved values. Nothing changes until confirmation; earlier revisions remain stored. If a legacy
   description or footage exceeds Discord's 4,000-character input limit, its labeled field stays
   blank. Leave it blank to keep the complete saved text, enter a shorter replacement, or use
   **Clear footage in draft** to explicitly remove oversized footage before confirming.
6. Explicitly confirm **Withdraw report** to exclude the case from post-deadline disclosure.
   **WITHDRAWN** appears first in the case selector. Its details remain available as history, and
   the original detail-free receipt may remain in the channel.

A missing lineup requires management setup before reporting. Up to 25 drivers use one multi-select;
larger lineups use separate optional home and away menus, with at least one driver required across
both. More than 25 drivers on one team requires management review. Confirmation checks the current
lineup again. If it changed, the draft is retained and another review is required. Exact saved labels
are preselected during editing. Unmapped older free text or renamed drivers require reselection,
without changing stored history before confirmation.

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

The suggested cutoff is 24 elapsed hours after the first planned race start; the page shows both
in Europe/Berlin time. Management must confirm a future cutoff before reporting opens. A missing
planned start has no automatic replacement. An already-past suggestion cannot open reporting.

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

## Linked discussions after cutoff

In **Discord Config**, open **Private incident discussions**. Set the exact **Stewards parent
channel ID** and the comma-separated **Stewards and management role IDs**. For a forum, also
set **Stewards forum tag IDs**, including any required tags. The parent must belong to the saved
guild and be a private text or forum channel. The bot needs current view, history, message and
thread permissions. Its message-bound text threads additionally require public-thread creation;
forum posts use the forum's message permission and selected tags.

Include the authorized stewards/management roles that can see the parent. Everyone, match-team
roles and other broad role/member access are rejected. The server owner and the bot's own managed
integration role are the built-in exceptions. Saving these settings does not rewrite Discord permissions.
Threads inherit the parent's visibility, so confirm that visibility before activation.

Stewards can initially be absent from the match-channel permissions. Before an actual public
incident discussion is posted after cutoff, the bot checks the configured staff roles for View
Channel, Read Message History and Send Messages in Threads. It grants missing rights on that match
channel only, preserving other roles/member overwrites and unrelated allow/deny bits. No staff
management rights are added. Existing sufficient access requires no write. The bot needs Manage
Roles when a grant is necessary. Access remains after the discussion.

A grant must be confirmed by a fresh permission read before posting. Missing bot rights, rejected
updates and ineffective readbacks stop the public post; retry retains verified prior grants and
uses current permissions. Read-only reconciliation does not repair permissions. The same preflight
runs after an archived thread is reopened. Match creation, report submission, an open reporting
window and matches without reports do not trigger staff grants.

After cutoff, the worker publishes only active reports' frozen revisions. It creates the private
stewards thread first, then a new detailed starter and thread in the recorded match channel, then
a private link back to the match discussion. A private forum uses its forum-post endpoint with a
nested starter. Each successful step is stored separately. The earlier neutral receipt remains
a separate historical message. Once the public discussion is complete, an unsent neutral receipt is superseded.

Public details identify the reporting party and include involved drivers, replay timestamp,
description and evidence references. Long text stays complete across ordered messages. The bot
adds no submitting-account name, ID, avatar, personal mention or private stewards link. Mentions
are suppressed. Original facts, case identity and both references remain in the Manager.

The delivery page shows the current step and each known thread link. **Existing case message or
thread, verify and adopt** requires the existing message ID, or the forum thread ID for an unknown
forum starter. The server verifies actual target, bot authorship and the permanent case/step marker,
including recorded earlier successes. **Confirmed missing** performs a bounded remote absence
check; finding an existing result adopts it instead of posting again. No recovery action itself
posts a message. A reason, explicit review and the current form version/generation are required.

Unknown creations check active and archived records in the actual target. Searches stop at fifty
target threads, ten archive pages and ten pages of one hundred messages per channel. Missing
completeness information, conflicting facts/markers, ambiguous starters or a reached limit keep
recovery unresolved. An orphaned public starter also prevents treating the private side as absent.
Known deleted threads retain their historical references and do not cause automatic replacement.

Claims last ten minutes. Every detailed HTTP attempt and retry checks its captured deadline;
a late response still needs the current token, version, generation and lease before recording
success. After restore, each later disclosure step needs its own fresh remote review. Resuming a
context authorizes its reviewed work; a completed step consumes that step's operational review.
This protects against messages posted after the restored backup was taken.

## Case history and steward rulings

1. Open **Incident reports** at the pairing, then follow the case reference to its permanent detail page.
   Active and withdrawn reports retain their original race, reporting party, creator, immutable
   report revisions, deadline decisions and both known Discord thread links.
2. Enter **Public ruling text** and choose **Save draft version**. Saving retains the exact text,
   manager, time and internal reason as a new version. It sends no Discord message. The escaped
   **Public preview** shows the saved version that can be approved.
3. After the report is frozen and the match incident thread is confirmed, choose
   **Publish saved ruling version**. This explicitly queues that version for the stored thread.
   A later draft does not change the approved payload. Reload after a stale version or restore.
4. Check **Ruling delivery** and **Confirmed ruling** separately. Queued work is not a confirmed
   Discord judgment. A correction needs a new saved version and an internal reason, then another
   explicit approval. It edits the verified known ruling post and keeps prior versions internally.

Public ruling text contains the case reference and permanent case marker. The management author
and internal correction reason are not appended. Neither drafts, publication nor reconciliation
change race results, penalty points or standings. Discord discussion is not interpreted as a ruling.

Unknown sends and edits require **Review ruling delivery**. Inspect the exact approved ruling in
the known match incident thread, choose the verified outcome, enter a reason and confirm the
review checkbox. The server independently verifies an existing exact ruling or its absence before
recording confirmation or permitting a retry. Conflicting or multiple ruling posts remain unresolved.
Corrections preserve the same known bot-message ID. A verified archived target can be reopened;
a deleted or mismatched target does not cause a replacement thread or post.

A restored context remains paused. Fresh review of unresolved ruling work joins review of its
receipt and disclosure steps before **Resume delivery** is available. A prior review grant
is not imported. The bounded worker remains explicitly opt-in; creating a draft never enables it.

New disclosures freeze the visible pairing and concrete race/leg labels before first persistence.
Later team renames or race reordering cannot rewrite that approved public identity. Existing
schema-10 disclosures retain their original exact format and known delivery evidence.

## Readable disclosure headers

New disclosure threads start with the pairing and concrete leg, followed by the reporting party
and a compact `INC:` reference. The reference encodes every bit of the canonical UUID and is
case-sensitive. Its namespace is separate from historical `INC-` references. Full canonical IDs
and internal race links remain stored; public captions use the frozen season year, number, name, matchday and leg.
A missing track or date is not invented.

Report labels are bold and complete submitted facts remain in ordered bounded messages. Delivery
markers appear as a small spoiler footer. They remain exact canonical recovery evidence. A matching
short title alone never authorizes adoption; conflicting content, another canonical marker or
ambiguous remote evidence requires management review. The parent-channel starter and the thread's
linked starter are Discord's normal presentation of the same message.

V43/schema 21 freezes the presentation version before sending. Existing and partly sent disclosures
retain their original text, titles, chunk boundaries and markers. The migration edits no Discord
message. Newly captured disclosures use the readable format; existing test threads remain historical
evidence. Ruling publication snapshots retain their separate existing format.

## Backup and restore

Schema 11 exports all 46 entity tables, including incident history and permanent delivery operations. These archives
contain private reports and require restricted handling. Restore validates ownership and
immutable history before replacing live data. Supported schema versions 1 through 7 restore
without incident records or invented reporting windows. Schemas 1 through 9 invent no linked
publication mapping. New archives preserve exact configuration, step outcomes and thread/message
references; operational delivery approvals reset. Schema 11 also preserves ruling drafts, immutable
versions, exact approved publication snapshots and known confirmed message IDs. Schemas 1 through
10 invent no rulings or new frozen captions. No restore sends incident messages.

A committed restore resets transient dialogs. Reporters begin a new interaction; permanent case history and original receipts remain stored. No restore sends incident messages.


## Durable receipt delivery and recovery


The first confirmed submission atomically queues one public receipt in the pairing channel.
Edits, withdrawal and repeated confirmations do not create another signal. The public text is:

> An incident report has been received. Details remain private until the reporting deadline.

The worker defaults off. After the complete incident rollout acceptance, explicitly configure
`app.discord.incidents.delivery-enabled=true` together with enabled outbound integrations.
The worker does not require a connected Gateway or browser and never opens reporting windows.
Every five seconds after its previous run, it discovers up to ten due windows and ten receipts
from the database. It closes due windows under their current stored deadline and captures each
active report's final immutable revision. Withdrawn reports are excluded. It then discovers up to
ten due disclosure steps and ten ruling publications. Neutral receipts and detailed thread
publication keep separate outcomes.

Strict cutoff checks run in every report mutation, independently of worker availability.
A manual deadline change invalidates the old scheduled assumption because closure reads the
current locked window. After restart, persisted pending work and safely rejected attempts remain
discoverable. Known rejection retries after a minute. Each claimed send has a ten-minute lease;
an expired claim becomes an unknown outcome. A transport timeout, ambiguous server error or
unconfirmed response never becomes successful delivery and never retries blindly. Discord nonce
deduplication covers only recent messages, so it is not a permanent exactly-once guarantee.

Open **Incident reports**, then **Public delivery status**. Saved cases remain available when
public delivery is waiting, rejected or unknown. For an unresolved delivery choose **Review
delivery**, check the original pairing channel, select the reviewed outcome, give a reason and
confirm the external review. **Existing neutral receipt** additionally requires its message ID;
the server verifies the channel, current bot author, neutral text and available nonce without
posting anything. Use **Confirmed missing** only after checking no corresponding message exists.
The retry keeps the same operation identity and original revision. Active sends and stale forms
cannot be overwritten. The authenticated manager and reason are retained.

Every restored reporting context persistently pauses external delivery, including newly queued
work in that context. Archives preserve exact operation IDs, claims, failure/unknown states,
confirmed message identities and frozen revisions. Historical review records remain history;
operational approval flags and context resumption grants are never imported. Check Discord and
review every unresolved restored operation afresh. Then use **Resume delivery** in
**Resume this reporting context** with a reason and confirmation. A stale form from before restore cannot authorize resumption.
Restarting the application does not remove the pause. Recovery-check and outbound-disabled mode
continue to block external calls regardless of the worker switch.


## Offline acceptance and operator rollout

Verification and review are recorded in the [acceptance checklist](https://github.com/jegr78/ctc-manager/blob/master/docs/verification/incident-workflow-acceptance.md) and [PR #336](https://github.com/jegr78/ctc-manager/pull/336).

The acceptance flow uses synthetic teams and fake external Discord with real Gateway, transaction
and restore services. Team and shared-organization cases retain their original reporting party,
private author, immutable revisions, planned-start/deadline, linked threads and confirmed ruling
through a complete backup import. Restored delivery remains paused. Before-cutoff probes include
neutral payloads, generic previews, generated public site artifacts, logs and errors. Public
final disclosure does not append the submitting account or management's internal ruling reason.

The read-only data audit also locates overdue open windows, unrelated participants sharing one
role, failed/unknown receipts or rulings and partial thread pairs. It displays fixed status text
and record IDs without publishing or repairing anything. Use the existing management and verified
recovery controls to resolve findings. Reports and decisions remain stored after disclosure.

Use the [incident rollout checklist](https://github.com/jegr78/ctc-manager/blob/master/docs/operations/discord-integration.md#incident-rollout-checklist)
for an explicitly authorized isolated guild trial and later production activation. The checklist
covers staff-only audience, current role/thread permissions, command registration, explicit
opening/deadline, cutoff, unknown/partial delivery and restore. An automated test is not a live
guild UAT. Keep historical Forms and responses; retire the manual process only through an
explicit operator decision after successful acceptance. No code or acceptance test activates
collection, posts a real report/decision, changes scoring or removes Forms automatically.


## Public incident reports and final rulings

Each generated season includes an **Incidents & rulings** page, also linked from its matchdays.
A case appears with its frozen report after the final ruling has a confirmed Discord publication.
Unconfirmed drafts and corrections keep the last confirmed ruling visible. Withdrawn reports
and cases without a confirmed final verdict are excluded.

The website includes the reporting party, involved drivers, replay timestamp, description,
evidence references and confirmed ruling. It excludes all Discord discussions, private thread
links, internal reasons, management authors and submitting account IDs. Text is escaped and
footage is not downloaded.

Use **Generate Site**, review its private snapshot, then explicitly approve the Pages publication.
Saving a report or ruling does not publish the website. Test-prefixed seasons remain excluded by
default. An isolated test installation can explicitly set `CTC_SITE_INCLUDE_TEST_SEASONS=true`
for its preview, while retaining the same publication approval controls.
