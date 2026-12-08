# Fresh-Launch Pyramid Bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/nazarakaylaa-jpg/entries-pumpfun-6h-paper-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/nazarakaylaa-jpg/entries-pumpfun-6h-paper-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic paper-trading bot for the make.fun
["Pump.fun 6H Paper Bot Sprint"](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
bounty. It trades 10 SOL of paper money on a 6-hour pump.fun bonding-curve replay
(template `pumpfun-replay` / `pumpfun-forward-6h`, ranked by net PnL). Paper money
only — no real funds are traded.

## Strategy

Fresh-launch pyramid: buy clean new launches (age ≤ 30 slots, 8+ distinct buyers,
creator hasn't sold, no bundled-launch pattern) in tiny size (0.03 SOL), pyramid
into strength only (+5% steps, up to 0.50 SOL per coin), and exit fast
(-4% stop, +30% take-profit, exit on creator sell / outflow / big sell).
See [STRATEGY.md](STRATEGY.md) for the full design, the dev-window analysis, and
everything that was tried and dropped.

## Dev-window result (official local grader)

- Net PnL **+0.000769 SOL**, max drawdown 1.04%, 282 fills, 61 coins, 137 round trips
- Deterministic: two graded runs produce byte-identical action logs

## Run it

The grader runs `node main.ts` (Node 22+). To reproduce the local grade with the
competition kit:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
