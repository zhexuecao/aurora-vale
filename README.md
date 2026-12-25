# 🌿 Aurora Vale — A Tiny Open World

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/zhexuecao/aurora-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/zhexuecao/aurora-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Entered in the [make.fun open world game bounty](https://make.fun/bounty/best-open-world-game-20261224-0000).

A complete, original, top-down **open-world browser game** in a single HTML file.
Cross a 3600×2600 vale **on foot or in a little red car**, deliver parcels between
named landmarks, and finish the five-stop **Grand Tour** before the festival lanterns light.

Everything — world, art, animation, sound — is generated in code.
**No external assets, no network requests, plays fully offline** from static files
in a desktop browser.

## How to play

Open `game/index.html` in a desktop browser (double-click works), then press
**Start the Grand Tour**.

| Input | Action |
|---|---|
| `W A S D` / Arrow keys | Walk (or drive) |
| `Shift` | Sprint (uses energy) |
| `E` | Enter / exit the little red car — **roads are faster** |
| Mouse click | Set a waypoint; your character/car travels there |
| `H` | Honk while driving |
| `P` / `Esc` | Pause |
| `M` | Mute sound |

### The world

- 🏡 **Sunpetal Village** — houses with smoking chimneys, a fountain plaza, lamps that glow at dusk, named NPCs
- 🌲 **Whisperwood** — a deep green forest in the north-west
- 💧 **Mirror Lake** — shimmering water, a wooden dock and a sailboat
- 🌴 **Golden Oasis** — palm trees and dunes in the south-east desert
- 🏔️ **Frostpeak** — snow-capped peaks in the north-east
- 🌈 **Rainbow Falls** — a waterfall under a permanent rainbow

A great road (plus a northern branch) joins every landmark, so the whole world
can be crossed on foot or by vehicle. The **minimap** (bottom-right) shows the
full map, roads, landmarks, your car, and a dashed golden **route** to the
current quest objective, with a live distance readout in the quest tracker.

### The Grand Tour (quest chain)

1. A parcel for Whisperwood 🌲
2. Letters by Mirror Lake 💧
3. Spices for the Golden Oasis 🌴
4. A lantern for Frostpeak 🏔️
5. Home to Sunpetal Village 🏡

Each delivery pays coins. Along the way: collect 🪙 coins, ⭐ stars and ❤️ hearts,
meet wandering villagers, rabbits and deer, and watch a full **day–night cycle**
(6 minutes) with dusk light, glowing lamps and biome weather particles
(petals, snow, sand sparkles). Finishing the tour shows your time, coins and stars.

## Screenshot / demo scenes

Append a query parameter to stage an attractive scene instantly:

- `game/index.html?shot=1` — Sunpetal Village: character, houses, car, quest + minimap route
- `game/index.html?shot=2` — driving the Golden Route toward the oasis
- `game/index.html?shot=3` — Mirror Lake at golden hour
- `game/index.html?shot=4` — whole-world overview: full map, route and every landmark

The images in `screenshots/` are renders of these exact scenes produced by
executing the game's own canvas code locally (the build VM's Chromium could not
start headless, so its drawing calls were recorded and rasterized instead);
opening the URLs above in a desktop browser reproduces the same scenes.

## Build

Requires Node.js 22+ (no dependencies, no network):

```bash
node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes `out/dossier.json`
(title, description, controls, features, screenshot list) for judges.

## Repository layout

```
main.ts            # build script: writes out/ + dossier.json
game/index.html    # the entire game (inline CSS/JS, generated art & sound)
screenshots/       # real renders of ?shot=1..4
LICENSE            # MIT (SPDX)
README.md
```

> **TODO(kit):** the make.fun game kit requires `vendor/makefun-game.ts`.
> We don't have the kit yet, so that file is intentionally **not** faked here.
> When the kit is available, vendor it at `vendor/makefun-game.ts` and swap the
> dossier-writing step in `main.ts` for the kit entrypoint; `game/index.html`
> needs no changes.

## License

MIT — see [LICENSE](LICENSE).
