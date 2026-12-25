# Gravity Bloom — CrazyGames submission pack

## Game title
Gravity Bloom

## Short description (paste-ready)
Spin your collector shield around a tiny planet! Catch falling space seeds to make it bloom, block the meteors, grab golden seeds and power-ups, and survive faster and faster waves. How long can your planet last?

## Long description (paste-ready)
Your planet is under a shower of falling seeds — and meteors! In Gravity Bloom you control a glowing collector shield that orbits your planet. Move it with your mouse, finger, or arrow keys to catch every seed before it drifts past, and block meteors before they smash into your world. Every seed you catch plants a flower on your planet and builds your combo multiplier, golden seeds are worth big points, and shield, slow-mo and extra-life power-ups keep you alive as each wave gets faster and more dangerous. Three meteor hits and it's game over — chase your best score and see how many waves you can survive!

Features:
- One-control gameplay anyone can learn in seconds
- Mouse, touch and keyboard support, portrait and landscape
- Combo multiplier up to x5, golden seeds, 3 power-ups
- Endless waves with rising speed and meteor density
- Your planet visibly blooms as you catch seeds
- Local best-score saving, pause and mute

## Controls (paste-ready)
- Mouse: move to spin the shield around the planet
- Touch: drag to spin the shield
- Arrow keys / A, D: rotate the shield
- P or Esc: pause
- M: mute / unmute
- Space / Enter: start or restart

## Category / tags suggestions
- Category: Arcade (also fits: Casual, Skill, Reflex)
- Tags: arcade, casual, reflex, space, planet, shield, catch, combo, endless, highscore, mouse, mobile-friendly, one-button

## Files in this pack
- `../game/index.html` — the complete game (single file, ~25 KB, no external assets except the official CrazyGames SDK v3 script, loaded defensively so the game also runs offline/locally)
- `cover-landscape-1920x1080.png`
- `cover-portrait-800x1200.png`
- `cover-square-800x800.png`
- Preview video: not included (no headless browser was available in the build environment, and fake footage must not be submitted). Record it yourself in 2 minutes — see step 6 below.

## How to submit (Yash's steps)
1. Open https://developer.crazygames.com and log in with your Google account. Create your developer profile if asked.
2. Complete the payment onboarding in the portal before submitting (CrazyGames requires this even though Basic Launch pays nothing; there is a "hold payments" option if you don't want to add bank/PayPal details yet).
3. Click **Submit a game** (use the Preview tool first if offered, to check the game loads inside CrazyGames).
4. Upload the game build: the single file `game/index.html` (index.html at the root; if the form asks for a ZIP, zip just that one file with index.html at the top level — not inside a folder). Use relative paths only (this game has none to worry about).
5. Fill in the form with the title, descriptions and controls above, pick the Arcade category and tags, and upload the three cover images from this folder.
6. Preview videos: the form asks for gameplay videos (about 15–20 seconds, landscape 16:9 and portrait 2:3, no sound needed). Record real gameplay: open `game/index.html` in Chrome, press PLAY, and screen-record 15–20 seconds of catching seeds and blocking meteors (Windows: Win+G; or any screen recorder). Do the same with the browser window resized tall/narrow for the portrait one. Upload those recordings — do not use fake or edited footage.
7. Submit and wait for QA review. The CrazyGames team plays the game and checks it against their requirements (English, PEGI-12 safe, works in Chrome/Edge, size limits — this game is ~25 KB, far under the 50 MB initial-download limit).

## Honest expectations (read before submitting)
- **Basic Launch first:** if QA passes, the game goes to a limited audience for 7–21 days (it ends once it has been live at least 7 days AND reached 500 plays, or after 21 days). Monetization is OFF in Basic Launch — **you earn ₹0 in this stage**. Its only job is to measure average playtime, retention, conversion to gameplay and click-through rate against other games.
- **Full Launch is not guaranteed:** only games whose metrics meet CrazyGames' benchmarks are invited to Full Launch (global release). If metrics are middling you may be invited to improve and retry Basic Launch; if they fall short, the game does not proceed and would need significant improvements and a fresh submission.
- **Money only in Full Launch:** ads run through the CrazyGames SDK (already integrated defensively in this build: SDK init + gameplayStart/gameplayStop; ad calls are added at Full Launch stage, since Basic Launch forbids monetization). Revenue share percentage is not published; it depends on traffic and ad performance.
- **Payout threshold:** earnings are paid monthly only once your balance reaches **€100** (PayPal or bank wire via their payout provider); smaller balances roll over. A small game may take a long time to reach €100, or never — treat this as a learning/portfolio project first, income second.
- You can restart Basic Launch once per game (only within its first 7 days) after a fix or major improvement — don't waste it on day one.

## SDK notes (already done in the build)
- Official SDK v3 script included: https://sdk.crazygames.com/crazygames-sdk-v3.js
- `SDK.init()` on load, wrapped in try/catch; game runs normally if the SDK is unavailable (local/offline).
- `SDK.game.gameplayStart()` on play/resume, `SDK.game.gameplayStop()` on pause/game over.
- No ad methods are called (correct for Basic Launch). At Full Launch, add midgame ads only at natural breaks (e.g. game-over screen, at most once per 3 minutes) and re-check the current requirements at https://docs.crazygames.com before submitting the update.
