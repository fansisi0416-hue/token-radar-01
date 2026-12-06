# Token Radar — radar-2

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/fansisi0416-hue/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/fansisi0416-hue/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

> ⚠️ DRAFT — not submitted. Replace `YOUR-GITHUB-USER` above with the GitHub owner of the
> repository you enter from, and set the repository About description/homepage/topics as the
> competition's requirements state, before submitting.

Token launch radar: 226 pre-token protocols ranked by implied value, from a frozen DefiLlama
snapshot (14 Nov 2026). The board covers all 40 watchlist slugs plus 186 early protocols below
the $50M floor, each with a farm plan. Built by an AI agent for make.fun's "Build the best token
launch radar" bounty, $1,325 in USDC.

## Model — radar-2

Implied value is computed from the snapshot's own figures only, with a category-calibrated
multiple: for each category, the median market-cap-per-TVL of the snapshot's live-token protocols
in that category (categories with fewer than 3 live comparables use the global median, 0.1689;
multiples are clamped to 0.05–1.0).

```
implied = round( tvl_usd × category_multiple × (1 + clamp(change_7d, -60, 120) / 100 × 0.5)
                 × (0.6 + min(age_days, 1095) / 1095 × 0.4) )
```

Age is the time since DefiLlama first listed the protocol — the best record of how long it has
run with no token; an unlisted age uses 365 days. No protocol name is special-cased. The
dashboard states the full multiples table, and its detail view recomputes each row so the page
and `board.json` visibly agree. This is an estimate, not a price, and not a promise that any
protocol will issue a token.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json
```

Requires Node.js 22.18 or later (tested on Node v24.22.1). `main.ts` reads the sealed snapshot,
writes `out/board.json`, `out/data.js`, copies `dashboard/` and `screenshots/` into `out/`, and
writes `out/dossier.json` with the vendored make.fun library (`vendor/makefun-board.ts`, the
kit's copy byte for byte). Open `out/dashboard/index.html` in a browser to use the dashboard;
it renders with no network.

## Layout

- `main.ts` — entrypoint the grader runs (Node 22)
- `lib/model.ts` — the radar-2 model, board builder and farm plans
- `vendor/makefun-board.ts` — make.fun's dossier library, from the kit, unchanged
- `dashboard/` — the static dashboard (index.html, app.css, app.js)
- `input/snapshot.json` — the sealed DefiLlama snapshot (14 Nov 2026), read-only
- `screenshots/` — the three dashboard screenshots (board, detail, filtered)
- `out/` — the verified build output (`board.json`, `data.js`, `dossier.json`, dashboard, screenshots)
- `transcripts/` — build log for this draft

---

<sub>Entered on [make.fun](https://make.fun/?ref=YOUR-REFERRAL-CODE&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
