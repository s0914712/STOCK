# Sector Rotation v0.5 — parameter robustness sweep

Generated: 2026-12-05T08:53:51.335Z
Data snapshot: 2026-12-05T08:53:35.268Z (cached TWSE snapshot)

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
| ma60-exit/top2/vol-scaled | 4 | 34.12% | 28.65% | 39.56% | 10.91% | 1.74 | 1.15 | -24.98% | yes |
| ma60-exit/top1/vol-scaled | 4 | 40.54% | 29.31% | 61.32% | 32.01% | 1.28 | 0.79 | -37.33% | yes |
| ma60-exit/top2/fixed-pct | 3 | 28.41% | 25.53% | 28.67% | 3.14% | 1.12 | 1.09 | -26.38% | yes |
| ma120-exit/top2/vol-scaled | 4 | 33.05% | 26.97% | 39.30% | 12.32% | 1.05 | 1.00 | -32.16% | yes |
| ma60-block/top2/vol-scaled | 4 | 31.77% | 24.17% | 38.69% | 14.52% | 1.01 | 0.75 | -34.29% | yes |
| ma60-exit/top1/fixed-pct | 3 | 32.55% | 31.95% | 33.93% | 1.98% | 0.93 | 0.80 | -40.04% | yes |
| ma120-exit/top2/fixed-pct | 3 | 23.75% | 18.17% | 30.25% | 12.08% | 0.88 | 0.63 | -31.44% | yes |
| ma120-exit/top1/vol-scaled | 4 | 40.12% | 34.38% | 55.40% | 21.02% | 0.84 | 0.74 | -51.85% | no |
| ma60-block/top1/vol-scaled | 4 | 34.83% | 11.04% | 42.67% | 31.63% | 0.80 | 0.26 | -54.23% | no |
| ma120-exit/top1/fixed-pct | 3 | 29.78% | 11.87% | 41.13% | 29.26% | 0.72 | 0.25 | -47.64% | no |
| none/top2/vol-scaled | 4 | 29.05% | 17.52% | 33.28% | 15.76% | 0.66 | 0.38 | -46.62% | yes |
| ma60-block/top2/fixed-pct | 3 | 22.63% | 18.65% | 25.32% | 6.67% | 0.61 | 0.53 | -37.50% | yes |
| none/top2/fixed-pct | 3 | 24.37% | 16.03% | 38.43% | 22.40% | 0.49 | 0.35 | -50.10% | yes |
| none/top1/fixed-pct | 3 | 30.62% | 1.52% | 30.66% | 29.14% | 0.44 | 0.03 | -69.13% | no |
| ma60-block/top1/fixed-pct | 3 | 18.55% | 4.86% | 35.73% | 30.87% | 0.38 | 0.10 | -50.71% | no |
| none/top1/vol-scaled | 4 | 16.39% | 7.40% | 25.99% | 18.59% | 0.25 | 0.10 | -71.08% | no |

## Best fifteen configurations by Calmar

| Config | Net return | CAGR | Max DD | Calmar | Sharpe | Trades | Exposure | Years > TAIEX |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ma60-exit/top1/vol-3 | 897.31% | 61.32% | -27.58% | 2.22 | 1.68 | 63 | 67.24% | 5/6 |
| ma60-exit/top2/vol-4 | 387.88% | 39.03% | -18.86% | 2.07 | 1.56 | 103 | 66.63% | 5/6 |
| ma60-exit/top2/vol-3 | 396.80% | 39.56% | -19.17% | 2.06 | 1.58 | 116 | 66.63% | 4/6 |
| ma60-exit/top1/vol-4 | 529.05% | 46.58% | -32.49% | 1.43 | 1.34 | 56 | 67.33% | 5/6 |
| ma60-exit/top2/vol-6 | 242.92% | 29.20% | -20.53% | 1.42 | 1.31 | 90 | 67.00% | 4/6 |
| ma120-exit/top2/vol-4 | 392.35% | 39.30% | -29.80% | 1.32 | 1.39 | 97 | 72.69% | 3/6 |
| ma60-block/top2/vol-6 | 382.14% | 38.69% | -29.41% | 1.32 | 1.30 | 49 | 81.39% | 2/6 |
| ma60-exit/top2/fixed-08 | 198.46% | 25.53% | -21.45% | 1.19 | 1.17 | 105 | 66.91% | 4/6 |
| ma120-exit/top1/vol-4 | 733.33% | 55.40% | -47.07% | 1.18 | 1.40 | 51 | 73.27% | 3/6 |
| ma60-exit/top2/vol-5 | 235.88% | 28.65% | -24.98% | 1.15 | 1.27 | 94 | 66.75% | 4/6 |
| ma60-exit/top1/vol-5 | 316.11% | 34.51% | -30.57% | 1.13 | 1.13 | 52 | 67.16% | 4/6 |
| ma60-exit/top2/fixed-12 | 232.84% | 28.41% | -25.43% | 1.12 | 1.24 | 89 | 67.00% | 4/6 |
| ma120-exit/top2/vol-6 | 330.57% | 35.47% | -32.16% | 1.10 | 1.30 | 76 | 72.94% | 2/6 |
| ma60-exit/top2/fixed-10 | 236.17% | 28.67% | -26.38% | 1.09 | 1.28 | 92 | 66.50% | 4/6 |
| ma60-block/top2/vol-3 | 253.14% | 30.00% | -28.97% | 1.04 | 1.20 | 83 | 78.59% | 3/6 |

## Half-sample stability

A configuration that only works in one half of the window is not a strategy.

Split at 2024-06-07.

| Config | H1 return | H1 excess | H2 return | H2 excess |
|---|---:|---:|---:|---:|
| ma60-exit/top1/vol-3 | 200.49% | 176.91% | 235.80% | 148.40% |
| ma60-exit/top2/vol-4 | 72.64% | 49.06% | 208.83% | 121.42% |
| ma60-exit/top2/vol-3 | 80.51% | 56.93% | 211.37% | 123.97% |
| ma60-exit/top1/vol-4 | 111.57% | 88.00% | 200.81% | 113.41% |
| ma60-exit/top2/vol-6 | 49.34% | 25.76% | 151.12% | 63.72% |
| ma120-exit/top2/vol-4 | 81.35% | 57.77% | 207.54% | 120.13% |
| ma60-block/top2/vol-6 | 46.92% | 23.34% | 284.83% | 197.43% |
| ma60-exit/top2/fixed-08 | 36.23% | 12.65% | 139.98% | 52.58% |
| ma120-exit/top1/vol-4 | 78.89% | 55.31% | 371.30% | 283.90% |
| ma60-exit/top2/vol-5 | 36.41% | 12.83% | 168.98% | 81.58% |
| ma60-exit/top1/vol-5 | 77.72% | 54.14% | 136.89% | 49.49% |
| ma60-exit/top2/fixed-12 | 40.33% | 16.76% | 166.05% | 78.64% |
| ma120-exit/top2/vol-6 | 16.61% | -6.97% | 294.50% | 207.09% |
| ma60-exit/top2/fixed-10 | 33.15% | 9.58% | 175.78% | 88.38% |
| ma60-block/top2/vol-3 | 65.13% | 41.55% | 135.37% | 47.96% |

## v0.4 incumbents, same measurement

| Config | Net return | CAGR | Max DD | Calmar | Years > TAIEX |
|---|---:|---:|---:|---:|---:|
| v0.4 fixed 20/20 | 623.06% | 50.88% | -41.67% | 1.22 | 1/6 |
| v0.4 TP20 + trail 8% | 261.39% | 30.62% | -69.13% | 0.44 | 2/6 |
| v0.4 TP20 + trail 10% | 261.88% | 30.66% | -56.04% | 0.55 | 3/6 |

## Promotion decision

**Shadow candidate:** `ma60-exit/top2/vol-6` (family `ma60-exit/top2/vol-scaled`).

Selected as the median parameter of the most robust family. This is a forward-shadow candidate, not an approved champion; promotion still requires matured out-of-sample evidence.

### Families rejected by the gate

| Family | Reasons |
|---|---|
| ma60-block/top1/vol-scaled | worst-member Calmar below 0.5 |
| ma120-exit/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| none/top2/vol-scaled | worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma60-block/top2/fixed-pct | median Calmar below 0.8 |
| none/top2/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| none/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma60-block/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8; a member is negative in the second half |
| none/top1/vol-scaled | worst-member Calmar below 0.5; median Calmar below 0.8 |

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
