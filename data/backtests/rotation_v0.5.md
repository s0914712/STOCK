# Sector Rotation v0.5 — parameter robustness sweep

Generated: 2026-12-12T15:28:46.439Z
Data snapshot: 2026-12-12T15:28:17.486Z (cached TWSE snapshot)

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
| ma60-exit/top2/vol-scaled | 4 | 33.12% | 28.29% | 39.12% | 10.83% | 1.67 | 1.21 | -23.44% | yes |
| ma60-exit/top1/vol-scaled | 4 | 39.88% | 28.09% | 57.16% | 29.07% | 1.38 | 0.77 | -36.31% | yes |
| ma60-exit/top2/fixed-pct | 3 | 27.50% | 25.61% | 28.34% | 2.73% | 1.14 | 1.08 | -25.54% | yes |
| ma60-exit/top1/fixed-pct | 3 | 31.99% | 31.31% | 32.82% | 1.51% | 0.92 | 0.89 | -36.13% | yes |
| ma120-exit/top2/vol-scaled | 4 | 30.90% | 23.27% | 39.49% | 16.22% | 0.90 | 0.75 | -35.18% | yes |
| ma60-block/top2/vol-scaled | 4 | 29.85% | 22.77% | 35.85% | 13.08% | 0.86 | 0.68 | -36.70% | yes |
| ma120-exit/top1/vol-scaled | 4 | 39.10% | 32.00% | 53.96% | 21.96% | 0.81 | 0.73 | -51.06% | no |
| ma60-block/top1/vol-scaled | 4 | 32.75% | 10.00% | 45.62% | 35.62% | 0.74 | 0.24 | -53.48% | no |
| ma120-exit/top1/fixed-pct | 3 | 28.56% | 12.20% | 39.95% | 27.75% | 0.71 | 0.28 | -43.60% | no |
| ma120-exit/top2/fixed-pct | 3 | 21.63% | 16.79% | 30.16% | 13.36% | 0.71 | 0.55 | -30.53% | yes |
| none/top2/fixed-pct | 3 | 25.27% | 11.18% | 27.35% | 16.18% | 0.57 | 0.22 | -51.90% | yes |
| ma60-block/top2/fixed-pct | 3 | 20.73% | 18.69% | 22.60% | 3.90% | 0.53 | 0.53 | -39.64% | yes |
| none/top2/vol-scaled | 4 | 21.51% | 9.98% | 29.38% | 19.40% | 0.46 | 0.21 | -51.04% | no |
| none/top1/fixed-pct | 3 | 26.73% | -3.61% | 28.93% | 32.54% | 0.39 | -0.06 | -68.46% | no |
| ma60-block/top1/fixed-pct | 3 | 17.56% | 5.67% | 34.45% | 28.78% | 0.36 | 0.11 | -50.71% | yes |
| none/top1/vol-scaled | 4 | 14.38% | 4.54% | 22.63% | 18.09% | 0.22 | 0.07 | -70.61% | no |

## Best fifteen configurations by Calmar

| Config | Net return | CAGR | Max DD | Calmar | Sharpe | Trades | Exposure | Years > TAIEX |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ma60-exit/top2/vol-4 | 389.44% | 39.12% | -16.31% | 2.40 | 1.56 | 102 | 66.21% | 5/6 |
| ma60-exit/top1/vol-3 | 779.64% | 57.16% | -27.58% | 2.07 | 1.60 | 62 | 66.83% | 5/6 |
| ma60-exit/top2/vol-3 | 369.31% | 37.91% | -19.17% | 1.98 | 1.53 | 115 | 66.17% | 4/6 |
| ma60-exit/top1/vol-4 | 501.39% | 45.21% | -31.36% | 1.44 | 1.31 | 56 | 66.91% | 5/6 |
| ma60-exit/top2/vol-6 | 231.41% | 28.29% | -20.65% | 1.37 | 1.28 | 90 | 66.58% | 4/6 |
| ma120-exit/top2/vol-4 | 395.69% | 39.49% | -29.21% | 1.35 | 1.39 | 96 | 72.28% | 3/6 |
| ma60-exit/top1/vol-5 | 316.81% | 34.55% | -26.29% | 1.31 | 1.14 | 52 | 66.75% | 4/6 |
| ma60-exit/top2/fixed-08 | 199.41% | 25.61% | -19.59% | 1.31 | 1.18 | 104 | 66.50% | 4/6 |
| ma60-exit/top2/vol-5 | 231.75% | 28.32% | -23.44% | 1.21 | 1.26 | 94 | 66.34% | 4/6 |
| ma120-exit/top1/vol-4 | 696.69% | 53.96% | -46.18% | 1.17 | 1.38 | 51 | 72.85% | 3/6 |
| ma60-exit/top2/fixed-10 | 232.03% | 28.34% | -24.87% | 1.14 | 1.28 | 92 | 66.09% | 4/6 |
| ma60-exit/top2/fixed-12 | 221.66% | 27.50% | -25.54% | 1.08 | 1.22 | 89 | 66.58% | 4/6 |
| ma60-block/top2/vol-6 | 336.43% | 35.85% | -33.98% | 1.06 | 1.24 | 49 | 79.74% | 2/6 |
| ma60-exit/top1/fixed-08 | 291.55% | 32.82% | -31.60% | 1.04 | 1.11 | 58 | 67.16% | 4/6 |
| ma60-block/top1/vol-5 | 509.52% | 45.62% | -44.03% | 1.04 | 1.30 | 36 | 75.17% | 3/6 |

## Half-sample stability

A configuration that only works in one half of the window is not a strategy.

Split at 2024-06-17.

| Config | H1 return | H1 excess | H2 return | H2 excess |
|---|---:|---:|---:|---:|
| ma60-exit/top2/vol-4 | 63.59% | 36.98% | 226.46% | 162.81% |
| ma60-exit/top1/vol-3 | 141.38% | 114.77% | 370.49% | 306.84% |
| ma60-exit/top2/vol-3 | 64.09% | 37.48% | 226.98% | 163.33% |
| ma60-exit/top1/vol-4 | 84.22% | 57.60% | 321.39% | 257.74% |
| ma60-exit/top2/vol-6 | 36.31% | 9.70% | 167.70% | 104.05% |
| ma120-exit/top2/vol-4 | 76.48% | 49.87% | 225.10% | 161.45% |
| ma60-exit/top1/vol-5 | 62.13% | 35.51% | 231.85% | 168.20% |
| ma60-exit/top2/fixed-08 | 31.99% | 5.38% | 155.59% | 91.95% |
| ma60-exit/top2/vol-5 | 27.27% | 0.65% | 186.01% | 122.37% |
| ma120-exit/top1/vol-4 | 55.76% | 29.15% | 560.22% | 496.57% |
| ma60-exit/top2/fixed-10 | 24.23% | -2.38% | 193.24% | 129.60% |
| ma60-exit/top2/fixed-12 | 31.20% | 4.59% | 179.70% | 116.05% |
| ma60-block/top2/vol-6 | 23.47% | -3.14% | 297.66% | 234.02% |
| ma60-exit/top1/fixed-08 | 30.91% | 4.29% | 286.08% | 222.43% |
| ma60-block/top1/vol-5 | 118.89% | 92.28% | 259.43% | 195.79% |

## v0.4 incumbents, same measurement

| Config | Net return | CAGR | Max DD | Calmar | Years > TAIEX |
|---|---:|---:|---:|---:|---:|
| v0.4 fixed 20/20 | 121.58% | 17.99% | -58.95% | 0.31 | 1/6 |
| v0.4 TP20 + trail 8% | 212.43% | 26.73% | -68.46% | 0.39 | 2/6 |
| v0.4 TP20 + trail 10% | 239.45% | 28.93% | -46.22% | 0.63 | 3/6 |

## Promotion decision

**Shadow candidate:** `ma60-exit/top2/vol-5` (family `ma60-exit/top2/vol-scaled`).

Selected as the median parameter of the most robust family. This is a forward-shadow candidate, not an approved champion; promotion still requires matured out-of-sample evidence.

### Families rejected by the gate

| Family | Reasons |
|---|---|
| ma60-block/top1/vol-scaled | CAGR spread 35.6pp exceeds 35pp; worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma120-exit/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma120-exit/top2/fixed-pct | median Calmar below 0.8 |
| none/top2/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma60-block/top2/fixed-pct | median Calmar below 0.8 |
| none/top2/vol-scaled | worst-member Calmar below 0.5; median Calmar below 0.8 |
| none/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
| ma60-block/top1/fixed-pct | worst-member Calmar below 0.5; median Calmar below 0.8 |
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
