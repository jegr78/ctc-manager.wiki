# Info graphics

Info graphics are a season's text slides, such as **Quick Facts** for announcements and the stream, and the **Lobby Host** and **Race Director** cheat sheets for race day. CTC Manager renders them at 1920×1080 in the design of its other broadcast graphics, with the season year in the header.

## Create and edit

Open **Season workspace → Info graphics**. A season starts empty.

- **Create default graphics** adds the 2026 set (the former Canva slides) or the 2027 set after the existing graphics.
- **Copy from season** copies the graphics of another season with texts, order and stream flag. Discord messages are not copied.
- **New info graphic** and **Edit** open the editor. The first title line is required. Title lines hold up to 20 characters, and the second appears smaller and grey; the footer is an optional tagline such as "Game On!" or "Cheat Sheet".
- Enter one bullet per line, up to 14 bullets of up to 300 characters. Long texts get a smaller font. Text that does not fit even at the smallest size is rejected with an error below the bullets.
- **Preview in new tab** renders the form without saving. **Download** saves the PNG as `<slug>-<year>.png`.
- **Up** and **Down** change the order, which Discord, racecast and the website follow.

Saving changes nothing in Discord or on the website. The graphic keeps the slug it got when it was created, so renaming it does not change its racecast or website address.

## Discord

Enter the webhook of a plain text channel as **Info Graphics Webhook URL** under **Discord Config**. Without it the post buttons are disabled.

- **Post to Discord** posts the graphic as its own message. Later, **Update in Discord** edits that message. If the message was deleted in Discord, the graphic is posted again.
- **Post all to Discord** posts or updates every graphic in sort order.
- **Delete** removes the graphic and its Discord message.

At the start of a new season, clear the channel and post the new season's graphics.

## racecast

Graphics marked **Show in stream** appear in racecast for every race of the season, after the other [broadcast graphics](racecast#broadcast-graphics). In the default sets only Quick Facts is marked.

## Website

A season with info graphics gets an **Info** page in the season navigation. It shows every graphic as text and links its PNG. Seasons without graphics have neither page nor link. The page changes with the next site generation and publication.

## Custom template

The **Info Graphics** tab of the Template Editors page overrides the layout with your own HTML.

## Backups

Backup schema 30 contains the info graphics and the webhook. Older archives restore without info graphics. The PNG files are not part of backups; CTC Manager renders them again when they are first needed.
