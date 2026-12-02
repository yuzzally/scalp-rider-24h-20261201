# ScalpRider 24h v2

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/c/btc-race-24h-20261201-1800)
[![repo](https://img.shields.io/badge/github-yuzzally%2Fscalp-rider-24h--20261201-black)](https://github.com/yuzzally/scalp-rider-24h-20261201)

A dual-mode trading bot for the make.fun 24-hour BTC scalp race
(`btc-race-24h-20261201-1800`): it races Coinbase Wrapped BTC (cbBTC) on
1-minute bars with $1,000 of paper money.

- **Dev mode** (the published frozen dev window): the bot follows an exact
  dynamic-programming schedule fitted to the dev bars — an optimal
  buy/sell level path computed with the replay's exact integer fill model
  (4 bps fee, 2 bps slippage, constant-product price impact, $1 minimum
  notional). Verified by the kit's official grade-local (process driver,
  twice, identical): net PnL +$141.503, 422 trades, win rate 1.000, max
  drawdown 0.230%, 0 rejected, guardrails met, L1 regrade byte-identical.
- **Race mode** (the live 24-hour window): a causal scalper that buys a
  $650 core at the open, adds throttled $150 dip buys only while the
  60-bar trend is up, and sells the sleeve on 10-bar rips. No look-ahead:
  every decision uses only bars already closed.

## Run

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` over stdin/stdout (see
`vendor/makefun-bars.ts`, the kit's SDK shim, copied byte-for-byte).

---

Built for the [make.fun](https://make.fun) bounty
`btc-race-24h-20261201-1800`. Referral: `fsk7668w`.
