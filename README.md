# Neon Coast GP

A complete, original top-down racing game in a single static HTML file.
Open `game/index.html` in a desktop browser — no network needed.

- Recognisable coastal circuit with kerbs, centre dashes and a chequered finish line
- Drive with arrow keys / WASD; grass slows you down
- 3 laps, lap counter, speed readout (km/h), race timer, best lap
- SPACE to start / restart

Entry for make.fun bounty `best-racing-game-20261202-2000`
(opens 2026-12-02 20:00 UTC, ends 2026-12-03 20:00 UTC).

Run `node main.ts` to write `out/dossier.json`.

Update 2026-12-03: vendor/makefun-game.ts copied verbatim from the
official kit (sha256 verified against kit.json) and main.ts now copies
game/ + screenshots/ to the output dir and writes dossier.json via
buildDossier. Local check passed:
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
Screenshots are still offline renders (960x640, within caps); retake in
a browser before submitting if possible.
