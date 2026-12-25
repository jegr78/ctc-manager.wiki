# Season car pools

A season uses either fixed car choices or a category pool. Existing seasons and new seasons start
with fixed cars. Changing the mode is an explicit action in the season editor; historical races
are never converted into category selections.

## Configure a category pool

1. Open the season's edit workspace and follow the Cars section link.
2. Choose Category pool and save the pool mode.
3. Give the first entry a label and choose its required GT7 category.
4. Optionally restrict its drivetrain and exact four-digit model year.
5. Use Add alternative clause to add another way for a car to qualify, then save the entry.
6. Review Local eligibility preview and add any other entries the season needs.
7. Freeze complete pool once the entries are nonempty and have no shared cars.

The controls use ordinary form submissions and work without JavaScript, including adding and
removing clauses. Errors retain the submitted label, conditions and invalid year value so they
can be corrected in place.

All supplied conditions inside one clause must match. Alternatives inside one entry are combined
with OR, and a car matching multiple alternatives appears only once. Two useful combined entries
are Gr.3 MR + Gr.3 RR and Gr.4 FR + Gr.4 MR. Gr.2 with model year 2016 includes the 2016 Honda NSX
CONCEPT-GT, Lexus RC F GT500 and Nissan GT-R NISMO GT500 when those accepted local values exist.

A missing drivetrain or year in a clause means any drivetrain or year. A car with unknown metadata
cannot satisfy an explicit filter for that value. Unknown category never qualifies. The preview
lists the actual local car names and explains missing metadata. These screens never fetch remote
catalogs; review or sync car metadata first when necessary.

Different entries must have disjoint memberships. The preview names overlapping entries and their
shared car IDs. Empty entries, duplicate clauses and cross-entry overlaps prevent freeze.

## Frozen membership

Freeze stores the exact eligible car IDs and protects the entry labels and conditions. Later
catalog syncs, new cars and metadata corrections do not change the frozen choices.

An unused frozen pool can be reopened explicitly. Reopening keeps its definitions but clears the
old snapshot; review the current local preview before freezing again. A pool referenced by any
saved race or confidential pick history cannot be reopened or switched to another mode. Mode changes also refuse saved car selections.
Cars referenced by frozen membership cannot be deleted.

## Add choices after freezing

Use **Add pool entry** in the season editor to add a category or One-Make without reopening the pool. **Add and freeze entry** stores the new entry's exact membership immediately. The new entry must be nonempty and share no cars with an existing frozen snapshot. Existing labels, conditions, membership, order and submitted picks remain unchanged. A draft-save form cannot silently become a frozen addition if another manager changes the pool state; reload and use the displayed action.

An existing frozen entry cannot be edited or removed. Use **Reopen unused pool** only before any race or pick history references the pool. Track choices are maintained separately in the season track pool.

## Select the race car

Open race setup, choose the pool entry, then choose one of its frozen member cars. All drivers
use that concrete car. Saving consumes the entire entry for the effective home team in that
season. Choosing MR from a combined MR + RR entry also makes its RR members unavailable to
that home team. Other teams keep their own use of the entry.

The effective home team comes from the override of the second race when present, otherwise the regular
pairing or playoff matchup. Byes consume nothing. Editing the current race excludes its own
selection, so its member car can change within the same entry. Replacing the entry, explicitly
clearing both fields, or deleting the race releases the old use.

Consumed entries are disabled and explained in race setup. Changing the home team or entry
refreshes the choices. Without JavaScript, use Refresh choices before selecting the concrete
car. Refresh does not save the race. Invalid input and unavailable submitted selections remain
visible for correction. A simultaneous conflicting save asks for a reload and retains the
stored selection and settings. Deleting an old matchday view also checks whether its loaded
races have moved; reload before retrying so target-season selections remain intact.

Leaving both selection fields empty keeps an unconfigured draft. A partial pair, unfrozen pool,
foreign entry or car outside its exact frozen membership is rejected. Fixed-car seasons retain
their existing concrete-car and track restrictions.

## Read saved setup

Race details, race lists, result entry and the match/matchday race summaries show the concrete
one-make car together with the saved pool-entry label. Public matchdays and settings graphics
show the same context. Long labels wrap, and label text is escaped. An unconfigured draft has
no empty category placeholder. A pool label never replaces the required concrete car.

Custom settings templates retain `carName` for the concrete vehicle. The optional
`poolEntryLabel` contains the saved category label and is empty for fixed-car races. The
settings template editor documents this variable and its preview shows an example category.
Discord settings publication uses the existing generated graphic; saving or reading setup
adds no publication action. Calendar events retain their pairing/time/duration format.

## Preserve selections during results import

CSV and Sheets overwrites preserve configured category race IDs, concrete cars, entries,
settings and effective home ownership. A single existing race can be matched even if the
scorecard lists the teams in reverse order. Races with swapped home teams require a distinct effective home for
each saved and incoming race. Counts and ownership must agree. An ambiguous overwrite rejects
the entire import before deleting races or creating drivers; edit those results individually.

## Backup and audit

[Backup & Restore](Backup-and-Restore) includes the mode, state, entry and clause IDs and exact
frozen membership. Restore never recalculates membership from the current catalog. Schema 4
requires its three pool data files even when empty; supported older fixed-only backups default
missing pool fields to fixed cars and draft state.

Before replacing data, import checks relationships, complete category selections, membership,
byes and duplicate use by the effective home team. It rejects malformed retained scalar fields,
duplicate IDs and an excessive reference-row budget before accumulating unsafe payloads.
[Data Audit](Data-Audit) reports inconsistent pools and saved references without changing them.

## Prepare a future season

Keep existing fixed seasons and saved races as they are. Review or sync the local car catalog,
accept a proposed year only after checking its evidence, and keep a year explicitly unknown when
appropriate. Create the future season, choose its mode and define its clauses. Preview unknown
metadata and overlaps before freezing. A later catalog correction applies to future pools; it
cannot replace the exact membership of a used frozen pool.

Data Audit separates pool integrity problems from Car eligibility information. Unknown category
cannot satisfy category clauses. Unknown drivetrain or year only excludes a car when that value
is explicitly filtered. These notices do not repair metadata or classify an unknown-year vehicle
as fictional. Backups preserve accepted source decisions, explicit unknowns and derived entry use.

Explicit CTC 2027 One-Makes may choose Sports or Racing tyres. A filtered category with one frozen member remains a category and does not gain Sports permission. Every race still uses one concrete car for all drivers and consumes its entry once per effective home team for the season. See [Tyre selections](Tyre-Selections).
