# Social media share kit

The share kit helps you post CTC news on Instagram, Facebook, X, YouTube Community and Bluesky by hand. CTC Manager posts nothing itself. It gives you the graphic in the right format and a proposed English text per platform.

## Where to find it

| Post | Page | Appears when |
|---|---|---|
| Pairings | matchday, section **Graphics** | the matchday has a match that is not a bye |
| Results | matchday, section **Graphics** | at least one pairing has a result |
| Match result | match, section **Social media** | the match has a result |
| Standings | **Standings** of a regular season phase, without a group selected | the table has teams |
| Power rankings | **Power Rankings**, button **Social media** below the team order | always; the page uses the order you submitted |

The match result graphics need the team cards of both teams, like the existing match results download.

Standings and power rankings with more than ten teams split into several 4:5 pages of at most ten rows, for an Instagram carousel. The preview shows the first page, and **4:5 PNG** downloads all pages as one ZIP. Twelve teams become two pages of six. The 16:9 standings download replaces the racecast Standings graphic, and the 16:9 power rankings download replaces the racecast Power Rankings graphic.

## Graphics

| Format | Size | For |
|---|---|---|
| 16:9 | 1920×1080 | X, Facebook, Bluesky |
| 4:5 | 1080×1350 | Instagram feed, YouTube Community |

The previews render when you open the disclosure, which takes a few seconds. **16:9 PNG** and **4:5 PNG** download the files. The 16:9 download is the same graphic a Discord post uses, and racecast shows it as the Matchups graphic. Previews and portraits do not replace that graphic.

The 4:5 portraits have a fixed design. A custom template from the template editors changes only the 16:9 graphic. Only the 16:9 pairings download replaces the racecast Matchups graphic.

## Texts

Results texts list only played pairings, by start time. The long texts mark a walkover "(walkover)" and name the winner of a level score the race-winner tie-break decided; the X and Bluesky text uses "(w/o)" and "(TB: T-DEL)". Power rankings texts keep the rank of each team in the submitted order, like the graphic, which leaves out replaced teams. A single match result leads with the winner, for example "ADR beat TBR 60:56 in Matchday 5".

| Text | For | Content |
|---|---|---|
| X and Bluesky | X, Bluesky | the pairings by short name, the link and three hashtags, at most 280 characters; pairings that do not fit become "and N more" |
| Facebook and YouTube Community | Facebook, YouTube Community | season and matchday, every pairing with its start (UK time), the link and five hashtags |
| Instagram | Instagram | like Facebook, with "link in bio" instead of the URL, because Instagram captions do not link |

Edit a text in its box before you copy it. **Copy** copies the box; without it, select the text and copy it by hand. Nothing is stored, so reloading the page brings back the proposal.

The link points to the matchday page of the public website. It is added only when `ctc.site.public-base-url` is set (production sets it) and the season is one the website publishes. The page exists only after the next website publication.
