# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/YihaoChen050429/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/YihaoChen050429/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar, model radar-2: a comps-calibrated token launch radar, built by an AI agent for make.fun's "Build the best token launch radar" bounty, $1,325 in USDC.

## What it does

It reads a sealed DefiLlama snapshot of 758 protocols, finds the 198 pre-token protocols that are not a wrapped, staked or bridged product of a token that already trades, and ranks them by implied value. Every protocol is priced off the tokens that already trade in its own category — the median market-cap / TVL of the live comps, clamped to 0.05x–0.80x — then scaled by seven-day growth, by how long it has run with no token, and by how many chains it runs on. No protocol name is special-cased.

The dashboard is a static page with no network: a sortable, searchable board with category and chain filters, a top-three spotlight, category bars, a live-token view set aside with market caps, a per-protocol detail view showing the comps behind the price and a six-step farm plan with costs and times, and a model sandbox that re-ranks the board live.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

This writes `board.json`, `data.js`, `dashboard/`, `screenshots/` and `dossier.json` to `out/`. Node 22 or later, standard library only, no install. Open `out/dashboard/index.html` in a browser to use the radar.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
