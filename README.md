# the-gloaming-maze

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/novialatifah1998/the-gloaming-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/novialatifah1998/the-gloaming-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**The Gloaming Maze** — you are the last cartographer, charting three hedge-mazes by lantern light. The maze is visible but gloomy; ground you walk lights up, your gold trail inks behind you, and the parchment chart on the right **fills in as you go**. The way out is always marked — a golden gate with a beacon of light at the top-right — but it stays locked until you find the Ember Key. Every run is **timed** and every step **counted**.

- Three chapters of growing mazes (25×17 → 37×25), procedurally generated each run with loops knocked through the hedges
- Fog-of-war charting: lantern radius, explored ground, a minimap that fills, charted-% progress bar
- Ember Key, 9 star-seeds, checkpoint torches, patrolling violet shades (+5s and back to your torch)
- Compass needle to key/gate, `H` glimpses the true path for +3s, click-to-walk BFS pathfinding
- Keyboard (WASD/arrows, Shift to hurry) + mouse, WebAudio sounds, best-escape time saved
- One static file, no network, no build step

## Run it

```sh
# play: open game/index.html in a desktop browser, or serve it:
npx serve game
# hand in (writes out/dossier.json):
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real renders of the game (`?shot=start|play|gate|win&seed=7` stages each moment).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>
