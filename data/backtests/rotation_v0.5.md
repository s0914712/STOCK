# Sector Rotation v0.5 — parameter robustness sweep

Generated: 2027-01-02T07:36:01.609Z
Data snapshot: 2027-01-02T07:35:41.519Z (cached TWSE snapshot)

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
| ma60-exit/top2/vol-scaled | 4 | 33.37% | 28.36% | 39.11% | 10.76% | 1.62 | 1.18 | -24.17% | yes |
| ma60-exit/top1/vol-scaled | 4 | 41.86% | 28.28% | 62.36% | 34.08% | 1.51 | 0.73 | -38.74% | yes |
| ma120-exit/top2/fixed-pct | 3 | 26.88% | 21.82% | 33.42% | 11.60% | 1.25 | 0.92 | -23.70% | yes |
| ma120-exit/top2/vol-scaled | 4 | 33.76% | 27.34% | 38.10% | 10.76% | 1.15 | 1.01 | -31.59% | yes |
| ma120-exit/top1/vol-scaled | 4 | 42.35% | 39.43% | 63.43% | 24.00% | 1.10 | 0.84 | -49.34% | no |
| ma60-exit/top2/fixed-pct | 3 | 27.43% | 25.31% | 28.27% | 2.96% | 1.07 | 1.02 | -26.97% | yes |
| ma120-exit/top1/fixed-pct | 3 | 34.78% | 17.61% | 48.85% | 31.23% | 1.07 | 0.48 | -37.46% | yes |
| ma60-block/top2/vol-scaled | 4 | 30.82% | 24.80% | 37.05% | 12.25% | 0.95 | 0.85 | -36.62% | yes |
| ma60-exit/top1/fixed-pct | 3 | 32.91% | 32.22% | 35.31% | 3.10% | 0.92 | 0.89 | -36.95% | yes |
| ma60-block/top1/vol-scaled | 4 | 35.30% | 14.62% | 46.57% | 31.96% | 0.83 | 0.35 | -53.39% | no |
| none/top2/fixed-pct | 3 | 34.10% | 17.40% | 34.72% | 17.32% | 0.83 | 0.43 | -41.16% | yes |
| ma60-block/top2/fixed-pct | 3 | 22.50% | 19.06% | 23.84% | 4.78% | 0.60 | 0.54 | -37.67% | yes |
| none/top1/fixed-pct | 3 | 35.50% | 4.21% | 36.62% | 32.41% | 0.60 | 0.09 | -61.10% | no |
| none/top2/vol-scaled | 4 | 25.98% | 15.05% | 29.87% | 14.81% | 0.59 | 0.34 | -48.57% | no |
| none/top1/vol-scaled | 4 | 21.13% | 10.50% | 26.88% | 16.38% | 0.41 | 0.17 | -65.88% | no |
| ma60-block/top1/fixed-pct | 3 | 18.28% | 6.24% | 34.26% | 28.02% | 0.37 | 0.12 | -50.71% | yes |

## Best fifteen configurations by Calmar

| Config | Net return | CAGR | Max DD | Calmar | Sharpe | Trades | Exposure | Years > TAIEX |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ma60-exit/top1/vol-3 | 926.89% | 62.36% | -27.58% | 2.26 | 1.72 | 62 | 65.73% | 5/5 |
| ma60-exit/top2/vol-3 | 388.62% | 39.11% | -19.17% | 2.04 | 1.57 | 115 | 65.11% | 4/5 |
| ma60-exit/top2/vol-4 | 374.03% | 38.24% | -19.82% | 1.93 | 1.54 | 103 | 65.07% | 5/5 |
| ma120-exit/top1/vol-4 | 959.76% | 63.43% | -37.22% | 1.70 | 1.55 | 49 | 72.91% | 4/5 |
| ma60-exit/top1/vol-4 | 550.72% | 47.66% | -29.01% | 1.64 | 1.37 | 56 | 65.81% | 5/5 |
| ma120-exit/top2/fixed-08 | 299.72% | 33.42% | -22.04% | 1.52 | 1.34 | 85 | 71.55% | 4/5 |
| ma60-exit/top1/vol-5 | 339.23% | 36.06% | -26.29% | 1.37 | 1.18 | 52 | 65.65% | 4/5 |
| ma120-exit/top1/fixed-08 | 576.22% | 48.85% | -37.46% | 1.30 | 1.35 | 48 | 72.83% | 4/5 |
| ma60-exit/top2/vol-6 | 231.93% | 28.36% | -21.77% | 1.30 | 1.29 | 90 | 65.48% | 4/5 |
| ma120-exit/top2/fixed-12 | 213.90% | 26.88% | -21.43% | 1.25 | 1.20 | 60 | 72.42% | 3/5 |
| ma60-exit/top1/fixed-08 | 327.74% | 35.31% | -28.58% | 1.24 | 1.18 | 58 | 66.06% | 4/5 |
| ma120-exit/top2/vol-4 | 371.74% | 38.10% | -31.59% | 1.21 | 1.35 | 94 | 72.30% | 3/5 |
| ma60-exit/top2/fixed-08 | 195.75% | 25.31% | -21.05% | 1.20 | 1.17 | 104 | 65.40% | 4/5 |
| ma120-exit/top1/vol-3 | 393.96% | 39.43% | -32.80% | 1.20 | 1.19 | 52 | 72.50% | 4/5 |
| ma120-exit/top2/vol-6 | 335.37% | 35.81% | -30.22% | 1.18 | 1.31 | 72 | 72.58% | 3/5 |

## Half-sample stability

A configuration that only works in one half of the window is not a strategy.

Split at 2024-07-04.

| Config | H1 return | H1 excess | H2 return | H2 excess |
|---|---:|---:|---:|---:|
| ma60-exit/top1/vol-3 | 173.63% | 144.88% | 330.77% | 265.67% |
| ma60-exit/top2/vol-3 | 68.86% | 40.12% | 219.57% | 154.47% |
| ma60-exit/top2/vol-4 | 60.70% | 31.95% | 216.97% | 151.87% |
| ma120-exit/top1/vol-4 | 101.19% | 72.45% | 504.62% | 439.52% |
| ma60-exit/top1/vol-4 | 93.55% | 64.81% | 285.90% | 220.81% |
| ma120-exit/top2/fixed-08 | 71.63% | 42.89% | 148.71% | 83.61% |
| ma60-exit/top1/vol-5 | 65.90% | 37.15% | 203.90% | 138.81% |
| ma120-exit/top1/fixed-08 | 150.31% | 121.56% | 210.10% | 145.00% |
| ma60-exit/top2/vol-6 | 38.45% | 9.70% | 157.77% | 92.68% |
| ma120-exit/top2/fixed-12 | 41.25% | 12.50% | 137.55% | 72.46% |
| ma60-exit/top1/fixed-08 | 38.87% | 10.12% | 253.57% | 188.47% |
| ma120-exit/top2/vol-4 | 69.17% | 40.42% | 215.65% | 150.55% |
| ma60-exit/top2/fixed-08 | 31.26% | 2.52% | 146.32% | 81.22% |
| ma120-exit/top1/vol-3 | 208.80% | 180.05% | 83.61% | 18.51% |
| ma120-exit/top2/vol-6 | 14.28% | -14.47% | 305.07% | 239.97% |

## v0.4 incumbents, same measurement

| Config | Net return | CAGR | Max DD | Calmar | Years > TAIEX |
|---|---:|---:|---:|---:|---:|
| v0.4 fixed 20/20 | 139.01% | 19.88% | -59.10% | 0.34 | 1/5 |
| v0.4 TP20 + trail 8% | 348.01% | 36.62% | -61.10% | 0.60 | 2/5 |
| v0.4 TP20 + trail 10% | 330.57% | 35.50% | -46.20% | 0.77 | 3/5 |

## Promotion decision

**Shadow candidate:** `ma60-exit/top2/vol-5` (family `ma60-exit/top2/vol-scaled`).

Selected as the median parameter of the most robust family. This is a forward-shadow candidate, not an approved champion; promotion still requires matured out-of-sample evidence.

### Families rejected by the gate

| Family | Reasons |
|---|---|
| ma120-exit/top1/fixed-pct | worst-member Calmar below 0.5 |
| ma60-block/top1/vol-scaled | worst-member Calmar below 0.5 |
| none/top2/fixed-pct | worst-member Calmar below 0.5 |
| ma60-block/top2/fixed-pct | median Calmar below 0.8 |
| none/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| none/top2/vol-scaled | worst-member Calmar below 0.5; median Calmar below 0.8 |
| none/top1/vol-scaled | worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma60-block/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |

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
