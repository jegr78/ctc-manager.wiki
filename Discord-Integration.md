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

Valid pick deadlines and receipt save times use Discord timestamps, displayed in each viewer's timezone and locale. The deadline also shows relative time. Management still enters deadlines in Europe/Berlin; missing or DST-invalid cutoffs remain explanatory text.

Track search includes only the available season track pool, excluding tracks already used or reserved by the home team elsewhere. Clear the query to list all available choices. Empty results explain the pool restriction. Search does not import the GT7 catalog. Discord owns the password-warning banner displayed in its modal forms; the bot cannot hide it.

Run `/picks` in the configured team channel and choose the home race by season, matchday,
opponent and race. View the current saved revision or start a replacement. The private workflow
provides searchable track choices from that season, followed by the category or One-Make and
then its eligible cars. Explicit One-Makes resolve their fixed car automatically. Categories with
one member remain categories. Every track, entry and car page has at most 25 choices; search
covers the complete eligible catalog, including catalogs with more than 100 entries.

**Replace picks** prefills the latest confirmed track, category/car and every applicable form
value. It opens the page containing the saved selection. Use **Keep selected** to retain it.
A choice that is no longer eligible requires a new selection.

The rules form uses fixed selects for tyre wear 1x–7x, fuel consumption 1x–6x and refuelling speed 1–10 L/s. Laps remain a positive integer. The race strategy form collects initial fuel, pit stops and available dry tyres. Saved values remain preselected.

Enter race values and the permitted tyre family, fuel and available dry compounds, then mandatory
tyres from those compounds, followed by time and weather. Racing always includes Intermediate
and Wet; neither is selectable or mandatory. Each form opens from its own private
button. Equal Conditions and 0x are different; Default fuel and None mandatory tyres are explicit.
The full 13-field summary precedes **Confirm submission**. Only a committed save produces a receipt. The receipt identifies its author through a readable
Discord user reference with notifications suppressed, retaining the stored stable ID internally.

Other authorized team-channel members see the same latest saved revision. They cannot see an
unfinished draft. An older draft cannot overwrite a newer team revision. Drafts expire after
30 minutes and are discarded on restart or restore, without extending the race deadline.

Use `/picks` after a lost response to retrieve the saved state. Repeated delivery of one
confirmation returns its original receipt. Saved own picks remain readable after results close
editing. Returned picks show the management reason and still require an open matchday and an
unexpired effective deadline. Only open matchdays appear in the selector; an existing authorized
receipt can refresh read-only after closure. An approved pick stays editable until the cutoff; a
newer submission waits for another approval while the race keeps the approved setup.

Bind an organisation's shared team channel to its parent team. It then serves the home races of all
its sub-teams, and every target names the fielding team and its opponent.

Collection needs the Gateway opt-in and an open matchday; seasons need no separate activation. Automated verification
uses offline transport and synthetic records. Live UAT requires separately authorized test-guild
configuration; never use real team picks as fixtures.


## Review submissions and manage exceptions

Open **Review team picks** from a race or matchday workspace. The internal review list filters
season, matchday and submission state. A passed deadline does not make a saved submission missing.
The detail page shows the exact target, current and approved revision, authors/timestamps,
current return reason and the complete immutable revision/decision history.

Prepare matchdays while closed, then use **Manage picks and deadline** in the matchday workspace.
The opening switch applies to every match and is independent of Discord announcement configuration.
Only open matchdays appear in the private `/picks` selector. A configured cutoff still applies.

Choose a review decision and enter its reason. Returning a revision preserves the current matchday
window and never bypasses an expired deadline. Set a match-level exception when an extension is
needed; it applies to both races. Approval applies the exact selected revision to the race.
These actions never post to Discord.

Compare the current submission with existing internal settings. Differing settings require an
explicit replacement decision. If the submission or internal settings changed while the page
was open, the save is refused and the reason remains available. Reload and review the current
version before applying another decision.

Change a race setup directly in the race editor, also after approval. **Edit race settings** on the
review page opens it. Older correction records stay visible in the decision history. A restore or
application restart invalidates open review forms; reload before deciding. Publication controls
remain separate.

## Explicit publication and public pages

Use the existing pairing settings, lobby-settings or explicit match-preview button. Publication sends
the stored race setup and needs no approved pick. Each physical Discord output
captures its own content before sending. A successful lobby graphic releases its track and lobby
fields while keeping the omitted car withheld. A settings graphic or explicit preview can release
its rendered fields. Unknown custom templates remain usable, but do not establish an additional
public field mask for website generation.

Generated public pages show a finished race (results, a match score or walkover, or a complete playoff
pairing) with its stored setup. Every other race shows only the last confirmed content version, so a
later edit, approval, website regeneration or Gateway disconnect never releases newer choices.
Automatic preview edits attach the settings graphic only when the current setup is fully published. Internal PNG caches remain private and are not
copied to public assets. The team-pick review opens with the active season; choose all seasons to see
older races. It shows confirmed fields, unpublished internal changes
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

Backups export every entity table, including immutable publication attempts, confirmed
snapshots and permanent incident history. Schemas 1 through 6 may omit the new publication files. Restore preserves exact masks,
versions, unresolved outcomes and season catalog memberships without querying Discord or resending
messages. Legacy-only publication receipts remain restorable without enabling collection. Archives
with valid private enrollment and history restore after the complete preflight. Invalid references,
pointers or publication evidence are rejected before any database wipe.


## Running one internal consumer

The application remains internal. No public interaction endpoint or team account is required.
Use the existing bot identity and run exactly one enabled CTC Gateway consumer. Keep other app
copies and development/test processes disabled for that identity. The two default workers and
32-item queue belong to that one consumer. Starting its lifecycle twice does not open another session.

The adapter uses JDA 6.7.0 for outgoing Gateway connections, reconnect/resume and rate limits.
Allow outbound HTTPS/WebSocket connectivity to Discord; keep the Manager behind its existing
private access and prod/docker authentication. No message-content intent is needed. The bot must
be able to view the bound private channels and retrieve current guild/member/role permission data.
Authorized members need current access to their exact bound channel. Existing explicit publication
controls retain their own webhook/channel permissions.

`DISCORD_PICKS_ENABLED` defaults to `false`. For the supported private deployment, set it in the
configured private app environment file consumed by `deploy/compose.yaml` through `CTC_APP_ENV_FILE`.
Pass it explicitly into the app process for other launches; a host environment variable alone is
not automatically passed into a container. Follow the deployment runbook for an app-only restart.
Do not restart the host or unrelated services to enable this feature.

Keep `DISCORD_BOT_TOKEN` in that private configuration. Never put tokens, callback URLs, private
picks or backup ZIPs in public logs, tickets or a repository. The application reuses the saved guild
and application IDs. Inspect Gateway health in management; the view does not fetch Discord data or
show the token. `DISABLED`, `MISCONFIGURED`, `CONNECTING`, `CONNECTED`, `RECONNECTING`, `STOPPED` and
`FAILED` identify runtime state. Capability readiness does not start a consumer.

Saving the global Discord configuration restarts the consumer when it is down, `FAILED` or bound to
another guild, so a corrected guild ID takes effect without an app restart.

Each member keeps at most three open dialogs of each kind (picks, lineup, incidents). A new one in the same
channel replaces the older one; a fourth in another channel is refused until one is finished.
Public `/stats` answers and autocomplete share all workers but one, so private commands always find
a free worker. A member can share one visible `/stats` answer per minute.

## Deadlines, failures and restore downtime

A matchday deadline is interpreted in Europe/Berlin. Intake requires the central manual opening
flag. Without a configured cutoff, an explicitly opened matchday accepts entries until management
closes it or all matches complete. Otherwise the exact cutoff applies, including returned picks.
A match-level exception takes precedence for both races; clearing it restores the matchday default.
An exception never opens a closed round or changes another match's cutoff.

A spring clock gap or autumn repeated time is rejected for new deadline settings. The read-only audit
reports an ambiguous effective deadline without changing it or rewriting history. Completed nonempty
matchdays close automatically after their last match. Empty planned matchdays do not auto-close, and
removing results later never reopens a round. Approval immediately locks team editing.

V39/schema 17 adds typed window fields. Existing and restored pre-17 matchdays start closed with no
pairing exceptions. Explicitly open the intended rounds after updating; old OPEN/RETURN decisions do
not reactivate intake. Their original events, payloads, receipts and publication evidence remain stored.

An unfinished wizard lasts 30 minutes; private callback continuations stop after 15 minutes.
Neither duration extends a pick deadline. A missing receipt is recovered through `/picks` and the
team's authoritative saved state. Do not assume a failed response means a transaction was rejected,
and do not ask the team to repeat a confirmation without checking its current revision first.

Webhook and bot REST requests use the configured 5-second connect and 30-second read bounds.
Queue saturation and transport faults return private failures without inventing a saved receipt.
The Gateway SDK reports reconnect state; avoid launching a second consumer to work around it.
Uncertain public delivery must follow the reconciliation procedure above before another send.

During restore, new Gateway writes are refused privately and already admitted transactions drain
through commit or rollback before the replacement. A committed restore invalidates unfinished
sessions and old confirmations. Keep outbound integrations paused during recovery qualification,
following the recovery runbook. Restore/reconnect never registers commands, publishes settings or
rebuilds public evidence from live choices. Restart the private interaction after recovery and
check the retained receipt/history. Valid private archives preserve exact channel bindings,
Equal Conditions versus numeric 0x, central openings/closures, legacy decision history and immutable public/private versions.

## Private lineups

`/lineup` runs on the same Gateway consumer and channel bindings as `/picks`. Register it with
**Register /lineup for this guild** on the private team picks page. A channel bound to a parent
team serves every race of its sub-teams, home and away. Each target names the matchday, the fielding
team, the opponent, the race and the start time.

- **Window.** A race opens when its settings post is confirmed. Management can open or close a race
  with a reason. Teams submit until one hour before the race's start; without a start time
  there is no deadline. Target labels show the start in Europe/Berlin time.
- **Drivers.** Teams choose the season's **Drivers per team** from the organisation's registered
  drivers, add new drivers by PSN ID, and confirm a shorter lineup explicitly. After confirming,
  the lineup can prefill the next race of the pairing. Guests are added by management only.
- **Overlap.** A driver fields for only one team of an organisation on a matchday. Discord, the
  management apply and the race lineup editor reject a driver who already appears for a sister
  team on that matchday. Data Audit reports historical overlaps.
- **Management.** `/admin/matchday-lineups` shows every race and team with its status. **Apply**
  replaces only that team's drivers in the race lineup and keeps the opponent and all guests. On a race
  with results it never moves a driver's points to the opponent: it keeps or rejects such a driver and
  says so. After
  the deadline management corrects a lineup with a reason. Applying never publishes; applied
  lineups appear on the website with the next site generation.

## Public stats

`/stats` answers driver and team statistics in every channel of the configured guild. Nobody needs
a role or a channel binding, because the figures are public on the website. Answers are visible
only to the member who asked.

- **Setup.** Set `DISCORD_STATS_ENABLED=true` and restart. The Gateway also connects when only
  stats is enabled; `/picks`, `/lineup` and `/incidents` then answer that they are unavailable.
  Register the command with **Register /stats for this guild** on the private team picks page.
  Startup and restore never register it.
- **Use.** `/stats driver name:<driver> [scope] [season]` or `/stats team name:<team> [scope] [season]`.
  The name list offers PSN IDs, nicknames and aliases, or team names and short names; typing an
  exact name works too. `scope` is `alltime` (the default), `current` or `season` with a chosen season.
  Answers name seasons by their name, with the year added when the name lacks it.
- **Team figures** match the website standings: a season shows the regular-season rank and group,
  matches, points, races, playoff result and top drivers; alltime adds seasons, the best result
  (with a count when several seasons share it) and, when there are any, playoff appearances and
  titles, with subteams counted for their parent team. Top drivers need saved lineups.
- **Share.** **Share in channel** posts the answer for the season it showed visibly with
  "Shared by <name>", without pinging anyone. Errors stay visible only to the member. To limit
  where `/stats` can be used and shared, restrict the command in the server's integration settings.
- **Website links.** Answers link to the website profile when `CTC_SITE_PUBLIC_BASE_URL` is set;
  the production setup defaults it to the GitHub Pages site.

## Operator rollout checklist

These are operator actions. Automated acceptance uses synthetic fixtures and offline transports;
live guild registration, messages, production changes and test-guild UAT need separate authorization.

- [ ] Select a verified release and review its acceptance evidence. Keep the Gateway off while
  configuring it and stop any other consumer using the same identity.
- [ ] Configure an isolated test guild and synthetic team channels through the existing private
  management screens. Verify exact season/team/guild/channel bindings and bot visibility.
- [ ] Set the Discord role of every team, or of its parent organisation, before activation.
  `/picks` and `/lineup` answer only members holding their team's role; others get "Picks and
  lineups need your team's Discord role."
- [ ] After separate live authorization, use **Register /picks for this guild**. It upserts only
  that guild's picks command and preserves unrelated commands. Startup/restore do not register it.
- [ ] To collect lineups, use **Register /lineup for this guild** the same way.
- [ ] To offer public stats, set `DISCORD_STATS_ENABLED=true` and use **Register /stats for this guild**.
- [ ] Perform the authorized test-guild UAT. A teammate can view the saved team revision; an
  opponent, wrong channel or revoked member cannot. An old open dialog must not bypass a revocation.
- [ ] Exercise fixed and enabled category choices, Equal Conditions and 0x, replacement/conflict,
  exact deadline closure, central opening, match exceptions, return and global closure. Check receipt recovery and
  approval lock. Generate the existing team cards before testing settings graphics. Approval must remain private until explicit publication; lobby-only output must
  still withhold the omitted car.
- [ ] Qualify backup/recovery using the existing isolated recovery procedure. Check IDs, immutable
  history, old public masks, newer private corrections and unresolved delivery. Old dialogs must
  be invalidated and recovery must not resend messages.
- [ ] Classify preconfigured unfinished races using actual publication evidence. Enable only the
  intended future seasons and the one configured Gateway consumer. Verify its health and access
  before accepting real submissions.
- [ ] Keep the existing Google Forms available until the operator deliberately retires them.
  Do not delete Forms or migrate old responses automatically.

## Incident reporting

Management prepares canonical regular or playoff reporting contexts and explicitly confirms a
future deadline. Stored cases retain immutable history and original attribution. Private `/incidents` dialogs reuse the existing connection and derive team/organization
attribution from current match roles. Reporter-only views, versioned edits and withdrawal remain
private. Command registration and activation are explicit operator steps. Durable notices and linked
threads retain their own delivery state. Management explicitly approves saved ruling versions for
the known match incident thread; corrections edit the verified known bot post. Unknown outcomes
and restored ruling work require fresh review. Saving a draft sends nothing and changes no scores.
See [Incident reporting](Incident-Reporting) for native management and backup behavior.


### Durable incident receipts and recovery


The first confirmed submission atomically queues one public receipt in the pairing channel.
Edits, withdrawal and repeated confirmations do not create another signal. The public text is:

> An incident report has been received. Details remain private until the reporting deadline.

The worker defaults off. After the complete incident rollout acceptance, explicitly configure
`app.discord.incidents.delivery-enabled=true` together with enabled outbound integrations.
The worker does not require a connected Gateway or browser and never opens reporting windows.
Every five seconds after its previous run, it discovers up to ten due windows and ten receipts
from the database. It closes due windows under their current stored deadline and captures each
active report's final immutable revision. Withdrawn reports are excluded. Detailed thread
publication is a separate operation and is not performed by the neutral receipt sender.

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
review every unresolved restored operation afresh. Then use **Resume this reporting context**
with a reason and confirmation. A stale form from before restore cannot authorize resumption.
Restarting the application does not remove the pause. Recovery-check and outbound-disabled mode
continue to block external calls regardless of the worker switch.


### Linked incident discussions

New disclosures use compact lossless `INC:` references, titles that start with pairing and race, bold labels and
frozen season year/number/name and matchday context. Technical delivery markers use a small spoiler footer. Already
captured disclosures keep their exact historical representation, and recovery still requires the
canonical marker and exact frozen content. See [Incident reporting](Incident-Reporting#readable-disclosure-headers).

After the confirmed cutoff, active frozen reports receive linked match and private stewards
threads, with a private reference back to the match discussion. Configure the exact stewards
text/forum parent, staff-role allowlist and forum tags in **Discord Config**. Every detailed post
checks current guild, type, parent visibility and bot rights. Text threads start from their own
new detailed message. Forum posts use the documented nested starter and required tags.

Public content keeps the reporting party and complete incident facts; personal submitting-account
metadata and private destination links stay internal. Stored per-step outcomes make partial
success visible. Unknown creates, ambiguous markers and deleted known objects never trigger
blind replacement. Native recovery verifies existing objects or a bounded complete absence,
including archived records and standalone public starters. Restored steps require fresh review
individually. The existing worker switch and outbound policy still control all sends. See
[Incident reporting](Incident-Reporting) for setup, recovery controls and search bounds.

## Matchday pick windows and review navigation

The matchday workspace shows **Matchday picks & event window** independently of Discord settings.
**Manage picks and deadline** opens its manual switch, ordinary cutoff and event window. A prepared
round stays closed until management opens it. Saving never publishes an announcement.

The same matchday action is reachable from pick-review status. **Match deadline exception** opens
the pairing-level cutoff, also available as **Match picks deadline** in regular and playoff match
workspaces. Leave the exception empty to inherit the ordinary matchday deadline.

The picks overview returns directly to its selected matchday, including after filtering; the
all-matchdays view does not invent a return target. Window forms reject stale versions or restored
sessions and retain the entered values. Reload the current form before another attempt.

## GT7 category in lobby graphics

The selected car's structured metadata supplies **Filter by Category** in internal race details,
pick review and newly generated lobby graphics. Supported values are Gr.1, Gr.2, Gr.3, Gr.4
and Gr.B. Other or unknown classes show a dash. A custom pool name or One-Make label does
not determine the GT7 category. Graphics regenerate and publish explicitly; old publication
records and withheld full car identity stay unchanged. Custom templates may use `v.categoryFilter`.

## Choose weather for private picks

After time progression and time of day, choose **Preset** or **Custom**.

- Preset selects exactly one existing weather code.
- Custom first selects 6, 7 or 8 slots, then fills each position independently.
  Codes may repeat. `? · Random` is an additional Custom choice.
- Each menu contains at most 25 codes. Use **Next** or **Previous** for the other page.
  S01–S18 and C01–C06 are available on every layout. R01–R08 require rain to be
  verified available under **Tracks → Edit → Time & weather**. Reviewed defaults can be imported
  through [GT7 Sync](GT7-Sync#import-reviewed-layout-defaults); manual settings stay protected. Unknown rain is labeled.

Replacing picks preselects recognized saved mode, slot count and codes. Use
**Keep selected weather** or the per-slot keep button to retain them. The final
review includes **Change weather** and a menu to change one Custom slot while
keeping the rest of the draft. Reducing the slot count retains the selected
positions within the new count. Only **Confirm submission** stores a revision.

A new confirmation checks the selected layout's current rain policy again.
Existing historic strings and receipt replay remain unchanged. Unsupported old
free text requires an explicit new choice when replacing picks. Weather retains
its ordered string in backup/restore, review, publication and lobby graphics.

See [verification](https://github.com/jegr78/ctc-manager/blob/master/docs/verification/pick-weather-selection.md)
and [PR #395](https://github.com/jegr78/ctc-manager/pull/395).


## Private picks messages

The `/picks` wizard updates its current private reply as you move through the steps.
Modal submissions replace the private source message and its controls. Discord's native
"Only you can see this" footer remains visible. A public or missing source receives a new
private reply, and oversized output remains complete in additional private chunks.
Session ownership, current access, deadlines and restore invalidation still apply.


## Application commands in new match channels

New channels created by CTC Manager explicitly allow **Use Application Commands** for the
participating team roles. This applies to regular, playoff and placement phases, including a
single shared role. The Manager reads the new channel back and verifies the grant before saving
the association or announcing its creation. A failed audit uses the existing channel cleanup.

Existing manual channel permissions remain unchanged. Linking an existing channel, repeating
creation for an already linked match and moving a channel to an archive do not rewrite its grants.
Everyone visibility denial, management/mention restrictions and bot member rights remain unchanged.
Command registration and production activation are still separate operator actions.

The bot must hold **Use Application Commands** at guild level to grant it in a new channel.
Discord permits channel creation to allow or deny only permissions the bot itself has. See
[Create Guild Channel](https://docs.discord.com/developers/resources/guild#create-guild-channel).
Application-specific restrictions under Integrations still apply. Verify invocation with a normal
participant account; owner and administrator accounts bypass Discord command restrictions.
