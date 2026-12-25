# Prism Dash

An original HTML5 arcade survival runner. A prism orb races through a neon tunnel — switch lanes, jump and slide to dodge barriers, collect shards, and survive as the tunnel speeds up every 20 seconds.

## Play
Open `index.html` in any modern browser — no build step, no dependencies (the CrazyGames SDK loads defensively and the game runs fully offline without it).

## Controls
- **⬅️ ➡️ / A D** — switch lane
- **⬆️ / W / Space** — jump (clears low cyan bars)
- **⬇️ / S** — slide (under high pink bars)
- **Red walls** — switch lanes, they cannot be jumped or slid
- **Mobile** — tap a lane to move there (left/centre/right third = that lane), swipe left/right to move one lane, swipe up to jump, swipe down to slide
- **P / Esc** — pause · **M** — mute · **Enter/Space** — start/restart

## Features
- Pseudo-3D neon tunnel, responsive portrait + landscape, mobile + desktop
- Speed increases every 20 seconds (up to x3.2), denser obstacle rows over time, always a survivable lane
- 3 shields, brief invulnerability after a hit, combo multiplier up to x5
- Shard trails, near-miss bonus (+25 x combo), distance + score, local best score
- Generated WebAudio sound effects, mute toggle, pause, game-over screen with stats
- PEGI-12 safe, no ads or external branding
- CrazyGames SDK v3 integrated defensively: `init()` on load, `gameplayStart()`/`gameplayStop()` around play, no ad calls (correct for Basic Launch)

## CrazyGames submission notes
- Single file, ~20 KB (limit: 50 MB initial download)
- Still needed before submitting: 3 cover images (1920×1080, 800×1200, 800×800), landscape + portrait preview videos (15–20 s), description/controls text in the portal form
- Basic Launch runs 7–21 days with monetization off; Full Launch (SDK ads + revenue share) only if playtime/retention/conversion/CTR metrics pass
