# Crisis dashboard - 2026-12-23 19:40 UTC

**State: FRAGILE, no trigger yet (late-cycle risk, not a crisis)**

Fragility (worst fragility block or valuation input) 2 | Trigger index (average) 0.15 (0 normal, 1 warn, 2 critical)

Fast trigger lines (any WARN or worse flags a trigger):

- St. Louis Fed stress index: -0.236 - ok
- Chicago Fed NFCI: -0.438 - ok
- VIX: 17.35 - ok
- HY OAS 3m change (pp): 0.9 - ok
- SLOOS C&I net tightening, change vs prior quarter (pp): 1.7 - ok
- SLOOS credit card net tightening, change vs prior quarter (pp): -2.7 - ok
- VIX / VIX3M (>1.0 = inverted, acute stress): 0.862 - ok
- MOVE index (rates vol): 86.93 - ok

| Block | Role | Score | n |
|---|---|---|---|
| Credit pricing | trigger | 0.14 | 7 |
| Household / consumer debt | fragility | 0.14 | 7 |
| Market leverage | fragility | 0.0 | 1 |
| Funding and liquidity | trigger | 0.0 | 2 |
| Growth and rates | trigger | 0.0 | 3 |
| Valuation, vol, global | mixed | 0.6 | 5 |
| Volatility regime | trigger | 0.0 | 2 |

| Indicator | As of | Value | Read | Status | Pctile (own history) | History from |
|---|---|---|---|---|---|---|
| Credit card delinquency rate, banks (%) | 2026-07-01 | 2.83 | 2.83 | ok | 31.5 | 1991-01-01 |
| Household debt service ratio (%) | 2026-07-01 | 11.068 | 11.068 | ok | 25.3 | 2005-01-01 |
| All-loan delinquency rate, banks (%) | 2026-07-01 | 1.39 | 1.39 | ok | 7.2 | 1985-01-01 |
| Single-family mortgage delinquency, banks (%) | 2026-07-01 | 1.81 | 1.81 | ok | 18.9 | 1991-01-01 |
| SLOOS net % tightening, credit cards | 2026-10-01 | 4.0 | 4.0 | ok | 47.6 | 1996-01-01 |
| SLOOS net % tightening C&I, large/mid firms | 2026-10-01 | 1.7 | 1.7 | ok | 53.1 | 1990-04-01 |
| Fitch subprime auto ABS 60+ delinquency (%) | 2026-07-31 | 6.13 | 6.13 | WARN | 66.7* | 2026-01-31 |
| Moody's Baa minus 10y (%) | 2026-12-21 | 1.56 | 1.56 | ok | 10.4 | 1986-01-02 |
| CCC OAS (%) | 2026-12-22 | 13.41 | 13.41 | WARN | 97.1* | 2023-08-01 |
| HY OAS (%) | 2026-12-22 | 3.58 | 3.58 | ok | 82.7* | 2023-07-24 |
| HY OAS 3m change (pp) | 2026-12-22 | 3.58 | 0.9 | ok | 82.7* | 2023-07-24 |
| IG OAS (%) | 2026-12-22 | 0.97 | 0.97 | ok | 75.9* | 2023-07-24 |
| SLOOS credit card net tightening, change vs prior quarter (pp) | 2026-10-01 | 4.0 | -2.7 | ok | 47.6 | 1996-01-01 |
| SLOOS C&I net tightening, change vs prior quarter (pp) | 2026-10-01 | 1.7 | 1.7 | ok | 53.1 | 1990-04-01 |
| Chicago Fed NFCI | 2026-12-18 | -0.438 | -0.438 | ok | 45.4 | 1971-01-08 |
| St. Louis Fed stress index | 2026-12-18 | -0.236 | -0.236 | ok | 47.3 | 1993-12-31 |
| 10y-3m spread (pp) | 2026-12-22 | 0.57 | 0.57 | ok | 25.4 | 1982-01-04 |
| Initial claims 4wk avg, 3m % change | 2026-12-12 | 187000.0 | -8.333 | ok | 0.7 | 1967-01-28 |
| Sahm rule indicator | 2026-11-01 | -0.03 | -0.03 | ok | 33.1 | 1959-12-01 |
| FINRA margin debt y/y (%) | 2026-11-01 | 1.361 | 12.1 | ok | 44.7 | 1998-01-01 |
| Broad USD index 3m % change | 2026-12-18 | 125.88 | 5.327 | WARN | 97.5 | 2006-01-02 |
| EM HY corporate OAS (%) | 2026-12-22 | 4.22 | 4.22 | ok | 86.5* | 2023-12-26 |
| Nonfinancial corp equity / GDP (%) - Buffett-style, percentile only | 2026-07-01 | 254.572 | 254.572 | CRIT | 99.7 | 1947-10-01 |
| USDJPY 3m % change (negative = yen carry unwind) | 2026-12-18 | 161.67 | 3.06 | ok | 72.0 | 1971-01-04 |
| VIX | 2026-12-22 | 17.35 | 17.35 | ok | 48.7 | 1990-01-02 |
| MOVE index (rates vol) | 2026-12-21 | 86.93 | 86.93 | ok | 61.9 | 2016-12-23 |
| VIX3M (info, not scored) | 2026-12-22 | 20.13 | 20.13 | n/a | 52.5 | 2007-12-04 |
| VIX / VIX3M (>1.0 = inverted, acute stress) | 2026-12-22 | 0.862 | 0.862 | ok | 32.9 | 2007-12-04 |

* percentile covers under 10 years of history (HY/IG/CCC/EM HY from 2023, subprime auto file): not a comparison with 2008 or 2020.

_Thresholds are judgment anchors, not backtested. This is a condition read, not a forecast or a timing signal._
