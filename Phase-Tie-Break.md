# Phase tie-break

From the 2026 playoffs on, every playoff and placement match needs a winner. A phase can therefore enable **Tie-break by race winner**: when both official team totals of a pairing are equal, the team whose driver wins the race takes the match.

## Turn it on

1. Open the phase in the season and select **Edit**.
2. Check **Tie-break by race winner** and save.

The setting is available for every phase type: regular, placement and playoff. It is off by default, and existing phases keep it off. You can also set it when you create a phase or a playoff.

The setting locks as soon as the phase has a scored pairing: a match with a score or walkover, a playoff matchup with a score or winner, or any race with driver results. Byes do not count. Decide before the first result is entered. Historical seasons that are imported later keep it off unless you enable it before importing their results.

## Who wins

- Only a pairing whose official totals are equal is affected, after team penalty points. A penalty can therefore create the tie.
- The deciding race is the first race with driver results, ordered by start time; races without a start time come last.
- The race winner is the driver classified first. A disqualified winner is moved behind everyone else, so the next driver decides.
- The driver counts for the team they scored for in that race, including guests and sub-teams of the parent team.
- Walkovers and byes are never ties.

The tie-break win counts like any other win: the phase's full win points for the winner, the loss points for the other team. Points for and against keep the equal totals, and Buchholz uses the win as usual.

## Quick scores

A whole-match quick score with equal totals is rejected in a phase with the tie-break: *Enter driver results for at least one race to break the tie.* Enter the driver results instead.

## Playoffs

**Determine winner** decides a tied matchup itself and records the reason *Tie-break: winner of race N*, or *Tie-break: winner of the race* when the matchup has one race. The matchup is marked as decided by tie-break and the winner advances as usual. Setting the tie-break winner manually needs no reason; choosing the other team still does. Reopening a matchup clears the marker.

## Where it shows

- Standings, team statistics and `/stats` count the tie-break win.
- The admin matchday page highlights the winner and shows *tie-break* next to the score; the Swiss round workspace highlights the winner.
- Results graphics show the badge **TIE-BREAK** on the winner's side:
  - **One race:** the race results graphic (scorecard) marks the winner and shows the badge.
  - **Several races:** only the match results graphic shows the tie-break. The scorecards of the individual races keep their own race result.
- The admin race page and the public matchday page follow the same rule: a single-race pairing shows the winner with *Won on tie-break* / **TIE-BREAK** instead of a draw.

Graphics and the public site are not regenerated automatically. Regenerate and publish them as usual.

### Custom graphic templates

Custom results and match results templates receive two additional variables:

| Variable | Meaning |
|----------|---------|
| `homeIsTieBreakWinner` / `awayIsTieBreakWinner` | True if that team won the tie on tie-break (race results: single-race pairings only) |

`homeIsWinner` and `awayIsWinner` already include a tie-break win, so existing custom templates mark the right winner without changes. Add the badge yourself if you want it.

## Backup and audit

Backup schema 28 stores the phase setting, the tie-break winner of a match and the tie-break marker of a playoff matchup. Archives through schema 27 restore without tie-breaks; an older archive that carries tie-break data is rejected before any wipe. Restore checks that every stored decision belongs to a tied, played pairing in a phase with the tie-break, and that the winner is one of the two teams.

The [Data Audit](Data-Audit) reports tied matches without a tie-break winner, stored winners that break the rule or differ from the race winner, and invalid playoff tie-break decisions. It never changes a result.
