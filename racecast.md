# racecast

racecast (GT Racing Broadcast) is the broadcast tool for CTC streams. It can use CTC Manager as its league service: racecast loads a match from CTC Manager, lists the match's races, shows the live score of both teams in the stream and sends each race's classification back as a result draft.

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

Every match page shows its **racecast reference** under Schedule & roles, for example `match-3f2c…`. A playoff matchup shows its reference above its races (`playoff-…`). Enter the reference in the racecast Control Center and load the event.

racecast can also offer the matches to choose from: CTC Manager lists every match and playoff matchup whose first race starts between 24 hours ago and 14 days ahead, sorted by start, at most 50. A match without a start time is not in the list; load it by its reference.

racecast then lists the races in the order they are played: by start time, races without a start time last. Each race is titled with its own home team, for example "Race 2: VRX vs ADR". The only race of a match has no number.

A bye, a walkover or a match without races has no reference, because there is no race to broadcast.

## Live score

When the match is loaded, racecast offers the widget **Live score**. During a race it shows both teams with their live points, computed by CTC's own scoring for the phase. The teams keep the match order in every race, even when the second race swaps home.

- A match with one race shows the race's points.
- A match with several races switches every eight seconds between the current race ("T-ALF · Race 2") and the match total ("T-ALF · Total"). The total adds the stored results of the other races to the current race.

- A driver counts only when the name in racecast's roster equals the driver's PSN ID or one of their aliases, ignoring case. Similar names do not count. Add the roster name as an alias on the driver page.
- Drivers count for the team of the race's lineup, or of their season team when the race has no lineup. Drivers of neither team count for nobody.
- Qualifying points come from racecast's qualifying session of the same race. Without one the score has no qualifying points.
- Positions an admin enters on the race's live positions page count as well, for drivers without a racecast sender or in manual mode. See [Live scoring](Live-Scoring).
- The live score never stores anything.

## Result drafts

After a race racecast sends the final classification. CTC Manager keeps it as a draft and stores nothing yet. racecast shows "Waiting for review", or the names it could not match, with a link to the review.

1. Open the link, or **Review** under Integrations → racecast → Result drafts.
2. The race's results editor opens prefilled: positions and fastest lap of the matched lineup drivers, qualifying from racecast's qualifying session. Without a qualifying session the qualifying column keeps its values and a note asks you to fill it in. Above the table CTC Manager lists drivers it could not match, drivers outside the lineup and lineup drivers without a position.
3. Correct the rows and select **Save Results**. Only then is the result stored and the match score updated. racecast then shows the result as stored.

A new send for the same race replaces the draft. If that happens while you review, saving is rejected and you reload the review. **Discard racecast draft** drops a draft without storing anything.

## Broadcast graphics

When racecast loads a match, CTC Manager lists every graphic it has already generated for each race. racecast installs them in its graphic slots of the same name, so a league connected to CTC Manager no longer needs Drive links in the racecast Sheet. The Sheet's aliases still decide which slot a name fills.

| Name | Where CTC Manager generates it |
|---|---|
| Overlay | Race page, HUD overlay graphic |
| Lineups | Race page, lineup graphic |
| Race Info | Race page, settings graphic |
| Lobby Settings | Race page, lobby settings graphic |
| Matchups | Matchday page, pairings graphic (download or Discord post); for a playoff race the round's overview graphic |
| Schedule | Matchday page or playoff round, schedule graphic |
| Power Rankings | Power Rankings page; the graphic of the matchday or playoff round, else of the nearest earlier stand back to Pre Season, from a download, a Discord post or a 16:9 social share download. Saving another order removes the graphic until the next download |
| Standings | Discord post or 16:9 social share download of the regular season standings; a group phase gets one table of all teams |

After these, each race lists the season's [info graphics](Info-Graphics) marked **Show in stream**, named by their title. CTC Manager renders them on request, so they need no extra step.

A graphic appears only after it was generated once. Generating it again replaces it for the next event load. The matchday overview download is not kept; the pairings graphic shows the same matches. Restoring a backup removes these graphics like the other generated graphics, so generate them again afterwards.

## Provisional scores graphic

When racecast sends a race's result, CTC Manager draws the provisional scores graphic from it, with the same points the live score showed. racecast picks it up a few seconds after the finish and lists it for the Director, who takes it on air. A classification with a driver CTC Manager cannot match, or a driver outside the race's lineup, gets no graphic, so nothing incomplete reaches the stream. The graphic needs the team cards of both teams. A new version of the result replaces the older graphic, a discarded draft loses its graphic, and after a restart or a restore CTC Manager draws the graphic of every open draft again. A draft an admin saved before its graphic was drawn gets none, because the saved result may differ from the draft.

## Access

- racecast authenticates with its key only. The admin login does not work for racecast, and a racecast key does not open the admin.
- On a local development instance (`dev`, `local`) the racecast endpoints are open like the rest of the application.
- Keys and result drafts are not part of backup archives. Restoring a backup keeps them.
