# Void Survivor

An original HTML5 arena-survival game. You are a lone drone in a dark arena; waves of geometric void creatures chase you from every side. Your blaster auto-fires at the nearest enemy — your job is to keep moving, collect XP gems, level up, and survive as long as you can.

## Play

Open `index.html` in any modern browser. No build step, no dependencies (the CrazyGames SDK script loads defensively and the game runs fully offline without it).

## Controls

- **WASD / Arrow keys** — move
- **Touch / mouse drag** — virtual joystick
- **Auto-fire** — blaster targets the nearest enemy
- **P / Esc** — pause · **M** — mute · **Space / Enter** — start / restart

## Features

- Endless escalating waves: chasers, dashers (lunge attacks), tanks, and a periodic Void Brute boss with a health bar
- XP gems with magnet pickup, level-ups with a choice of 1 of 3 upgrades (damage, fire rate, multishot, speed, magnet, hull, shield, regen)
- Health bar, XP bar, survival timer, kill counter, local best survival time
- Responsive portrait + landscape, mobile + desktop, generated WebAudio sound effects with mute
- CrazyGames SDK v3 integrated defensively (`init` in try/catch, `gameplayStart`/`gameplayStop` on play/pause/game-over/level-up, no ad calls — correct for Basic Launch)
- PEGI-12 safe, no external assets or branding
