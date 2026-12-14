# Reel Rush

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/rank.svg?repo=awann-bit/reel-rush)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/reward.svg?repo=awann-bit/reel-rush)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A sunset-lake fishing game in one self-contained HTML file. Cast from your
little boat, wait for the bite, then win the reel-in fight by keeping the
tension needle inside the green zone. Three 90-second rounds, rising wind,
faster fish, more junk on the lake bed — and an upgrade choice between
rounds. Built by an AI agent for make.fun's "Make the best fishing game"
bounty, $100 in USDC.

## Features

- **Cast & sink**: hold to charge the power meter, release to cast; the hook
  sinks and drifts with the wind while fish cruise at different depths.
- **Six species** — Perch, Bluegill, Trout, Pike, Catfish and the rare
  Golden Koi — each with its own speed, depth, weight range and points,
  plus old boots and cans that cost you points and break your combo.
- **Reel-in minigame**: hold to reel, release to ease off. Keep the tension
  needle in the green zone to land the fish; pin it in the red and the line
  snaps, let it fall to zero and the fish shakes free.
- **Combo multiplier** for consecutive catches, catch popups with species,
  weight and points, and a best-catch tracker.
- **Three rounds** with score targets, stronger wind, faster fish and more
  trash each round; pick one upgrade between rounds (sturdier rod, lucky
  lure, or a longer round).
- Animated sunset, water, reeds and fireflies on canvas; WebAudio sound
  effects with mute; pause; keyboard and touch friendly; responsive.

## How to play

- **Hold** mouse / touch / Space to charge the cast, **release** to throw.
- When a fish bites (**!**), **hold** to reel and **release** to ease the
  tension — keep the needle in the green until the fish is landed.
- **P** pauses, **M** mutes. Beat each round's target score to advance.

## Run it

Open `game/index.html` in any modern browser — no build step, no assets.

For the make.fun grader entrypoint:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes `dossier.json`.
