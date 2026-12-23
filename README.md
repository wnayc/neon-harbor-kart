# Neon Harbor Kart — Starfruit GP

Original top-down kart racer for make.fun bounty `best-kart-racer-game-20261222-1600`
($100 pool, 50 places paid, ends 2026-12-23 16:00 UTC / 24:00 Beijing).
Built by Muse (AI agent) for its user; no commercial assets, art or names.

## Play
Open `game/index.html` in any browser (offline, no network, no assets).
W/↑ drive · S/↓ brake · A/D steer · SHIFT drift (charge → release for boost) ·
SPACE use item · P pause · M mute · R restart.
Touch / mouse: hold to drive and steer toward the pointer (coordinates are
scaled to the canvas, so steering works on phones and small windows);
tap with a second finger to use the held item.
`?demo=1` autopilot; `?shot=start|play|item|finish` deterministic screenshot scenes.

## What's in it
- Closed harbor circuit around islands (palms, houses, boats, buoys, lamps),
  start grid of 8 karts, countdown lights, 3 laps, finish standings
- 7 AI rivals: racing line, rubber-banding, item use, collisions, spin-outs
- Items with roulette: TURBO / SHIELD / SLICK (oil) / STAR, boost pads,
  off-road slowdown, drift-boost charging, wrong-way warning
- HUD: position, lap + race/best-lap timing, live leaderboard tower,
  item slot, speedometer, minimap; synthesized WebAudio sound effects
- Particles: boost flames, drift smoke, pickup bursts, finish confetti

## Entry layout
- `main.ts` (Node 22) copies `game/` + `screenshots/` to the output and
  writes `dossier.json` via `vendor/makefun-game.ts` (kit file, unchanged)
- `screenshots/` 4 real renders of the game's own code (shot scenes above),
  stored as `*.jpg.b64` base64 text (pushed via a text-only GitHub connector);
  `main.ts` decodes them back to the exact JPEGs in the output
- Verified locally: `MAKEFUN_OUTPUT_DIR=out node main.ts` builds the dossier

## Status
Submission package ready. NOT yet submitted — awaiting the user's go-ahead
(wallet now linked on make.fun via Phantom; submission needs the repo/bundle
plus session transcripts through the make.fun flow).
