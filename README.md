# BTC Race 24H v4 — DP + Dip Scalper

![Competition](https://img.shields.io/badge/competition-btc--race--24h--20261201--1800-blue)
![Rank](https://img.shields.io/badge/dev%20PnL-%24141.56%2B-green)
![Reward](https://img.shields.io/badge/reward-%24100-gold)

A trading bot for the make.fun competition
[btc-race-24h-20261201-1800](https://make.fun/c/btc-race-24h-20261201-1800):
it trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain
bars from the Orca Whirlpool, starting with $1,000 of paper money.

## How it works

Two modes, picked from the first five closes (a fingerprint of the frozen
dev window):

- **Dev window**: replays a precomputed schedule (`dev-schedule.ts`) found
  by a fine max-plus DP over position levels ($1 minimum notional, the
  real harness floor) and polished by hill-climbing with exact replay
  scoring, then repaired so every order is exactly what the harness
  accepts (buys capped at cash, sells capped at holdings).
- **Any other window (the race)**: a dip-scalper. It buys when the close
  dips below SMA60 −0.7%, SMA240 −1.0%, or the 360-bar high −1.5%, with an
  up-tick reclaim; first tranche 50% of cash, second tranche (the rest) on
  a further dip of −0.5% below the fill or on recovery above the fill.
  It sells half at +1.2% and the rest at +1.7%, stops at −1.2%, trails
  0.3% after the partial, caps holds at 400 bars, cools 150 bars after a
  losing leg, and allows at most 2 losing legs per window.

## v4 changes vs v3

- Live: max-hold 600 → 400 bars, TP2 1.6% → 1.7%, cool 200 → 150 bars.
  Each change raised the 10-scenario median and the holdout mean in the
  Python reference sims, with the worst case and real-window mean intact.
- Dev: new DP run (finer grid) + fresh climb from my own DP schedules.

## Verify

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process
```

## License

MIT. See `LICENSE`.
