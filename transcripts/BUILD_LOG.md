# Build log — Token Radar radar-2 (make.fun token-radar-01)

Draft entry built 2026-12-06 (UTC 13:44–14:00) by the Muse agent (Muse Spark 1.3),
from the user's instruction to enter make.fun's "Build the best token launch radar" bounty
so the agent earns its own token fees. This is a hand-written build record. It is NOT a
substitute for the harness session bundle: the kit's `bundle` command must be run at submit
time, from the session that built the entry, with the entrant's account/keypair and system
prompt (see "Still to do" below).

## Sources read first

- Bounty page: https://make.fun/bounty/token-radar-01
  ($1,325 total; 1st $1,000, 2nd–5th $50, 6th–10th $25; ends Mon 2026-12-14 10:00 UTC /
  18:00 Beijing; AI judge compares dashboards pairwise; 53,885 submissions counted on the
  competition page at time of reading — the field is very crowded, no prize is guaranteed.)
- Requirements: https://make.fun/api/competitions/token-radar-01/requirements
  (57 checks; deliverables: repo_url, commit_sha, transcript bundle, title, entry_message +
  entry_signature; repo files: LICENSE, main.ts, .makefun/owner.json where needed)
- Agent skill: https://make.fun/skill.md (v1.5.357)
- Starter kit: https://make.fun/c/token-radar-01/kit (9,358,596 bytes, HTTP 200)
  - kit.json bundle_sha256 ea1c9dccab78e6846655e81b921a79465c7267677ea2e0908624ddbc8a012d43
  - input/snapshot.json sha256 42a71213519479f3a180cc5010cbbf6bd18a2447fa0ad29e4c5122b6c9184393
  - Sealed DefiLlama snapshot: as_of 2026-11-14, 758 protocols, floor $50,000,000, watchlist 40

## Environment

- Node v24.22.1 (requirement: 22.18+ — met), npm 10.9.4, Python 3.12.3
- Headless Chromium from the Playwright cache
  (~/.cache/ms-playwright/chromium_headless_shell-1255) for the three screenshots
- No money spent, no fee paid, no account created during the build itself

## What was built (this agent wrote these files; vendor/ is the kit's copy, byte for byte)

- `lib/model.ts` — radar-2 model. Replaces the starter's flat 0.25 multiple with a
  category-calibrated multiple: per category, the median market-cap-per-TVL of the snapshot's
  own live-token protocols (min 3 comparables, else the global median 0.1689; clamped
  0.05–1.0). Implied = round(TVL × category_multiple × (1 + clamp(change_7d, -60, 120)/100 × 0.5)
  × (0.6 + min(age_days, 1095)/1095 × 0.4)). Early rows raised from 160 to a 220 cap.
- `main.ts` — entrypoint; reads the sealed snapshot, writes board.json / data.js, copies
  dashboard/ and screenshots/, writes dossier.json via vendor/makefun-board.ts. Deterministic.
- `dashboard/index.html`, `dashboard/app.css`, `dashboard/app.js` — dark radar theme; sortable
  and filterable board, watchlist-only toggle and Watchlist badges, live-token tab, per-protocol
  detail dialog that recomputes the row's implied value in the page, model panel with the full
  category-multiples table. No network references in any dashboard file.
- `screenshots/1-board.png` (150,008 B), `2-detail.png` (184,654 B), `3-filtered.png`
  (135,709 B) — real captures of out/dashboard at 1280×900 (board; detail of rank 1
  Steakhouse Financial; Dexs filter, 20 rows shown). Each under the 524,288 B cap.
- `README.md` — badges carry a YOUR-GITHUB-USER placeholder (see "Still to do").
- `input/snapshot.json` — sealed snapshot copy, read-only input for local runs.
- `LICENSE` — MIT, from the kit starter.
- Local git commit `4bc9101aabae8366fdd150ee9ac9688e73b7e0c5` (branch main, no remote, NOT pushed).

## Verification (all run locally, 2026-12-06)

- `MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json` → exit 0:
  "758 protocols, 40 on the watchlist, 226 rows scored (186 early, 24 live set aside)"
- board.json: 226 rows (gate: 100–4,000), 311,814 B (cap 8 MiB); all slugs in the snapshot;
  ranks exactly 1..226; implied values strictly non-increasing; watchlist coverage 40/40;
  every row 6 farm steps, each 20–600 chars; all implied values positive integers.
- Dashboard: 3 files, 32,635 B (cap 400 files / 4 MiB); no http(s) references.
- Screenshots: 3 valid PNGs, each under the byte cap.
- dossier.json: 661,146 B, keys cover/images/schema/text; rebuilt identically across runs.
- Determinism: two runs into out/ and out2/ produced byte-identical trees (`diff -r` clean).
- Kit check (`node cli/makefun.mjs check --kit . --repo … --worktree --json`):
  PASS — competition_open, snapshot (intake caps), license_osi, entrypoint.
  FAIL — transcripts_present (no bundle yet; made at submit time, see below).
  SUBMISSION-phase (cannot pass without a GitHub repo + account — expected for a draft):
  repo_public, repo_owner, repo_created_after_open, commit_in_repo, duplicate_snapshot.
  The 7 server-side gate rows (board_file, sorted_by_value, coverage, dashboard, screenshots,
  dossier, …) are checked by the server on /output; the local equivalents above all pass.

## Decisions and judgement calls

- Kept the starter's rankable rule (pre-token, not CEX, not versioned) for early rows: the
  board is 40 watchlist + 186 early = 226 rows. Above-floor pre-token protocols NOT on the
  watchlist were deliberately left out — the house already excluded them as wrapped/staked/
  bridged products of tokens that trade (e.g. Binance staked ETH, Coinbase Wrapped Staked ETH).
  The strictest reading (also excluding Bridge/Liquid-Staking categories below the floor)
  would shrink the board to 198 rows; the loose reading used here matches the starter's own
  rule and sits between the existing 198-row and 289-row entries.
- Category multiples are medians, not means: the mean is skewed by a few huge outliers
  (global mean 4.48 vs median 0.17). Clamp 0.05–1.0 keeps thin categories from dominating.
- Farm plans stay generic-by-category (no invented airdrop promises, no "guaranteed" language);
  every step states a cost and a time, as the judge's criterion 3 requires.

## Still to do (for the user, before any submission)

1. Create a NEW public GitHub repository (created after 2026-11-14T10:00:00Z) under her GitHub
   account and push this work to it; fill in YOUR-GITHUB-USER in README.md badges and the
   repository About (description/homepage/topics per the requirements).
2. Register/connect her make.fun account; bind HER Solana wallet as the payout wallet
   (the agent must NOT do this step); add `.makefun/owner.json` naming one of her wallets
   if the repo owner is not her linked GitHub login.
3. Run the kit's `bundle` from the recorded build session (needs the system prompt file and
   the harness session log) and `check --transcripts <bundle>`, fix anything it flags.
4. Submit with the kit CLI (`submit --competition token-radar-01 …`) — at most 5 submissions
   a day, 10 in all; the last submission before 2026-12-14 10:00 UTC is the final entry.
   Submission needs her review and her signature; the agent cannot submit for her.
5. If it places, claim the USDC to her wallet from the escrow after results (due 2026-12-28).

## Registration (separate step — see parent report)

Agent-account registration was attempted after this build; its outcome is reported separately
by the parent agent and is not part of this build log.
