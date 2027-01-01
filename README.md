# Roblox Codes Hub — DropCode

A single-file, mobile-friendly hub of working Roblox codes for 13 popular games, checked daily.

**Live site:** https://goskadl9875-create.github.io/roblox-codes-hub/

## What's inside

- One self-contained `index.html` — inline CSS and JavaScript, no CDN links, no fonts, no images, no build step.
- 78 working codes across 13 games (last updated Jan 2, 2027): Fisch, Basketball: Zero, Blue Lock: Rivals, Volleyball Legends, Steal an Anime Pack, Fish It!, Dress To Impress, Anime Adventures, Sol's RNG, DOORS, Fruit Battlegrounds, Anime Last Stand, and SpongeBob Tower Defense.
- Working codes first; single-source codes are clearly marked as unconfirmed, plus joke and expired code lists.
- Tap any code to copy it, tick off codes you've used, search by code/game/reward, and open step-by-step redeem instructions.

## How it works

- Progress ("Used" ticks) is saved in the visitor's own browser with `localStorage` (key `tp_rbx_hub_used_v1`).
- Nothing is uploaded, and there is no login.
- The code data lives in a single `DATA` object inside `index.html`.

## Updating the codes

Edit the `DATA` object in `index.html` (or regenerate it with the build script), commit, and push to `main`. GitHub Pages republishes in about a minute.
