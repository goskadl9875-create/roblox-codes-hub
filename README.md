# Roblox Codes Hub — Today's Pick

A single-file, mobile-friendly hub of working Roblox codes for 6 popular games, checked daily.

**Live site:** https://goskadl9875-create.github.io/roblox-codes-hub/

## What's inside

- One self-contained `index.html` — inline CSS and JavaScript, no CDN links, no fonts, no images, no build step.
- 50 working codes across 6 games (last updated Dec 29, 2026): Volleyball Legends, Basketball: Zero, DOORS, Fruit Battlegrounds, Anime Last Stand, and SpongeBob Tower Defense.
- Working codes first; single-source codes are clearly marked as unconfirmed, plus joke and expired code lists.
- Tap any code to copy it, tick off codes you've used, search by code/game/reward, and open step-by-step redeem instructions.

## How it works

- Progress ("Used" ticks) is saved in the visitor's own browser with `localStorage` (key `tp_rbx_hub_used_v1`).
- Nothing is uploaded, and there is no login.
- The code data lives in a single `DATA` object inside `index.html`.

## Updating the codes

Edit the `DATA` object in `index.html` (or regenerate it with the build script), commit, and push to `main`. GitHub Pages republishes in about a minute.
