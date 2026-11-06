# Team penalty points

Team penalty points are an additional adjustment to the team score of one race leg. Enter the final driver classification first. It already includes the drivers' retrospective time penalties. The Manager does not change race times or derive numbers from a stewards' ruling.

Under the 2027 rule, one retrospective penalty second equals one team penalty point. Enter each team's complete total. The Manager offsets the two totals, then subtracts the difference from the team with the larger penalty total. Each official team score has a minimum of zero. Driver points stay unchanged.

| Gross score | Complete penalties | Net deduction | Official score |
|---|---|---|---|
| 80:70 | 0:0 | 0:0 | 80:70 |
| 80:70 | 20:10 | 10:0 | 70:70 |
| 80:70 | 15:15 | 0:0 | 80:70 |
| 80:70 | 100:110 | 0:10 | 80:60 |
| 80:70 | 100:0 | 100:0 | 0:70 |

## Record or correct a total

1. Open the race detail and select **Team penalty points**.
2. Check the teams and the current gross, penalty, net-deduction and official columns.
3. Enter both complete, nonnegative penalty totals and an internal correction reason.
4. Save. Each save adds a permanent revision with its manager identity and the gross score at that moment.

Enter zero to reset a team's total. Previous revisions remain in the history, including zero resets. If another manager changed the totals, the results changed, or a restore/restart occurred while the form was open, reload and review the current state before submitting again. A rejected correction leaves the previous totals intact.

Corrections require driver results and two participating teams. A bye or walkover cannot receive a correction. Reopen a decided playoff explicitly before editing its penalties; the existing restrictions on dependent rounds still apply.

## Results, imports and publication

The official score immediately updates the parent match and playoff totals used by standings, winners and alltime team statistics. Each leg offsets its own penalties before the legs are added, including legs with reversed home/away teams. Repeated aggregation does not apply a deduction twice.

Later result corrections use the current driver points and retain the saved penalty totals. Results-only CSV/Sheets replacement retains the original race ID when the mapping is unambiguous. An ambiguous replacement is rejected before drivers or results are changed. Permanent history also prevents ordinary deletion, participant reassignment and manual quick-score replacement or conversion to a walkover. Resetting penalties to zero does not remove these protections.

Regenerate affected graphics and the public site after a correction, then explicitly publish the corrected result. Saving a penalty does not send a Discord message. Public results and default race graphics show numerical adjustments. Internal reasons and manager identities remain on the management page and in administrative backups.

Older races without any correction retain their existing score behavior. Recording a correction, including an explicit zero reset, applies the official-score zero floor to that race.

## Backup and audit

Schema 13 stores all immutable revisions and captured race, pairing and team references. Schemas 1 through 12 remain importable without penalty history. Restore rejects invalid totals, participant identity, revision sequences and private correction metadata before deleting live data.

The [Data Audit](Data-Audit) reports inconsistent team penalty history without changing it. When invalid history prevents a meaningful score comparison, the audit reports the problem and skips that aggregate comparison.

## Disqualification points

Under the 2027 rule a driver DSQ contributes 20 team penalty points. Include them manually in the complete team total. Recording or clearing a [driver disqualification](Driver-Disqualifications) changes driver race points and reaggregates team scores, but never changes these saved penalty totals automatically. Review them after a DSQ correction, then regenerate and explicitly publish the corrected result.
