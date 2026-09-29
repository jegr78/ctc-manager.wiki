# Static Site Generation

CTC Manager generates a complete static HTML website from the current database state, suitable for hosting on GitHub Pages or any static file server.

## Overview

| Component | Class | Purpose |
|-----------|-------|---------|
| Service | `SiteGeneratorService` | Renders Thymeleaf templates to static HTML files |
| Controller | `SiteGeneratorController` | Admin UI trigger for site generation |
| View Models | `sitegen.model` package | Data models for the generated pages |

## Generated Pages

| Page | Content |
|------|---------|
| **Index** | Landing page with season overview and navigation |
| **Standings** | Current season team standings table |
| **Driver Rankings** | Individual driver rankings (season and all-time) |
| **Matchday Pages** | Per-matchday results with race details |
| **Team Profiles** | Team page with roster, results, and history |
| **Driver Profiles** | Individual driver page with race history |
| **Playoff Brackets** | Visual bracket display for playoff tournaments |
| **Archive** | Historical season data |

## Output Directory

The output directory is configurable. Default location:

```
~/ctc-site-output
```

In Docker deployments, the output goes to `/app/data/site` inside the `ctc-data` named volume.

## Triggering Generation

Site generation is triggered manually from the admin UI. The process:

1. Navigate to the site generation page in the admin panel
2. Click "Generate" to start the process
3. All pages are rendered from current database state
4. Output files are written to the configured directory

## GitHub Pages Hosting

The generated static files can be published directly to GitHub Pages:

1. Generate the site via the admin UI
2. Copy the output directory contents to a GitHub Pages repository
3. Push to trigger GitHub Pages deployment

The generated HTML is self-contained and requires no server-side processing.
