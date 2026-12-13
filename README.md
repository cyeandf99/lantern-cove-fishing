# Lantern Cove

An original dawn fishing game for the make.fun "best fishing game" bounty.
Static files under `game/` — open `game/index.html` in desktop Chrome, no network needed.

## How to play
- Hold mouse / SPACE to charge your cast, release to throw the bobber.
- Wait for the bite, then click / SPACE the moment the **!** appears.
- Hold to reel; keep line tension in the green zone or the line snaps.
- Every catch is counted in the log and paid in coins. Press **L** for the
  Lantern Shop & Catch Log: upgrade rod, glow bait and silk line.
- A day lasts 3 minutes; chase the legendary Old Lanternfish.

## Entry layout
- `main.ts` (Node 22) copies `game/` + `screenshots/` to `/output` and writes
  `dossier.json` via the vendored `vendor/makefun-game.ts` (kit copy, unchanged).
- Local check: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
- Serve locally: `node serve.ts` then open http://localhost:8080
