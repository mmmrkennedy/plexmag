# PlexMAG

A lightweight Plex client for Infomir MAG set-top boxes (tested target: MAG522w3).

One HTML file, no libraries, ES5 JavaScript. The MAG loads it as its portal.

## Features

- Sign in with a plex.tv/link code (no typing passwords on the remote)
- Finds your server automatically: local, then remote, then relay
- Continue Watching, Movies and TV libraries
- Direct play through the MAG's hardware video player
- Resume, progress and watched status sync back to Plex

## Setup on the MAG

1. Press the gear (SETUP) button on the remote and go to Servers > Portals.
2. Set Portal 1 to the GitHub Pages URL for this repo.
3. Save and reboot, then follow the sign-in code on screen.

Your Plex server needs Remote Access turned on if the box is not on the same network.

## Remote controls

Menus: arrows to move, left/right or CH +/- to page, OK to select, Back to go back.

Playing: OK to pause, left/right to skip 10 s back or 30 s ahead, rewind/fast-forward to jump 60 s, Back to stop.

## Notes

- Direct play only. Files with TrueHD or DTS audio may not play.
- The sign-in token is saved on the box only. Nothing private is stored in this repo.
- Opening the page in a desktop browser works for testing the menus (Enter, Backspace, arrow keys).
