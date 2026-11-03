# Discord Integration

CTC Manager v1.13 ships a full Discord integration for single-league
operators. Every match gets its own Discord channel; eleven structured
post types cover the full league lifecycle (team cards, race settings,
lineups, schedule, provisional scores, match results, race-result
forum-thread posts, season standings, match preview announcement,
matchday-results summary, power rankings). Posts auto-edit when the
underlying form fields change (schedule, preview), pre-flight gates
disable buttons until prerequisites are met, and stale-detection turns
a button yellow when its underlying graphic data has shifted since the
last post.

## Highlight Features

- **Per-match channels** — one Discord channel per match, auto-created
  with role-scoped permissions and an auto-created webhook for posting.
- **11 structured post types** — covers every league touchpoint, from
  team rosters to phase-aware standings.
- **Forum-thread posts** — race results land in a per-season forum
  thread; the bot auto-unarchives if Discord archived it.
- **Auto-edit on form save** — schedule embed and match-preview embed
  re-publish in place when their source fields change.
- **Pre-flight gates** — every button checks required fields (lobby
  host, race director, streamer, stream link, teaser, etc.) and
  surfaces a tooltip listing what's missing.
- **Stale-detection signals** — re-post buttons turn yellow and read
  "Update <post>" when upstream data changed after the last post.

## Setup

See the
[`docs/operations/discord-integration.md`](https://github.com/jegr78/ctc-manager/blob/master/docs/operations/discord-integration.md)
operator runbook for the complete walkthrough: bot registration, OAuth
permission bitmask, token wiring (`DISCORD_BOT_TOKEN`), forum-channel +
thread setup, daily-operations playbook, token-rotation procedure,
UAT-08 live-Discord verification, and extended troubleshooting.

## Screenshot

![Discord Configuration Page](images/discord-config.png)


## Private team channel setup

Open **Discord Config → Private team picks** to inspect Gateway health and bind an exact season,
team and private server text channel. Saving the same season/team again replaces its channel.
The bot must currently be able to view the channel. Shared match channels are refused.
The form reads current permissions and saves the binding without creating a channel or message.

Any current member of the bound private channel follows that team's workflow. Role names and
parent-team roles do not infer another team. Access and effective-home ownership are checked
again when reading or confirming a target. Revoking access or removing a binding prevents an old
dialog from confirming a pick.

The consumer defaults off. `DISCORD_PICKS_ENABLED` uses the existing bot token and saved guild;
confidentiality readiness also gates startup. No public interaction endpoint or message-content
intent is required. Collection remains unavailable until confidentiality and rollout acceptance.

After confidentiality acceptance, explicitly register **/picks for this guild** from this page.
The action upserts only this feature's guild command. Startup and restore never register commands.
A busy queue, expired callback or successful restore requires starting the interaction again.
The existing match publishing and webhook workflows retain their current behavior.

See the [operator runbook](https://github.com/jegr78/ctc-manager/blob/master/docs/operations/discord-integration.md)
for configuration and the separate rollout steps.


## Private picks entry and recovery

Run `/picks` in the configured team channel and choose the home race by season, matchday,
opponent and leg. View the current saved revision or start a replacement. The private workflow
provides searchable, paginated track/car choices from that season, including frozen category
members where configured.

Enter race values, fuel and tyres, then time and weather. Each form opens from its own private
button. Equal Conditions and 0x are different; Default fuel and None mandatory tyres are explicit.
The full 13-field summary precedes **Confirm submission**. Only a committed save produces a receipt.

Other authorized team-channel members see the same latest saved revision. They cannot see an
unfinished draft. An older draft cannot overwrite a newer team revision. Drafts expire after
30 minutes and are discarded on restart or restore, without extending the race deadline.

Use `/picks` after a lost response to retrieve the saved state. Repeated delivery of one
confirmation returns its original receipt. Saved own picks remain readable after results close
editing. Returned picks show the management reason; an explicit opening has no new deadline.
Approval, manual closure and ordinary cutoff independently control whether entry is offered.

Collection remains off until confidentiality and rollout checks pass. Automated verification
uses offline transport and synthetic records. Live UAT requires separately authorized test-guild
configuration; never use real team picks as fixtures.


## Review submissions and manage exceptions

Open **Review team picks** from a race or matchday workspace. The internal review list filters
season, matchday and submission state. A passed deadline does not make a saved submission missing.
The detail page shows the exact target, current and approved revision, authors/timestamps,
current return reason and the complete immutable revision/decision history.

Choose a decision and enter its reason. Missing submissions can be opened and unapproved
submissions returned for correction without a new deadline. Closing blocks team entry; approval
applies the exact selected revision and locks team editing. These actions never post to Discord.

Compare the current submission with existing internal settings. Differing settings require an
explicit replacement decision. If the submission or internal settings changed while the page
was open, the save is refused and the reason remains available. Reload and review the current
version before applying another decision.

**Correct approved settings** saves a separate correction with its reason. The original approved
revision, history and team lock remain. For category pools, choose an entry and use native
**Refresh choices** before choosing a member car. The forms work without JavaScript and retain
invalid values beside field errors. A correction stays internal until separately published.
A restore or application restart invalidates open review and correction forms; reload before deciding.

Collection remains disabled until confidentiality and operational rollout acceptance. Existing
management publication controls remain separate.


## Season opt-in and existing settings

Open a season editor and choose **Review collection**. Existing seasons default to paused.
Review each configured unfinished race, including drafts without a date. Classify its current
setup as withheld, or as already public when a matching confirmed publication record proves it.
An unresolved delivery blocks activation. Completed historical races remain on their legacy display
rules. Classification neither approves a submission nor sends a message.

Enable collection after reviewing all configured targets. Pause stops new collection without
removing race enrollment, private history or confirmed public content. The Gateway still remains
disabled until final rollout acceptance, even when the season is configured for collection.

## Explicit publication and public pages

Use the existing pairing settings, lobby-settings or explicit match-preview button. Managed races
require exact approved content or a recorded internal correction. Each physical Discord output
captures its own content before sending. A successful lobby graphic releases its track and lobby
fields while keeping the omitted car withheld. A settings graphic or explicit preview can release
its rendered fields. Unknown custom templates remain usable, but do not establish an additional
public field mask for website generation.

Generated public pages read the last confirmed content version. An internal correction, approval,
website regeneration, Gateway disconnect or paused season never releases newer choices. Automatic
preview edits omit managed settings attachments. Internal PNG caches remain private and are not
copied to public assets. The team-pick review shows confirmed fields, unpublished internal changes
and a link to any unresolved output.

## Unconfirmed deliveries

A timeout or database failure after Discord accepted a message leaves its outcome unconfirmed.
Further publishing for the affected races is blocked. Missing or unexpected response channels also leave the output unconfirmed; check the pairing webhook destination before resolving it. Open **Review unconfirmed publications**
from team-pick review. Viewing the list or record performs no Discord request.

If the original message exists, copy its Discord message ID, enter a management reason and select
**Verify and confirm**. The application checks the original webhook, text, attachment names, sizes
and image bytes against the captured output. A mismatch or unavailable source leaves the outcome
pending. Confirmation releases only that captured content, even if the internal setup changed.
Restart or restore invalidates an open resolution form; reload it before submitting.

If the output cannot be verified, remove or retire the uncertain Discord output yourself. Then
check the acknowledgment, enter a reason and select **Record retirement**. This stores the decision
without releasing fields and clears the matching local edit mapping. It does not delete a Discord
message. A later explicit publication uses a fresh message rather than editing the uncertain one.
Previously confirmed public content remains available.

The existing connect/read timeouts bound webhook requests. Attachment verification accepts only
`app.discord.attachment-hosts`, which defaults to `cdn.discordapp.com`, and checks at most 8 MiB
per captured image. No live Discord messages or command registration are needed for automated tests.

## Publication backup and recovery

Schema 7 exports all 36 entity tables, including immutable publication attempts and confirmed
snapshots. Schemas 1 through 6 may omit the new publication files. Restore preserves exact masks,
versions, unresolved outcomes and season catalog memberships without querying Discord or resending
messages. Legacy-only publication receipts remain restorable without enabling collection. Archives
with private enrollment/history remain blocked until final confidentiality acceptance is delivered.
