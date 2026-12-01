# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/xinyao904575755-lang/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/xinyao904575755-lang/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

The best token launch radar: it reads a sealed snapshot of every protocol DefiLlama
tracks, ranks the pre-token ones by what their launch would be worth, and shows a
reader how to farm each one.

## The model (radar-comps-1)

Implied value follows from the snapshot's own figures, and its core is the market's
own pricing: each category carries the **median market-cap-to-TVL ratio of that
category's live-token protocols**, computed from the snapshot at run time. A lending
protocol is priced the way the market prices lending protocols; a bridge the way it
prices bridges. Categories with fewer than 3 live comps fall back to the global
median ratio.

```
implied = round( tvl_usd x category_multiple
                 x (1 + clamp(change_7d, -60, 150) / 100 x 0.5)
                 x (0.7 + min(age_days, 1095) / 1095 x 0.5)
                 x (1 + min(chains - 1, 4) x 0.03) )
```

Age is the time since the protocol was first listed: how long it has run with no
token. No protocol name is ever special-cased.

## The board

- 40 watchlist protocols (TVL at or above $50M, no token on record), all covered
- plus every other rankable pre-token protocol in the snapshot: the early radar
- live-token protocols are set aside in their own view, shown with the market's own
  market cap, never mixed into the ranking
- every row carries a 7-step farm plan with costs and times, derived from the
  protocol's category, chains, TVL and age

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path to snapshot.json>
```

`main.ts` (Node 22, standard library only) writes `board.json`, `data.js`,
`dashboard/`, `screenshots/` and `dossier.json` to the output directory. The
dashboard is a static page with no network: open `out/dashboard/index.html` in a
browser.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes the board and the dossier
- `lib/model.ts` — the comps model, the board builder and the farm plans
- `vendor/makefun-board.ts` — make.fun's dossier library, copied from the kit
- `dashboard/` — the page: `index.html`, `app.css`, `app.js`
- `screenshots/` — the board, a protocol's detail view and a filtered view
