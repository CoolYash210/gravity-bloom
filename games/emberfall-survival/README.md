# Emberfall Survival

An original HTML5 survival game, built CrazyGames-ready (PEGI-12 safe, no ads, no external assets).

Guard a campfire in a snowy forest at night. Chop glowing trees for wood, carry it back to keep the fire alive, stay inside the firelight to stay warm, and swing your torch to scare off the wolves circling in the dark. Each night is longer and colder than the last — survive as many as you can.

## Play

Open `index.html` in any modern browser. No build step, no dependencies. Works on desktop and mobile, portrait and landscape.

## Controls

- **WASD / Arrow keys / touch drag** — move
- **Stand next to a glowing tree** — chop automatically (3 hits, drops 2–3 wood)
- **Walk over logs** — pick up wood (carry up to 5)
- **Walk to the campfire** — feed the fire (+16 fire per log)
- **Space / Enter / on-screen TORCH button** — swing torch, scares wolves within range
- **P / Esc** — pause · **M** — mute

## How it works

- 🔥 **Campfire** constantly burns down; if it hits zero, the run ends. Its light and warmth radius shrink as it dies.
- 🧣 **Warmth** drains when you leave the firelight (faster each night) and refills near the fire. At zero warmth, health drains.
- 🐺 **Wolves** spawn at night, circle the edge of the firelight, and dart in to bite (−13 HP) before backing off. A torch swing sends them fleeing (+15 score).
- 🌅 **Dawn** arrives after each night: wolves flee, you heal, and you get a short window to stockpile wood before the next, longer, colder night.
- 🏆 **Score** = 100 per night survived + 10 per wood gathered + 15 per wolf scared. Best score is saved locally.

## Technical notes

- Single self-contained `index.html` (canvas rendering, generated WebAudio sound, no image/audio files).
- CrazyGames SDK v3 is loaded defensively: `init()` in try/catch, `gameplayStart()`/`gameplayStop()` on play/pause/game-over, no ad calls (correct for Basic Launch). The game runs fully offline if the SDK is unavailable.
- Fixed-size arena scaled to fit any screen, so gameplay is identical on phone and desktop.
