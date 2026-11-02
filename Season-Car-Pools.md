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
saved race cannot be reopened, edited or removed. Mode changes also refuse saved car selections.
Cars referenced by frozen membership cannot be deleted.

The category race-selection workflow is delivered separately in #276. The pool configuration
step already preserves a nullable race entry reference in backups and refuses old endpoints that
would save a category car without its entry or discard a saved entry during results overwrite.

## Backup and audit

[Backup & Restore](Backup-and-Restore) includes the mode, state, entry and clause IDs and exact
frozen membership. Restore never recalculates membership from the current catalog. Schema 4
requires its three pool data files even when empty; supported older fixed-only backups default
missing pool fields to fixed cars and draft state.

Before replacing data, import checks relationships, complete category selections, membership,
byes and duplicate use by the effective home team. It rejects malformed retained scalar fields,
duplicate IDs and an excessive reference-row budget before accumulating unsafe payloads.
[Data Audit](Data-Audit) reports inconsistent pools and saved references without changing them.
