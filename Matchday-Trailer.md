# Matchday trailer

CTC Manager renders the YouTube trailer of a matchday or playoff round as a 1080p MP4, 30 frames per second. It replaces the hand-made Canva trailer. It announces the matches, so it renders before they are driven and needs no published settings and no results. Stream channels, race dates and race times are deliberately left out.

## What the trailer shows

| Scene | Length | Content |
|---|---|---|
| Intro | 4 s | Matchday or round name and season |
| Pairings | 8 s | All pairings with team logos, seed and record |
| Track and car | 6 s per race | Track background, track logo, layout map, track short name, the car cut out of its studio image, both teams with seed and record |
| Car in action | 4 s per race | The car's first GT7 scene image as a full picture |
| Settings | 8 s per race | Laps or race time, pit stops, tyre and fuel wear, refuel speed, initial fuel, time of day, progression, slipstream, mandatory tyres, start type, available tyres and weather |
| Outro | 5 s | CTC logo, matchday name and "GAME ON!" |

Scenes join with half-second cross-fades. In a phase with groups the pairings, track, car and settings scenes name the group of each pairing. Consecutive races with identical settings share one race block ("RACES 1 & 2"). The length follows the number of races: six matches with identical races give about two minutes. Walkover pairings and byes are left out. Every other pairing must be complete before the trailer can be rendered.

## Before the first trailer

1. **Music.** Open **Music** under Tools and upload MP3 files (up to 20 MB each) with title, artist and an optional credit such as "YouTube Audio Library". Every track can be played in the list, and **Edit** corrects its texts; for another file, add new music and delete the old track. The trailer picks a random track unless you choose one. The YouTube description ends with title and artist followed by the credit, for example "Heat Warning by Jeremy Korpas, YouTube Audio Library". A credit that already names the title stands alone.
2. **Track short names.** Optionally give tracks a short name such as "SPA" in the track editor (at most 30 characters). The trailer shows it large above the full name; without it the full name is the headline.
3. **Track pictures.** Every track used needs a logo, a background image and a layout map in its gallery. Layout maps load from GT-Engine, see [GT7 Sync](GT7-Sync#track-layout-maps-from-gt-engine).
4. **Car pictures.** Every car used needs a scene image and a studio image. **Load GT7 images** in the car editor loads both, see [GT7 Sync](GT7-Sync).

## Car cutouts

The trailer shows the car cut out of its first studio image. A segmentation model (ISNet) runs inside the application without any online service and needs a few seconds per car.

- The trailer creates missing cutouts by itself before rendering.
- **Create cutout** in the car's gallery creates one ahead of time. The result appears as an automatic cutout; a new run replaces it.
- If a cutout looks wrong, upload your own PNG with transparency as kind *Cutout* and move it to the front. A manual cutout sorted first wins over the automatic one.

## Rendering

Every matchday page has a **Trailer** section below **Graphics**. In the playoff bracket every round has its own **Trailer** disclosure.

1. The section lists everything still missing, usually with a link to the place that fixes it: pairings without an opponent or without races, a missing track, car or race setting by name, missing track or car pictures (an image counts only when its file exists), a missing cutout model or an empty music library. The trailer shows the settings stored on each race at that moment, so render it again after a change.
2. When nothing is missing, choose a music track or keep **Random track** and select **Render trailer**.
3. The render runs in the background, so you can leave the page. The section shows the progress and updates itself; without JavaScript, reload the page to see it.
4. When it is done, the section offers three downloads:
   - **Video:** the MP4.
   - **Layers (ZIP):** every scene as PNG layers (background, car, foreground) for manual editing.
   - **YouTube text:** a suggested title and description with the group of each pairing and the music credit. It keeps the texts from the time of the render.

A full trailer with six races takes a few minutes, most of it video encoding. Only one media job runs at a time, either a trailer or a cutout; a second start shows "Another media job is running."

## Replacing and keeping trailers

Each matchday and round keeps only its latest trailer. A new render replaces it only when every step succeeded; a failed render keeps the previous trailer and shows the error.

Trailer files are not part of backups, because they can be rendered again at any time. A backup restore therefore removes existing trailers and stops a running render. A restart stops a running render as well and removes its partial files.

## Requirements

The application image contains ffmpeg and the pinned cutout model. Rendering needs the 3 GB app container; the host needs at least 5 GiB of memory, see [Docker](Docker).
