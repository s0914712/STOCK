# Sector Rotation v0.5 — parameter robustness sweep

Generated: 2026-12-26T07:09:54.608Z
Data snapshot: 2026-12-26T07:09:22.873Z (cached TWSE snapshot)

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
| ma60-exit/top2/vol-scaled | 4 | 34.09% | 28.84% | 39.48% | 10.64% | 1.69 | 1.20 | -24.18% | yes |
| ma60-exit/top1/vol-scaled | 4 | 43.20% | 29.51% | 63.87% | 34.36% | 1.56 | 0.76 | -38.69% | yes |
| ma60-block/top2/vol-scaled | 4 | 33.83% | 25.24% | 37.50% | 12.26% | 1.12 | 0.86 | -33.03% | yes |
| ma60-exit/top2/fixed-pct | 3 | 27.90% | 25.78% | 28.75% | 2.97% | 1.09 | 1.03 | -27.01% | yes |
| ma120-exit/top2/vol-scaled | 4 | 32.45% | 27.47% | 39.18% | 11.71% | 1.01 | 0.96 | -34.51% | yes |
| ma60-exit/top1/fixed-pct | 3 | 34.17% | 33.47% | 36.59% | 3.12% | 0.96 | 0.93 | -36.90% | yes |
| ma120-exit/top1/vol-scaled | 4 | 41.77% | 36.50% | 58.45% | 21.95% | 0.93 | 0.79 | -50.71% | no |
| ma60-block/top1/vol-scaled | 4 | 36.58% | 15.72% | 47.96% | 32.24% | 0.86 | 0.37 | -53.35% | no |
| ma120-exit/top2/fixed-pct | 3 | 23.20% | 18.30% | 31.60% | 13.30% | 0.81 | 0.64 | -28.66% | yes |
| none/top2/fixed-pct | 3 | 33.52% | 17.28% | 34.28% | 17.00% | 0.81 | 0.42 | -41.62% | yes |
| ma120-exit/top1/fixed-pct | 3 | 30.69% | 14.06% | 44.32% | 30.26% | 0.75 | 0.32 | -44.19% | no |
| ma60-block/top2/fixed-pct | 3 | 22.92% | 19.43% | 24.24% | 4.81% | 0.61 | 0.55 | -37.85% | yes |
| none/top1/fixed-pct | 3 | 35.49% | 3.57% | 36.61% | 33.05% | 0.60 | 0.07 | -61.07% | no |
| none/top2/vol-scaled | 4 | 25.18% | 14.10% | 30.89% | 16.80% | 0.59 | 0.31 | -46.70% | no |
| none/top1/vol-scaled | 4 | 20.36% | 10.52% | 26.88% | 16.36% | 0.40 | 0.17 | -65.85% | no |
| ma60-block/top1/fixed-pct | 3 | 19.41% | 7.27% | 35.53% | 28.27% | 0.39 | 0.14 | -50.71% | yes |

## Best fifteen configurations by Calmar

| Config | Net return | CAGR | Max DD | Calmar | Sharpe | Trades | Exposure | Years > TAIEX |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ma60-exit/top1/vol-3 | 975.45% | 63.87% | -27.58% | 2.32 | 1.74 | 62 | 66.09% | 5/5 |
| ma60-exit/top2/vol-4 | 390.33% | 39.18% | -18.65% | 2.10 | 1.56 | 102 | 65.47% | 5/5 |
| ma60-exit/top2/vol-3 | 395.48% | 39.48% | -19.17% | 2.06 | 1.58 | 115 | 65.47% | 4/5 |
| ma60-exit/top1/vol-4 | 581.75% | 49.05% | -28.96% | 1.69 | 1.40 | 56 | 66.17% | 5/5 |
| ma60-exit/top1/vol-5 | 360.25% | 37.36% | -26.29% | 1.42 | 1.21 | 52 | 66.01% | 4/5 |
| ma120-exit/top1/vol-4 | 814.88% | 58.45% | -43.58% | 1.34 | 1.46 | 51 | 72.11% | 3/5 |
| ma60-exit/top2/vol-6 | 238.27% | 28.84% | -21.80% | 1.32 | 1.30 | 90 | 65.84% | 4/5 |
| ma120-exit/top2/vol-4 | 390.35% | 39.18% | -30.25% | 1.29 | 1.39 | 94 | 71.53% | 3/5 |
| ma60-exit/top1/fixed-08 | 348.07% | 36.59% | -28.54% | 1.28 | 1.21 | 58 | 66.42% | 4/5 |
| ma60-exit/top2/fixed-08 | 201.36% | 25.78% | -21.09% | 1.22 | 1.19 | 104 | 65.76% | 4/5 |
| ma60-exit/top2/vol-5 | 240.23% | 28.99% | -24.18% | 1.20 | 1.29 | 94 | 65.59% | 4/5 |
| ma60-block/top2/vol-6 | 362.63% | 37.50% | -32.42% | 1.16 | 1.27 | 49 | 80.45% | 2/5 |
| ma60-block/top2/vol-3 | 261.94% | 30.66% | -27.37% | 1.12 | 1.22 | 82 | 77.39% | 3/5 |
| ma60-block/top2/vol-4 | 354.53% | 37.00% | -33.03% | 1.12 | 1.36 | 68 | 77.43% | 3/5 |
| ma120-exit/top2/fixed-08 | 274.54% | 31.60% | -28.35% | 1.11 | 1.28 | 87 | 70.87% | 3/5 |

## Half-sample stability

A configuration that only works in one half of the window is not a strategy.

Split at 2024-06-28.

| Config | H1 return | H1 excess | H2 return | H2 excess |
|---|---:|---:|---:|---:|
| ma60-exit/top1/vol-3 | 192.29% | 164.06% | 340.81% | 275.65% |
| ma60-exit/top2/vol-4 | 64.94% | 36.70% | 213.65% | 148.49% |
| ma60-exit/top2/vol-3 | 73.34% | 45.11% | 216.21% | 151.05% |
| ma60-exit/top1/vol-4 | 106.84% | 78.61% | 295.03% | 229.87% |
| ma60-exit/top1/vol-5 | 77.31% | 49.08% | 211.09% | 145.93% |
| ma120-exit/top1/vol-4 | 77.16% | 48.93% | 518.92% | 453.76% |
| ma60-exit/top2/vol-6 | 40.01% | 11.78% | 158.22% | 93.06% |
| ma120-exit/top2/vol-4 | 77.46% | 49.23% | 204.51% | 139.35% |
| ma60-exit/top1/fixed-08 | 48.37% | 20.14% | 261.93% | 196.77% |
| ma60-exit/top2/fixed-08 | 35.01% | 6.78% | 148.66% | 83.50% |
| ma60-exit/top2/vol-5 | 31.35% | 3.12% | 175.95% | 110.79% |
| ma60-block/top2/vol-6 | 30.69% | 2.46% | 283.00% | 217.84% |
| ma60-block/top2/vol-3 | 60.73% | 32.50% | 138.35% | 73.19% |
| ma60-block/top2/vol-4 | 110.56% | 82.33% | 133.96% | 68.80% |
| ma120-exit/top2/fixed-08 | 59.05% | 30.82% | 151.07% | 85.91% |

## v0.4 incumbents, same measurement

| Config | Net return | CAGR | Max DD | Calmar | Years > TAIEX |
|---|---:|---:|---:|---:|---:|
| v0.4 fixed 20/20 | 144.67% | 20.45% | -62.72% | 0.33 | 1/5 |
| v0.4 TP20 + trail 8% | 348.41% | 36.61% | -61.07% | 0.60 | 2/5 |
| v0.4 TP20 + trail 10% | 330.99% | 35.49% | -46.20% | 0.77 | 3/5 |

## Promotion decision

**Shadow candidate:** `ma60-exit/top2/vol-5` (family `ma60-exit/top2/vol-scaled`).

Selected as the median parameter of the most robust family. This is a forward-shadow candidate, not an approved champion; promotion still requires matured out-of-sample evidence.

### Families rejected by the gate

| Family | Reasons |
|---|---|
| ma60-block/top1/vol-scaled | worst-member Calmar below 0.5 |
| none/top2/fixed-pct | worst-member Calmar below 0.5 |
| ma120-exit/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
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
