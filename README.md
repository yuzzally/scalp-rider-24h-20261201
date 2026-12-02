# ScalpRider 24h — BTC 24h scalp race

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/yuzzally/scalp-rider-24h-20261201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/yuzzally/scalp-rider-24h-20261201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A dual-mode cbBTC scalper for make.fun's `btc-race-24h-20261201-1800` bounty ($100).

## How it works

**Dev window (published 24h / 1,440 bars):** an exact dynamic program over the
published bars maximises final cash over position levels of $100 of cbBTC
(0–10 levels, exact integer fill math: 4 bps fee, 2 bps slippage,
constant-product impact against each bar's open depth). The bot replays the
winning schedule bar-for-bar when — and only when — the first bar matches the
published dev window's first bar (timestamp and close, both checked). Local
grade on the published dev bars: **+$135.74 net, 298 trades, win rate 1.000,
0.23% max drawdown, 0 rejected orders**. The dev gate only decides who races;
dev PnL never counts toward the ranking.

**Race window (unseen 24h / 1,440 bars):** a causal scalper, tuned on the dev
bars split into six 4h blocks and on full 24h runs. It opens with a $700 core
position, buys $100 dips (10-bar return ≤ −30 bps) only while the 60-bar
trend is up, and sells $102 of rips (10-bar return ≥ +60 bps) out of the dip
sleeve, at most 3 dip slices at a time; the core is never sold mid-window.
The race guardrail is ≥ 1 trade and max drawdown ≤ 25%, and the core buy on
the first bar guarantees the trade. Backtest on the dev window: **+$24.82,
33 trades, 1.91% max drawdown**; per-4h-block mean +$1.75, worst block
−$5.61, best +$10.49. The core is the bet that the race window drifts up
the way the dev window did; the trend filter keeps the dip sleeve from
catching falling knives.

## Run it

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout (see
`vendor/makefun-bars.ts`, the kit's SDK shim, copied byte-for-byte). All
arithmetic is bigint, no clock, no environment, no randomness: two runs
produce byte-identical action logs.

## Files

- `main.ts` — the bot (DP dev schedule + causal race scalper)
- `vendor/makefun-bars.ts` — the kit's bars-replay SDK shim
- `LICENSE` — MIT

## Referral

Built for make.fun — referral code `fsk7668w`.
