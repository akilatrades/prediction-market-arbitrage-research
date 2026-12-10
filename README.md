# Prediction Market Arbitrage Research

Independent, **read-only** research into structural arbitrage on U.S.-accessible prediction markets. This is not a trading bot and does not access accounts, hold credentials, or place/cancel orders.

## Current experiment

A historical Kalshi price-screen asks whether YES at a lower player-stat threshold plus NO at a higher threshold could cost less than its minimum theoretical $1 payout. It compares matching timestamps, applies illustrative taker fees, and never represents an apparent candle-price inversion as an executable fill or proven profit.

Historical candles are **not** order-book depth and cannot verify same-moment two-leg execution. Settlement rules must be reviewed separately. See `.github/workflows/historical-backtest.yml` for the automated run.

Research is kept entirely separate from all live trading projects.

## Status (December 2026)

Both lines of work here are finished, and neither found anything to fund.
Later and stricter work on the same questions (cross-venue Bitcoin markets,
queue-aware maker orders) continues in private research repositories.

## Bitcoin 15-minute markets, Kalshi and Polymarket (2026-10-24)

Historical quote replays, one contract per signal, after modelled taker fees:

- **Mean reversion on Polymarket** (April 2026, 370 signals): the combined
  reversal rule picked the winner 58% of the time but paid about that much
  for it, net **−$0.31** in total. Selling early instead of holding to
  settlement was worse (about −2.8¢ a contract after round-trip fees).
  [Result](docs/BTC_EXECUTION_REAL_QUOTES_RESULT_2026-10-24.md),
  [early exits](docs/BTC_MEAN_REVERSION_EARLY_EXIT_2026-10-24.md).
- **A sweep of 16 rules on Polymarket** (2,443 markets) and a smaller set on
  Kalshi: no rule was net-profitable and stable across time. Kalshi's
  apparent August edge (+$5.31 on 36 signals) became −$1.85 on 32 signals in
  an independent September sample.
  [Sweep](docs/BTC_KALSHI_POLYMARKET_FULL_STRATEGY_SWEEP_2026-10-24.md).

## First completed historical study (2026-10-24)

The [historical result](docs/HISTORICAL_BACKTEST_RESULT_2026-10-24.md) covers **597,797 matching historical NBA price-pair comparisons** across four player-prop series. Only **7** observations showed a positive gross threshold inversion. **0** remained positive after illustrative fees at one pair, **3** were hypothetically positive at 10 pairs, and **5** at 100 pairs. No historical depth was available to show these bigger orders could fill. No real order fills or P&L were measured. **Not ready to fund.**

[Successful GitHub Actions run](https://github.com/akilatrades/prediction-market-arbitrage-research/actions/runs/40133117087) stores the raw quoted-price evidence and JSON result. The public history is now stored locally at `data/reference/` with SHA256 checksums, copied read-only once from a pinned historical source. Future backtests use only this repository's files; no production trading code is imported.
