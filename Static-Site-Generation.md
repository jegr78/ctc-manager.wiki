# Static site generation

CTC Manager generates a complete static HTML website from the current database state, suitable for hosting on GitHub Pages or any static file server.

## Overview

| Component | Class | Purpose |
|-----------|-------|---------|
| Service | `SiteGeneratorService` | Renders Thymeleaf templates to static HTML files |
| Controller | `SiteGeneratorController` | Admin UI trigger for site generation |
| View Models | `sitegen.model` package | Data models for the generated pages |

## Generated pages

| Page | Content |
|------|---------|
| **Index** | Landing page with season overview and navigation |
| **Standings** | Current season team standings table |
| **Driver Rankings** | Individual driver rankings (season and all-time) |
| **Matchday Pages** | Per-matchday results with race details |
| **Team Profiles** | Team page with roster, results, and history |
| **Driver Profiles** | Individual driver page with race history |
| **Career Profiles** | Alltime page per driver and team with the career figures and one row per season |
| **Playoff Brackets** | Visual bracket display for playoff tournaments |
| **Info** | `season/<season>/info.html` with the season's Quick Facts and race-day graphics |
| **Incidents & rulings** | `season/<season>/incidents.html` with confirmed public reports and final rulings |
| **Calendar** | `calendar.html` with the events of the public CTC Google Calendar |
| **Archive** | Historical season data |

## Profile URLs

Team and driver profiles live at `season/<season>/team/<slug>.html` and `season/<season>/driver/<slug>.html`. Career profiles use the same slug at the top level: `team/<slug>.html` and `driver/<slug>.html`. Every driver with a counted result and every team in the alltime standings gets one. Their figures are the same as in alltime `/stats` answers, and each season row links to that season's profile. The team and driver directories, the alltime standings, the alltime driver ranking and alltime `/stats` answers link to them.

Team logos: a season team profile shows the logo set for the team in that season, or the team logo when the season has none. The teams directory and the team career page show the current logo, the one of the team's latest published season. The slug is derived from the team short name or PSN ID the first time a profile is generated and then stored, so it stays the same after a rename.

- Names that slugify alike, such as `A_B` and `A-B`, get separate URLs. The profile that already had the URL keeps it, and the newer one gets a `-2`, `-3` suffix.
- If several profiles shared one URL before slugs were stored, each of them gets a suffixed URL. The shared URL then shows a page linking to all of them, and the generation page lists every such URL as a warning.

## Matchday URLs

Matchday pages live at `season/<season>/matchday/<file>.html`. The file name is the slugified matchday label, followed by the slugified group name and, outside the regular phase, `playoff` or `placement`. A part is left out when the label already contains it. So `Matchday 1` of `Group A` becomes `matchday-1-group-a.html`, and two groups or phases never share a file. Generation reports an error when two matchdays of a season would still produce the same file.

## Sharing

When `ctc.site.public-base-url` is set (production sets it to the GitHub Pages URL), every page ends with a "Share this page" bar:

- links to share the page on X, Facebook, WhatsApp, Reddit and Bluesky, each opening in a new tab
- **Share**, which opens the phone's share menu and so reaches Instagram, YouTube, Discord and every other installed app
- **Copy link**, which copies the page address

Share and Copy link appear only where the browser supports them. The bar loads no third-party scripts and sets no cookies.

Every page also carries Open Graph and X card tags, so a shared link shows a preview card with the page title and the CTC image `assets/img/ctc-share.png` (1200×630). Without a public base URL, as in development, pages have neither the bar nor the tags. The buttons reach the public website with the next publication.

## Public calendar

The Calendar page (`calendar.html`, linked as "Calendar" in the main menu) shows the events of the public CTC Google Calendar in each visitor's own timezone: the next event with a countdown, the next ten events, a month view where a day can be selected, and links to subscribe in a calendar app or add the calendar to Google Calendar. Match events that the CTC Manager created in Google Calendar link to their matchday page, or to the playoff round for playoff races. Events entered by hand appear without a link. Without JavaScript the page lists all events in UTC.

The page covers the time from the start of the previous month to twelve months ahead and is refreshed whenever the site is generated. If the feed cannot be loaded, the page says "Calendar currently unavailable" and generation shows a warning. Generation also warns when a race with a calendar event is missing from the feed, and when the feed had more occurrences than the page can show.

| Setting | Default | Meaning |
|---------|---------|---------|
| `ctc.site.calendar.enabled` | `true` | `false` removes the page and its menu link |
| `ctc.site.calendar.ics-url` | public CTC feed | ICS feed address (env `CTC_SITE_CALENDAR_ICS_URL`); empty disables the page |
| `ctc.site.calendar.subscribe-url` | CTC calendar | Target of "Add to Google Calendar" |
| `ctc.site.calendar.default-duration` | `90m` | Length of events without an end |

## Output directory

The output directory is configurable. Default location:

```
docs/site
```

The `dev` profile writes to `target/site`. The permanent Docker recipe writes to `/app/data/site` on the selected persistent data volume. Private review snapshots live separately under `/app/data/site-publication`.

## Triggering generation

Site generation is triggered manually from the admin UI. The process:

1. Navigate to the site generation page in the admin panel
2. Click "Generate" to start the process
3. All pages are rendered from current database state into a staging directory next to the output directory
4. Only a complete site replaces the output directory. If generation fails, the previously generated site stays in place, and the error is shown
5. A second generation started while one is running is rejected. Start it again when the first has finished

## private review and publication

The existing Generate Site workspace remains part of the single-admin Manager. It uses the existing production Basic authentication and CSRF protection. There are no application accounts or role screens.

1. Generate the site. A complete generation creates an immutable private snapshot before replacing local output.
2. Review the selected snapshot through the private preview. Its ID, generation time, app version and manifest SHA-256 identify the exact files. Generating another site does not change this snapshot.
3. Confirm "Publish this snapshot". Generation alone never publishes. The first production publication requires the same explicit owner action as every later publication.
4. The host publisher opens one docs/site-only pull request, waits for trusted CI for its exact commit and merges it. Repeated clicks reuse the active request.
5. The status stays in deployment until the matching GitHub Pages workflow succeeds and the public index matches. A merge alone is not publication success.

Preview responses use an opaque sandbox and no-store caching. Local website assets work, while generated scripts cannot access Manager pages or backend endpoints. External connections and embeds are disabled in the private preview. Storage retains three recent snapshots plus the snapshot referenced by the current request.

The publisher runs outside the app container through one user service/timer and the existing installation lock. It has its own checkout and a fine-grained PAT from the owner's account, restricted to this repository. Contents and Pull requests need read/write, and Actions needs read/write. No Checks permission is needed. The token stays in a private host file, outside app mounts, and the app has no Docker socket.

App startup revokes stored approvals. Valid completed status remains visible, but open or restored requests require reconciliation and fresh approval. A failed check, expired credential, uncertain remote result or failed Pages run cannot become a reported success. Review the existing PR/run before retrying the same snapshot.

The configured public project URL is https://jegr78.github.io/ctc-manager/. The Manager and its preview remain Tailnet-only. Configuration does not upload the first website. See the [Pages setup and recovery guide](https://github.com/jegr78/ctc-manager/blob/master/deploy/guides/pages.md).

The generated HTML requires no application server. GitHub continues serving the last deployed static version independently of the Box.


## Public incident reports and final rulings

Each generated season includes an **Incidents & rulings** page, also linked from its matchdays.
A case appears with its frozen report after the final ruling has a confirmed Discord publication.
Unconfirmed drafts and corrections keep the last confirmed ruling visible. Withdrawn reports
and cases without a confirmed final verdict are excluded.

The website includes the reporting party, involved drivers, replay timestamp, description,
evidence references and confirmed ruling. It excludes all Discord discussions, private thread
links, internal reasons, management authors and submitting account IDs. Text is escaped and
footage is not downloaded.

Use **Generate Site**, review its private snapshot, then explicitly approve the Pages publication.
Saving a report or ruling does not publish the website. Test-prefixed seasons remain excluded by
default. An isolated test installation can explicitly set `CTC_SITE_INCLUDE_TEST_SEASONS=true`
for its preview, while retaining the same publication approval controls.
