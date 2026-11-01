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
3. Select new imports and existing car metadata updates separately. Metadata updates
   start unchecked. Search, sorting and pagination retain all selections; each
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
for new imports download in parallel into local uploads. Updating an existing
car's metadata does not download or replace its image.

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
