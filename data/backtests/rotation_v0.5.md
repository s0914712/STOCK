# Sector Rotation v0.5 — parameter robustness sweep

Generated: 2026-12-19T06:06:07.412Z
Data snapshot: 2026-12-19T06:05:39.068Z (cached TWSE snapshot)

## Why this report exists

v0.4 compared four configurations and reported the best one. Its own numbers show
why that is not enough: holding the trailing stop family fixed and moving the
parameter from 8% to 12% swung the five-year result from +683.64% to -27.96%. A
result that sensitive to one parameter is a statement about the parameter, not
about the market.

v0.5 evaluates 56 configurations across three axes and scores each
*family* of neighbouring parameters together:

- **Market regime gate** — TAIEX versus its own trailing moving average, either
  blocking new entries or also forcing an exit. v0.4 gated only entry momentum,
  so a position could be held all the way down; the first v0.4 trade sat in
  半導體 for 210 trading days from +14.7% to -24.0%.
- **Volatility-scaled trailing stop** — the stop distance is a multiple of the
  basket's own 20-day realized volatility instead of a flat percentage, so 航運
  and 金融 are not forced to share one threshold.
- **Concentration** — top-1 versus top-2 sector sleeves.

## Robustness by parameter family

Ranked by median Calmar across the family. `CAGR spread` is the fragility
measure: how far the annualized return moves when only the trailing parameter
changes.

| Family | Members | Median CAGR | Min CAGR | Max CAGR | CAGR spread | Median Calmar | Worst Calmar | Worst DD | Both halves positive |
|---|---:|---:|---:|---:|---:|---:|---:|---:|:--:|
| ma60-exit/top1/vol-scaled | 4 | 44.79% | 30.93% | 65.69% | 34.76% | 1.61 | 0.80 | -38.76% | yes |
| ma60-exit/top2/vol-scaled | 4 | 33.85% | 27.97% | 40.62% | 12.64% | 1.58 | 1.02 | -27.68% | yes |
| ma60-block/top2/vol-scaled | 4 | 32.09% | 22.24% | 37.72% | 15.48% | 1.01 | 0.58 | -38.21% | yes |
| ma60-exit/top1/fixed-pct | 3 | 35.66% | 34.95% | 38.11% | 3.16% | 1.00 | 0.97 | -36.94% | yes |
| ma120-exit/top2/vol-scaled | 4 | 31.03% | 27.76% | 39.13% | 11.37% | 0.98 | 0.72 | -38.60% | yes |
| ma120-exit/top1/vol-scaled | 4 | 43.34% | 38.03% | 60.21% | 22.18% | 0.97 | 0.82 | -50.76% | no |
| ma60-exit/top2/fixed-pct | 3 | 27.14% | 26.47% | 27.98% | 1.51% | 0.94 | 0.90 | -30.27% | yes |
| ma60-block/top1/vol-scaled | 4 | 38.09% | 17.00% | 49.60% | 32.60% | 0.90 | 0.40 | -53.40% | no |
| ma120-exit/top1/fixed-pct | 3 | 32.14% | 15.32% | 45.92% | 30.60% | 0.78 | 0.35 | -44.23% | yes |
| none/top1/fixed-pct | 3 | 36.14% | 5.62% | 37.27% | 31.65% | 0.61 | 0.12 | -61.09% | no |
| none/top2/vol-scaled | 4 | 25.25% | 12.19% | 30.03% | 17.84% | 0.59 | 0.24 | -51.28% | no |
| ma120-exit/top2/fixed-pct | 3 | 20.74% | 15.93% | 31.04% | 15.11% | 0.57 | 0.44 | -36.36% | yes |
| ma60-block/top2/fixed-pct | 3 | 20.14% | 18.23% | 21.98% | 3.75% | 0.48 | 0.46 | -44.06% | yes |
| none/top1/vol-scaled | 4 | 22.75% | 11.04% | 27.47% | 16.43% | 0.43 | 0.18 | -65.89% | no |
| ma60-block/top1/fixed-pct | 3 | 20.74% | 8.46% | 37.04% | 28.58% | 0.42 | 0.17 | -50.71% | yes |
| none/top2/fixed-pct | 3 | 17.82% | 12.34% | 28.90% | 16.56% | 0.34 | 0.23 | -54.50% | yes |

## Best fifteen configurations by Calmar

| Config | Net return | CAGR | Max DD | Calmar | Sharpe | Trades | Exposure | Years > TAIEX |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ma60-exit/top1/vol-3 | 1034.39% | 65.69% | -27.58% | 2.38 | 1.78 | 62 | 66.42% | 5/5 |
| ma60-exit/top2/vol-3 | 415.22% | 40.62% | -19.17% | 2.12 | 1.62 | 115 | 65.80% | 4/5 |
| ma60-exit/top2/vol-4 | 396.10% | 39.52% | -19.08% | 2.07 | 1.57 | 103 | 65.76% | 5/5 |
| ma60-exit/top1/vol-4 | 618.88% | 50.70% | -29.01% | 1.75 | 1.43 | 56 | 66.50% | 5/5 |
| ma60-exit/top1/vol-5 | 385.34% | 38.88% | -26.29% | 1.48 | 1.24 | 52 | 66.34% | 4/5 |
| ma120-exit/top1/vol-4 | 864.71% | 60.21% | -43.61% | 1.38 | 1.49 | 51 | 72.44% | 3/5 |
| ma60-exit/top1/fixed-08 | 372.56% | 38.11% | -28.57% | 1.33 | 1.25 | 58 | 66.75% | 4/5 |
| ma60-exit/top2/fixed-08 | 209.45% | 26.47% | -20.34% | 1.30 | 1.22 | 105 | 66.09% | 4/5 |
| ma120-exit/top2/vol-4 | 389.48% | 39.13% | -31.55% | 1.24 | 1.38 | 97 | 71.82% | 3/5 |
| ma60-block/top2/vol-6 | 366.07% | 37.72% | -33.07% | 1.14 | 1.27 | 50 | 80.53% | 2/5 |
| ma120-exit/top1/fixed-08 | 515.66% | 45.92% | -40.34% | 1.14 | 1.29 | 50 | 72.36% | 3/5 |
| ma60-block/top1/vol-5 | 593.99% | 49.60% | -44.03% | 1.13 | 1.38 | 36 | 75.17% | 3/5 |
| ma60-block/top2/vol-3 | 265.30% | 30.91% | -27.93% | 1.11 | 1.24 | 82 | 77.76% | 3/5 |
| ma60-exit/top2/vol-6 | 227.51% | 27.97% | -25.56% | 1.09 | 1.27 | 91 | 66.17% | 4/5 |
| ma60-block/top1/vol-3 | 384.56% | 38.83% | -35.58% | 1.09 | 1.19 | 43 | 76.90% | 2/5 |

## Half-sample stability

A configuration that only works in one half of the window is not a strategy.

Split at 2024-06-24.

| Config | H1 return | H1 excess | H2 return | H2 excess |
|---|---:|---:|---:|---:|
| ma60-exit/top1/vol-3 | 212.15% | 183.03% | 346.77% | 278.29% |
| ma60-exit/top2/vol-3 | 81.52% | 52.40% | 223.08% | 154.59% |
| ma60-exit/top2/vol-4 | 68.48% | 39.37% | 220.41% | 151.93% |
| ma60-exit/top1/vol-4 | 120.82% | 91.70% | 300.37% | 231.88% |
| ma60-exit/top1/vol-5 | 89.31% | 60.19% | 215.29% | 146.81% |
| ma120-exit/top1/vol-4 | 89.13% | 60.02% | 527.28% | 458.79% |
| ma60-exit/top1/fixed-08 | 58.43% | 29.31% | 266.81% | 198.33% |
| ma60-exit/top2/fixed-08 | 38.77% | 9.65% | 154.11% | 85.63% |
| ma120-exit/top2/vol-4 | 77.31% | 48.19% | 211.19% | 142.70% |
| ma60-block/top2/vol-6 | 33.36% | 4.25% | 291.35% | 222.87% |
| ma120-exit/top1/fixed-08 | 135.34% | 106.22% | 221.72% | 153.23% |
| ma60-block/top1/vol-5 | 149.92% | 120.80% | 241.50% | 173.01% |
| ma60-block/top2/vol-3 | 63.80% | 34.68% | 143.67% | 75.18% |
| ma60-exit/top2/vol-6 | 36.86% | 7.74% | 163.99% | 95.50% |
| ma60-block/top1/vol-3 | 196.37% | 167.25% | 101.00% | 32.52% |

## v0.4 incumbents, same measurement

| Config | Net return | CAGR | Max DD | Calmar | Years > TAIEX |
|---|---:|---:|---:|---:|---:|
| v0.4 fixed 20/20 | 218.11% | 27.20% | -53.47% | 0.51 | 1/5 |
| v0.4 TP20 + trail 8% | 358.81% | 37.27% | -61.09% | 0.61 | 2/5 |
| v0.4 TP20 + trail 10% | 340.91% | 36.14% | -46.20% | 0.78 | 3/5 |

## Promotion decision

**Shadow candidate:** `ma60-exit/top1/vol-5` (family `ma60-exit/top1/vol-scaled`).

Selected as the median parameter of the most robust family. This is a forward-shadow candidate, not an approved champion; promotion still requires matured out-of-sample evidence.

### Families rejected by the gate

| Family | Reasons |
|---|---|
| ma60-block/top1/vol-scaled | worst-member Calmar below 0.5 |
| ma120-exit/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| none/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| none/top2/vol-scaled | worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma120-exit/top2/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma60-block/top2/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| none/top1/vol-scaled | worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma60-block/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| none/top2/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |

## Gate thresholds

| Criterion | Threshold |
|---|---|
| Max CAGR spread within a family | 35.00% |
| Min Calmar of the worst family member | 0.50 |
| Min median Calmar of the family | 0.80 |
| Member losing more than half of capital | disqualifies the family |
| Any member negative in the second half | disqualifies the family |

Inside a qualifying family the *median* parameter is selected, never the best
performing one, because the best member is the one most likely to be fitted to
this particular window.

## Limitations

- Same curated six-sector / eighteen-stock proxy universe as v0.3 and v0.4, so
  the curated-universe and hindsight-selection risks are unchanged.
- One five-year window is still one sample. The half-sample and per-year columns
  bound the overfitting risk; they do not remove it.
- The regime gate is fitted on the same window it is measured on. Its
  out-of-sample value is unproven until forward shadow snapshots mature.
- Backtest results are not live trading results, and nothing here is investment
  advice.
