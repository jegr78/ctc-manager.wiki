# Matchday simulation

The matchday simulation plays one regular-season match from the Discord channel to the published final result. It runs
against a local CTC Manager and a Discord stand-in, never against real Discord. It is an acceptance run for the
whole workflow, and its recording becomes a walkthrough film for admins, teams and drivers.

## Start the instance

On a Mac with Docker and a ctc-manager checkout:

```bash
sim/ctc-sim.sh up        # builds the checkout and starts CTC on http://127.0.0.1:9096
sim/ctc-sim.sh password  # admin password
sim/ctc-sim.sh reset     # drops all simulation data
```

The Discord stand-in shows a Discord-like view on http://127.0.0.1:8790/view. Each member of the synthetic guild
(admin, two stewards, two team managers, twelve drivers) gets their own view, so private replies stay with the
person who triggered them. An admin's view offers a webhook URL per channel for CTC's Discord configuration.

The catalog of cars and tracks comes from GT7 once: `sim/ctc-sim.sh seed-catalog` asks you to run the GT7 Sync on
the simulation instance and stores a backup in `~/.ctc-sim/catalog-seed.zip`. Every later run restores that backup and
works offline.

## What it never touches

- Real Discord or the Playground guild. CTC refuses to start in the simulation profile when a Discord host is
  anything but the local stand-in.
- The bot lab, the production box and their data. The simulation uses its own Compose project `ctc-sim` and refuses
  to start when its ports belong to something else.
- Other machines. CTC accepts the stand-in's interaction calls only from the stand-in itself and from the local
  machine.

An action CTC does not answer within three seconds shows "This interaction failed", as it would on Discord.

The scenario itself, with racecast's broadcast, lives in GT Racing Broadcast and drives these pages with Playwright.
