# racecast

racecast (GT Racing Broadcast) is the broadcast tool for CTC streams. It can use CTC Manager as its league service: racecast loads a match from CTC Manager, lists the match's legs as its races, shows the live score of both teams in the stream and sends each leg's classification back as a result draft.

## Connect a racecast profile

1. Open **Integrations → racecast** in the admin.
2. Enter a label for the racecast profile or broadcaster, for example "Streaming PC", and select **Issue key**.
3. Copy the key at once. It is shown only this one time; CTC Manager stores only a hash of it.
4. In the racecast Control Center, set the profile's league service:
   - `LEAGUE_SERVICE_URL`: the **Service URL** shown on the racecast page, for example `https://ctc.example/racecast`.
   - `LEAGUE_SERVICE_KEY`: the key you copied.

Each racecast profile gets its own key. Lost a key? Issue a new one and revoke the old one.

## Revoke a key

Select **Revoke** next to the key. racecast profiles that still use it are rejected from the next call on. Revoked keys stay listed with the time of revocation.

## Load a match in racecast

Every match page shows its **racecast reference** under Schedule & roles, for example `match-3f2c…`. A playoff matchup shows its reference above its legs (`playoff-…`). Enter the reference in the racecast Control Center and load the event.

racecast can also offer the matches to choose from: CTC Manager lists every match and playoff matchup whose first leg starts between 24 hours ago and 14 days ahead, sorted by start, at most 50. A match without a start time is not in the list; load it by its reference.

racecast then lists the legs in the order they are played: by start time, legs without a start time last. Each leg is titled with its own home team, for example "Leg 2: VRX vs ADR".

A bye, a walkover or a match without legs has no reference, because there is no race to broadcast.

## Live score

When the match is loaded, racecast offers the widget **Live score**. During a leg it shows both teams with their live points, computed by CTC's own scoring for the phase. The teams keep the match order in every leg, even when the second leg swaps home.

- A match with one leg shows the leg's points.
- A match with several legs switches every eight seconds between the current leg ("T-ALF · Leg 2") and the match total ("T-ALF · Total"). The total adds the stored results of the other legs to the current leg.

- A driver counts only when the name in racecast's roster equals the driver's PSN ID or one of their aliases, ignoring case. Similar names do not count. Add the roster name as an alias on the driver page.
- Drivers count for the team of the leg's lineup, or of their season team when the leg has no lineup. Drivers of neither team count for nobody.
- Qualifying points come from racecast's qualifying session of the same leg. Without one the score has no qualifying points.
- Positions an admin enters on the leg's live positions page count as well, for drivers without a racecast sender or in manual mode. See [Live scoring](Live-Scoring).
- The live score never stores anything.

## Result drafts

After a leg racecast sends the final classification. CTC Manager keeps it as a draft and stores nothing yet. racecast shows "Waiting for review", or the names it could not match, with a link to the review.

1. Open the link, or **Review** under Integrations → racecast → Result drafts.
2. The leg's results editor opens prefilled: positions and fastest lap of the matched lineup drivers, qualifying from racecast's qualifying session. Without a qualifying session the qualifying column keeps its values and a note asks you to fill it in. Above the table CTC Manager lists drivers it could not match, drivers outside the lineup and lineup drivers without a position.
3. Correct the rows and select **Save Results**. Only then is the result stored and the match score updated. racecast then shows the result as stored.

A new send for the same leg replaces the draft. If that happens while you review, saving is rejected and you reload the review. **Discard racecast draft** drops a draft without storing anything.

## Broadcast graphics

When racecast loads a match, CTC Manager lists every graphic it has already generated for each leg. racecast installs them in its graphic slots of the same name, so a league connected to CTC Manager no longer needs Drive links in the racecast Sheet. The Sheet's aliases still decide which slot a name fills.

| Name | Where CTC Manager generates it |
|---|---|
| Overlay | Race page, HUD overlay graphic |
| Lineups | Race page, lineup graphic |
| Race Info | Race page, settings graphic |
| Lobby Settings | Race page, lobby settings graphic |
| Matchups | Matchday page, pairings graphic (download or Discord post); for a playoff leg the round's overview graphic |
| Schedule | Matchday page or playoff round, schedule graphic |
| Power Rankings | Power Rankings page; the latest graphic of the season's year and number from a download, a Discord post or a 16:9 social share download, also during the playoffs |
| Standings | Discord post or 16:9 social share download of the regular season standings; a group phase gets one table of all teams |

After these, each leg lists the season's [info graphics](Info-Graphics) marked **Show in stream**, named by their title. CTC Manager renders them on request, so they need no extra step.

A graphic appears only after it was generated once. Generating it again replaces it for the next event load. The matchday overview download is not kept; the pairings graphic shows the same matches. Restoring a backup removes these graphics like the other generated graphics, so generate them again afterwards.

## Provisional scores graphic

When racecast sends a leg's result, CTC Manager draws the provisional scores graphic from it, with the same points the live score showed. racecast picks it up a few seconds after the finish and lists it for the Director, who takes it on air. A classification with a driver CTC Manager cannot match, or a driver outside the leg's lineup, gets no graphic, so nothing incomplete reaches the stream. The graphic needs the team cards of both teams. A new version of the result replaces the older graphic, a discarded draft loses its graphic, and after a restart or a restore CTC Manager draws the graphic of every open draft again. A draft an admin saved before its graphic was drawn gets none, because the saved result may differ from the draft.

## Access

- racecast authenticates with its key only. The admin login does not work for racecast, and a racecast key does not open the admin.
- On a local development instance (`dev`, `local`) the racecast endpoints are open like the rest of the application.
- Keys and result drafts are not part of backup archives. Restoring a backup keeps them.
