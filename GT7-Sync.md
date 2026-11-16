# GT7 Sync

GT7 Sync imports cars and tracks from the official Gran Turismo catalog and lets
administrators select metadata updates for existing cars.

## Sources and accepted metadata

The official [GT7 car list](https://www.gran-turismo.com/gb/gt7/carlist/) supplies
car identity, images, category and drivetrain. Categories are Gr.1, Gr.2, Gr.3,
Gr.4, Gr.B, Gr.N and Gr.X; unknown markers stay unknown. AWD normalizes to 4WD.
Car names never determine classification.

[GTPlus](https://gtplus.app/gt7/cars) supplies candidate model years joined by the
numeric GT7 ID. The parser reads structured records without executing downloaded
JavaScript and excludes engine-swap variants. A four-digit candidate becomes an
accepted year only when its last two digits match the official name's year suffix.
No century pivot constructs a year. Reviewed corrections assign 2025 to car3599
and car3606. A source failure leaves official catalog import available.

A conflicting candidate, or one without a corroborating suffix, remains proposed
for manual review. Existing accepted years survive source changes. Car editing
shows source evidence and lets administrators set each field independently.
Changing a value creates its manual override. Clearing an accepted year protects
it as explicitly unknown; the checkbox also supports explicit unknown values on
new records. Uncheck an unchanged override to permit future source enrichment.

## Review and import

1. Open GT7 Sync and choose **Fetch & Compare**.
2. Review new entries, available metadata updates and identity or metadata warnings.
3. Select new imports, existing car metadata updates and missing track images separately.
   Metadata and track-image updates start unchecked. Search, sorting and pagination retain all selections; each
   selection kind has its own count and bulk controls.
4. Submit **Import Selected**. The service re-fetches the sources and compares
   them with the saved preview and locked local car state. Changed or expired
   previews require a fresh review. Preview lifetime is 20 minutes.

Metadata updates preserve car UUIDs, images, season pools and race references.
Name-only legacy matches, differing IDs and duplicate IDs require identity review;
they never silently acquire a source ID. The preview links known local records to
the car editor. Import results distinguish new cars from metadata updates and show
individual warnings.

## Tracks and images

The official [track list](https://www.gran-turismo.com/gb/gt7/tracklist/) supplies
track names, countries and images. Track duplicates are checked by name. Images
for new imports download in parallel into local uploads. Logo resolution supports
current backtick bundles and older single- or double-quoted bundles.

Existing tracks without an image show **Missing track image**. Select **Load missing
image for ...** on the desired rows, or use **Select all missing track images**.
This also works when there are no new catalog entries. The native checkboxes and
submit button work without JavaScript. Existing images are never selected or
replaced. The service re-fetches the source and keeps the same track UUID, season
assignments and race links. If the track is renamed, removed or receives an image
while a download runs, it does not apply that old selection. Unused downloads are
removed. MariaDB snapshot conflicts abort the import and ask for a fresh comparison;
failed source fetches also roll back earlier entries in the same import.
Unavailable logos and download failures appear as individual warnings;
the result reports updated track images separately from imported tracks. Repeat
Fetch & Compare after resolving a source/download problem to retry missing images.

Updating an existing car's metadata does not download or replace its image.

## Car shots per car

Cars with a GT7 ID show a **Load GT7 images** button in their editor's image gallery. It loads every
official 2K car shot of that car: scene shots (slot 1), studio shots (slot 2) and cockpit views
(slot 3); other slots become "other". 4K versions are ignored. A repeated load replaces a GT7 shot
whose image changed, adds new slots and leaves unchanged shots and your own uploads alone. The
message lists added, replaced and unchanged slots. If a download fails, nothing changes. The
standard sync and its preview never load car shots.

### All cars at once

**Load GT7 images for all cars** on the car list loads the shots of every car with a GT7 ID that has
no GT7 image yet. It runs in the background: the card shows the progress and updates itself, and
**Stop loading** ends the run after the current car. Starting again later continues with the cars
still missing. The run also stops by itself when a backup restore begins, outbound access is off, GT7
changed its car list format or five cars in a row fail; load such a car on its own to see the reason.
A full catalog of about 580 cars stores roughly 2,600 images (about 550 MB), and every backup includes
them.

## Track layout maps from GT-Engine

Layout maps come from [GT-Engine](https://gt-engine.com/gt7/tracks/track-maps.html), credited in
each gallery entry. CTC ships a reviewed list of the GT-Engine layouts (game version 1.65) and maps
each catalog track to one of them; SUGO and Test Circuit have no GT-Engine map yet.

- **Load GT-Engine map** in a track's image gallery loads its map as a layout image. A repeated load
  replaces the map only when GT-Engine changed it; your own uploads stay.
- **Load all GT-Engine maps** on the track list does the same for every mapped track and reports
  added, replaced, unchanged and failed maps.
- **Compare with GT-Engine** on the track list reads the live page and reports a new game version or
  new and removed layouts. It changes nothing; a developer updates the reviewed list.

The maps are stored in the upload directory and in backups, never in the repository.

## Persistence and verification

Migration V23 adds nullable classification and years, per-field provenance,
proposed-year evidence and explicit overrides. Backup export and restore retain
them. Older backups without these fields restore with unknown values and no
overrides. The read-only Data Audit reports invalid years or accepted years
without review provenance.

The 2026-10-31 reconciliation recorded 580 official ID matches, 454 candidate
years, 126 nulls, 426 suffix matches, two missing years and 28 review candidates.
These are historical observations. Offline fixtures, migration/restore tests,
real transaction tests and browser tests verify behavior independently of future
catalog counts. See the repository's
[verification checklist](https://github.com/jegr78/ctc-manager/blob/master/docs/verification/car-metadata.md).

## Demo profile

Run `./mvnw spring-boot:run -Dspring-boot.run.profiles=dev,demo` to import the full
catalog and images at startup for local manual testing.

## Layout time and weather options

Open **Tracks → Edit → Time & weather** to maintain the concrete layout's available times.
Enter one verified label per line in game order, then choose whether rain is verified available,
verified unavailable or still unknown. Leave the time list empty until it has been checked.
New tracks, including layouts missing from community references, expose these fields during creation.

**Save environment** updates these options independently of names, countries and images.
If another editor, a restore or a restart invalidates the form, use **Reload current values**
and review the current options before saving.

Discord uses a required selection for configured times and preserves a valid saved default when
replacing picks. Unverified layouts use clearly labeled manual input. A later metadata change
does not rewrite existing submissions or prevent approval of their original values. A new
confirmation must use the layout's current configured options.

The shared weather reference shows S01–S18 and C01–C06 for all layouts, and R01–R08 where rain is
verified. Discord picks choose one Preset code or 6–8 ordered Custom slots, including repeated codes
and `?` for Random. Saved defaults and single-slot corrections remain available in the private
review. Weather sequences keep their entered order. Unknown rain is not a verified dry-only
classification. Manual maintenance works offline and existing catalog imports preserve it. Saving environment settings protects them from later source imports, including an explicit empty/Unknown selection.


## Import reviewed layout defaults

Open **GT7 Sync → Preview layout environments** to compare the reviewed offline GTPlanet
reference with current layouts. Select eligible updates and use **Apply selected defaults**.
Nothing is selected initially. Search and status filters retain selections across pages.
**Refresh from GTPlanet** loads a new preview without changing saved settings.

The preview identifies the source edit/retrieval dates and exact profile. It retains nested
layout differences: Le Mans and No Chicane both have 11 times and rain, Spa Full Course has 4
times and Spa 24h has 11. The reviewed mapping covers 119 current catalog names. SUGO and the
newer Nürburgring Endurance II/Nordschleife Tourist layouts have no reviewed match and remain
manually editable. No prefix or fuzzy matching is used.

Imports fill pristine layouts or refresh unchanged imported values. Manual settings are protected.
Applying checks current rows again; if another editor, restore, restart or the 20-minute expiry
invalidates the preview, reload and review it. Imported source details appear in the track editor.
Saved pick history, identities and logos are preserved. Startup and Discord picks never fetch
this community source.

See [verification](https://github.com/jegr78/ctc-manager/blob/master/docs/verification/track-environment.md)
and [PR #398](https://github.com/jegr78/ctc-manager/pull/398).
