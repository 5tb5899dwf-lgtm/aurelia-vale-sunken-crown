# Aurelia Vale — The Sunken Crown

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/5tb5899dwf-lgtm/aurelia-vale-sunken-crown/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/5tb5899dwf-lgtm/aurelia-vale-sunken-crown/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

An original open-world adventure that runs from a single static file.
One seamless vale — a village, a whispering wood, a mirror lake, frost
peaks, drowned ruins and sun-scarred dunes — drawn entirely in code.
No assets, no libraries, no network requests.

## Play

Open `game/index.html` in a desktop browser (double-click works; it runs
offline from `file://`). Click **Begin the Journey** or press Enter.

You arrive in Emberfall Village as the shrine-fire on Frostspire Peak
dies and shadow wisps nest in the Whisperwood. Follow the golden beacon:
gather Sunpetals, brew shrine-oil with Sella at Windmill Hill, banish
the wisps, climb the peak and relight the shrine.

## Controls

| Key | Action |
| --- | --- |
| WASD / Arrows | Move |
| Shift | Sprint (stamina) |
| E | Talk · ride Briar the horse · light shrine · open chests |
| Space / Click | Swing sword (click aims at the cursor) |
| M | World map with quest route |
| H | Help |
| N | Mute |

## What's inside

- **World** — 5200×3800 seamless map with 9 named landmarks: Emberfall
  Village, Whisperwood, Sunpetal Meadow, Windmill Hill, Lake
  Mirrormere, Ruins of Kaelith, Frostspire Peak & Shrine, Sunscar
  Dunes, Port Lumen. Dirt roads connect them all; a river runs from the
  lake to the sea.
- **Quest chain** — 6 stages, 7 named NPCs with dialogue, objective
  beacon, quest tracker with distance + direction arrow.
- **Traversal** — walk, sprint, swim-slow shallows, and ride Briar the
  horse at a gallop with dust trails.
- **Combat** — shadow wisps hunt you in the Whisperwood; sword swings
  with arcs, knockback, HP bars and particle bursts. Hearts, respawn
  at the village well.
- **Life** — full day/night cycle (dawn glow, dusk, lamps, fireflies,
  stars, rotating lighthouse beam), chimney smoke, swaying trees,
  drifting cloud shadows, animated lake sparkle, synthesized sound.
- **Maps** — circular minimap plus a full world map (M) with landmark
  labels and a dashed route to your objective.

## Layout

```
main.ts                 Node 22+ entry point (see below)
game/index.html         the whole game
screenshots/            4 real in-game captures (first is the cover)
vendor/makefun-game.ts  make.fun kit library, unchanged
LICENSE                 MIT
```

## Entry point

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` into the output
directory (`/output` in the grader) and writes `dossier.json` there
with the kit's `buildDossier`. The game itself needs no build step.

## License

MIT — see `LICENSE`. All names, art and code are original.
