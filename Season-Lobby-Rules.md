# Season lobby rules

Existing and newly created seasons use **Previous CTC rules** until management explicitly selects
**CTC 2027** under **Edit season → Lobby rules**. Select the profile before configuring races,
collecting private picks or preparing a publication. Any saved setup, private selection history
or publication attempt freezes the profile, including failed or retired attempts. Season metadata
can still be edited.

The previous profile keeps the checked grid start, Real race slipstream and Flag Rules Off.
CTC 2027 lets the home team choose the checked grid start or Rolling Start and Real or Weak
race slipstream. Flag Rules are On. Both profiles retain ten-minute qualifying without a one-shot
restriction, qualifier slipstream Off and the other existing fixed CTC settings. The lobby screenshots
identify available fields; their selected sample values do not change those rules.

Choose start type and race slipstream in the native race editor or private pick wizard. Management
reviews and corrections carry the same values. Forms opened before a permitted profile change
require a reload; **Refresh choices** explicitly loads the current race context without saving.
Saving or approving settings does not publish them. Existing explicit publication actions capture
immutable content, and public output reveals only confirmed fields.

Backup schema 14 preserves the profile and race choices in settings, private revisions, corrections
and publication captures. Schemas 1 through 13 restore the previous profile and its exact original
fingerprints, publication hashes and masks. Current archives require explicit valid choices and
are validated before any wipe. The read-only audit reports inconsistent lobby rules separately.
Custom settings/lobby templates can use `lobbyRulesProfile`, `startType`, `slipstream`, `flagRules`,
`qualifyingMinutes` and `qualifierSlipstream`. Unknown custom-template coverage discloses no new fields.


[Tyre selections](Tyre-Selections) use this explicit profile rather than the calendar year. Sports is available only for a saved explicit One-Make in a frozen CTC 2027 category pool; Racing remains available.

The match settings summary omits flag rules and qualifying duration because they are fixed season defaults. The full lobby-settings graphic still includes these reference values. Regenerate existing settings graphics explicitly to apply the built-in template change.
