# STRATEGY.md — Fresh-Launch Pyramid Bot

Entry for make.fun `u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8`
("Pump.fun 6H Paper Bot Sprint", template `pumpfun-replay` / `pumpfun-forward-6h`,
ranked by `net_pnl`, 10 SOL paper, no real funds).

## What the dev data says

The kit's frozen dev window holds 1,222 coins (35 completions) over 128,058 events.
Measured on that window:

- Median coin spikes to 1.28x within ~200 slots of creation, then bleeds; only ~6%
  are still up 20% after 10,000 slots. Spikes are fast, reversals are violent.
- Fresh coins with 8+ early buyers and >= 1 SOL net inflow reach +20% within 200
  slots 47% of the time (and +50% 24% of the time) — but 74% also dip -10% first.
- First-passage race (does +10% arrive before -8%?): fresh-strong 43% win,
  mature-surge 39%, dip-buy 38%. No signal is far above breakeven before fees,
  so the edge has to come from sizing: losers stay tiny, runners get size.
- Fees dominate small trades: 1.25% curve fees per side + a fixed 105,000-lamport
  tx fee per order. Fresh curves hold little real SOL, so the 1%-of-real-reserve
  buy cap binds hard; a 0.01 SOL order pays ~1% in tx fees alone.

## The bot

**Entry — fresh launches only (age <= 30 slots):** creator's own buy <= 2.5 SOL,
creator has not sold, >= 8 distinct non-creator buyers, net SOL >= 0.5, <= 4
buyers in the create slot (bundled launch = dump in waiting), sell ratio <= 0.5,
run-up vs create price between -10% and +40%, recent 10-slot net flow >= 0.1 SOL,
real SOL 0.3-30. First buy 0.03 SOL.

**Pyramid — scale into strength only:** add 0.20 SOL when the price steps +5%
above the last add, the position is above water and net SOL still flows in, up to
0.50 SOL per coin. Losers stay at 0.03 SOL; the rare 3-14x runner is what pays.

**Exits — fast and whole:** -4% stop, 10% trailing stop once up 4%, hard
take-profit at +30% (spikes revert; letting winners run to +60% lost 0.30 SOL in
sweep), exit the moment the creator sells, fade exit on net outflow over 10
slots, exit on any single sell >= 1 SOL, 300-slot max hold, exit when the coin
goes stale (no trade for 200 slots). One entry per coin, 300-slot cooldown.

**Guardrails:** tiny 0.01 SOL probe round trips keep fills/coins on pace
(target 25 coins / 240 fills over the 6h window), satisfying the minimum bar
(>= 20 coins with >= 0.01 SOL round trips, max drawdown <= 50%).

## What was tried and dropped

- Kit pilot momentum (mature-curve surge): -9.61 SOL dev (grade-local). Buys tops.
- Kit pilot sniper (defaults + 324-combo grid): best -0.45 SOL. No pyramid, tiny size.
- Kit pilot reversion (dip-buying): -3.95 SOL dev, 2,332 fills — fee bleed.
- Mature surge-pyramid of my own (v1): best sweep -0.58 SOL. Same top-buying problem.
- Mature pullback-pyramid (v3): -0.96 SOL. Dips keep dipping.
- Fresh pyramid, loose entry (6 buyers, run-up <= 60%): -0.16 SOL.
- Fresh pyramid, strict entry (8 buyers, run-up <= 40%): **+0.001 SOL mean** over
  4 fail keys, worst -0.002, drawdown 1.1% — the shipped settings. Chosen from a
  flat region of the sweep, not a single best cell.

## Verification (official grader, process driver)

- `grade-local --driver process`: net **+0.000769 SOL**, return +0.000077, max
  drawdown 0.0104, 282 fills, 61 coins, 137 round trips, win rate 6.6%.
  Fees 0.062 SOL + tx fees 0.031 SOL. 90% bootstrap interval [-0.149, +0.226] SOL.
- Determinism: two runs produce byte-identical action logs
  (`action_log_sha256 a16a3b60…5636`, `result_sha256 dc3babc8…9516e`).
- PnL is concentrated, as the board leaders' is: top 3 coins are 98% of gains
  (best trip +0.126 SOL); net without the top coin is -0.125 SOL. The final window
  is fresh data, so this is a positive-skew bet on catching a runner, not a
  guaranteed profit — reported honestly.

## Files

- `main.ts` — entrypoint the grader runs (`node /bot/main.ts`).
- `strategy.ts` — the strategy (this file's design; `DEFAULT_PARAMS` are shipped).
- `vendor/agentfun-bot.ts` — the kit's SDK shim, vendored byte for byte (as the
  kit's own pilot baselines do).
- `tools/` — local backtest/sweep harness (copied from the kit pilot; not run by
  the grader).
