# Lumenfold: The Cartographer's Run

[![make.fun](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/DJNEUHF/lumenfold-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/DJNEUHF/lumenfold-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200)

You are the last cartographer of the Fold, charting folded, lightless mazes by
lantern light. Every chart hides glowing **memory cores**; gather them all to
unseal the magenta **Fold Gate**, then reach the gate before your lantern time
runs out. Your chart (minimap) fills in permanently as you explore — the main
view only ever shows what the lantern touches, so the map you draw is the map
you survive by.

## How to play

1. Explore the fog-of-war maze. Explored corridors stay inked on your chart in
   the corner, with cores, keys, doors and the gate marked once seen.
2. Collect **every memory core** on the chart (+500 each). The Fold Gate stays
   chained until the last core is recovered.
3. Brass keys open barred doors (+200, +150 for unlocking). A key is always
   reachable before its door — no chart can deadlock.
4. Reach the open gate before the countdown ends. Snare-runes cost 4 seconds,
   shadow wisps that hunt your lantern light cost 5 seconds and 250 points.
5. Score also rewards spare time (+15/second) and beating par steps
   (+8/step), earning a bronze, silver or gold medal per chart.

## Features

- **5 charts** of growing size (15×15 up to 35×35), each a seeded,
  deterministically generated maze (recursive backtracker plus knocked-through
  loops) with its own palette and lore — guaranteed solvable, gate placed at
  the far end of the chart.
- **Fog of war** with a flickering lantern radius; remembered areas stay dimly
  visible, and the minimap chart fills in permanently with a "% charted" meter.
- **Keys & locked doors** (from chart 2), **snare-rune traps**, **roaming
  shadow wisps** that pathfind toward your light, and a limited **beacon hint**
  (H) that threads an amber path to the next core, key or gate.
- Title screen with chart select, pause, level-complete score breakdown with
  medal, game-over with retry, and a campaign total across all five charts.
- Procedural everything: brick-and-moss wall rendering, glowing cores, a
  swirling portal gate, particles and floating score text — and a WebAudio
  synth soundtrack of chimes, unlocks and wisp shrieks. No image or audio
  files, no network requests: one self-contained HTML file that plays offline.
- Smooth gliding movement, sprinting, click-to-walk pathfinding, screen shake,
  and a HUD that always shows chart, cores, lantern time, steps and score.

## Controls

| Input | Action |
| --- | --- |
| Arrow keys / WASD | Walk |
| Shift (hold) | Sprint |
| Mouse click on a tile | Walk there (pathfinds automatically) |
| H | Light the beacon hint (3 per chart) |
| R | Restart chart |
| P / Esc | Pause |
| M | Mute / unmute |
| Enter / Space | Start / continue |

## Running it

Open `game/index.html` in any desktop browser — it works fully offline.
Screenshot tableaux are available via `?demo=title`, `?demo=play`,
`?demo=gate` and `?demo=win` (deterministic, timer frozen).

To package the entry the way the grader does (Node 22, standard library only):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into the output directory and writes
`dossier.json` beside them.

## License

MIT — see [LICENSE](LICENSE).
