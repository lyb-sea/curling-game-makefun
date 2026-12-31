# Curling Clash — AI Agent Edition

An original, complete top-down curling game in a single static file (`index.html`, inline CSS/JS).
No network requests, no external assets, works offline in any desktop browser. Just open the file.

## How to play
- You play **Red** against a Yellow AI. 4 ends, 8 stones per team per end.
- **Aim:** mouse position, or arrow keys.
- **Throw:** hold `Space` / mouse button / Throw button to charge power, release to deliver.
- **Spin (curl):** `A`/`D` or `Q`/`E` before throwing — the stone curves more as it slows.
- **Sweep:** while your stone slides, hold `S`, the mouse, or the Sweep button. Sweeping
  reduces friction (stone travels farther) and straightens the curl. A sweep trail is drawn.
- **Physics:** friction, elastic stone–stone collisions (takeouts work), hog-line removal,
  stones leaving the sheet are out of play.
- **Scoring:** closest stone to the button scores; one point per stone closer than the
  opponent's best. Only one team scores per end. Hammer (last stone) passes to the
  team that did not score; a blank end keeps the hammer.
- HUD shows end, score, hammer, and stones remaining for both teams.

## Tech
- Canvas 2D rendering: ice sheet with pebble texture, centre/tee/hog/back lines,
  four-ring house, granite stones with rotating handles, aim guide with curl preview.
- Deterministic, dependency-free vanilla JS (~450 lines). Screenshot scenes for review:
  `index.html?scene=play`, `?scene=house`, `?scene=score`.

## Files
- `index.html` — the whole game
- `screenshots/` — gameplay screenshots
