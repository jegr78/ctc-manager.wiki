# Live scoring

During a leg CTC Manager computes provisional points for both teams. They appear in racecast's **Live score** widget and on a public live page that commentators and viewers open without logging in. Positions come from racecast telemetry, from positions an admin enters, or from both in the same leg.

Nothing on this page stores a result. The official result is still saved in the leg's results editor.

## Where to find it

Race, match and playoff matchup pages show **Live positions** for each leg of a pairing that is broadcast: not for a bye, a walkover or a matchup whose teams are not set yet. The button opens `/admin/races/<id>/live`.

## Live positions page

The page lists the drivers of the leg's lineup with their team, race position, qualifying position, fastest lap and provisional points. Above the table it shows the leg points, the match total and a chat line such as `Provisional: VRX 31 : 27 ADR · Leg 1` to copy into Discord or the stream chat.

### Modes

- **Telemetry:** drivers whose racecast sender reports a position keep it. Enter race positions only for drivers without a sender. When telemetry places every driver but one, the remaining driver takes the single free position by himself.
- **Manual:** only the entered positions count. Telemetry is ignored.

**Take over current order** copies the current race and qualifying order into manual mode, for example when the telemetry has gaps and you want to correct it by hand.

### Source column

| Label | Meaning |
|---|---|
| telemetry | The position comes from racecast. |
| telemetry · stale | racecast has sent nothing for this driver for 30 seconds. He keeps his last position until telemetry resumes or you enter one. |
| no sender | racecast reports the driver without a sender (disconnected, no data, estimated, retired). The entered position counts. |
| manual | Entered on this page in manual mode. |
| result | The leg already has saved results. |

Enter the driver's actual position in the race. If telemetry later reports that position for another driver, the entered driver moves to the next free position and the row shows the shift, for example `P3 → P4`. If two drivers report the same position, the page shows a warning and both keep it until you correct it.

Positions run from 1 to 12, each race and qualifying position once. Exactly one driver holds the fastest lap. A fastest lap entered here wins over telemetry.

### Saving

**Save live positions** stores the entered positions. If another admin saved in between, the page asks you to reload first. A leg with saved results cannot take live positions any more; change those in the results editor.

## Public live page

The **Public live page** block on the match or playoff matchup page and on each leg's live page issues the link:

1. Select **Issue public link** and copy the link.
2. Share it with commentators and viewers.
3. **Issue new link** replaces the link; the old one stops working at once. **Revoke link** switches the page off.

The page shows each leg as Final, Live or Upcoming, the drivers' positions and points of the live leg, and the match total. "Provisional" marks the live leg and the total while a leg is unsaved. The page refreshes by itself.

The link uses the Funnel address set in `CTC_LIVE_PUBLIC_BASE_URL`. Without it the link uses the admin's own address, which only works inside the tailnet. The hint below the link gives the path for another host.

## Saving the result

After the leg, open **Open in results editor** on the live positions page. The editor opens prefilled with the live race positions, qualifying positions and fastest lap. Drivers without a live position get zero and a note. Check every row, then select **Save Results**. Saving deletes the leg's live state; the public page shows the leg as Final.

A racecast result draft for the same leg wins over the live prefill. See [racecast](racecast).

## Limits

- Drivers are matched by PSN ID or alias, exactly as for the racecast live score. A driver racecast names differently needs that name as an alias.
- A team without a lineup for the leg falls back to its season drivers. That fills the grid with drivers who do not race and leaves gaps open. Set the lineup before the leg.
- Until racecast sends the game position for every car (gt-racing-broadcast #1630), mixing telemetry and entered positions in one leg can place drivers wrong. Use **Manual** together with **Take over current order** until then.
- The public page allows 120 requests per minute per viewer.
