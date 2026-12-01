# Crisis dashboard - 2026-12-01 04:05 UTC

**State: ALERT: fragile and a trigger is turning**

Fragility (worst fragility block or valuation input) 2 | Trigger index (average) 0.18 (0 normal, 1 warn, 2 critical)

Fast trigger lines (any WARN or worse flags a trigger):

- St. Louis Fed stress index: -0.07 - ok
- Chicago Fed NFCI: -0.444 - ok
- VIX: 23.81 - ok
- HY OAS 3m change (pp): 1.05 - WARN
- SLOOS C&I net tightening, change vs prior quarter (pp): 1.7 - ok
- SLOOS credit card net tightening, change vs prior quarter (pp): -2.7 - ok
- VIX / VIX3M (>1.0 = inverted, acute stress): 1.0 - ok
- MOVE index (rates vol): 94.37 - ok

Triggers hit: HY OAS 3m change (pp) (WARN)

| Block | Role | Score | n |
|---|---|---|---|
| Credit pricing | trigger | 0.29 | 7 |
| Household / consumer debt | fragility | 0.14 | 7 |
| Market leverage | fragility | 0.0 | 1 |
| Funding and liquidity | trigger | 0.0 | 2 |
| Growth and rates | trigger | 0.0 | 3 |
| Valuation, vol, global | mixed | 0.6 | 5 |
| Volatility regime | trigger | 0.0 | 2 |

| Indicator | As of | Value | Read | Status | Pctile (own history) | History from |
|---|---|---|---|---|---|---|
| Credit card delinquency rate, banks (%) | 2026-04-01 | 2.85 | 2.85 | ok | 31.7 | 1991-01-01 |
| Household debt service ratio (%) | 2026-04-01 | 11.111 | 11.111 | ok | 22.1 | 2005-01-01 |
| All-loan delinquency rate, banks (%) | 2026-04-01 | 1.42 | 1.42 | ok | 8.4 | 1985-01-01 |
| Single-family mortgage delinquency, banks (%) | 2026-04-01 | 1.86 | 1.86 | ok | 20.4 | 1991-01-01 |
| SLOOS net % tightening, credit cards | 2026-10-01 | 4.0 | 4.0 | ok | 47.6 | 1996-01-01 |
| SLOOS net % tightening C&I, large/mid firms | 2026-10-01 | 1.7 | 1.7 | ok | 53.1 | 1990-04-01 |
| Fitch subprime auto ABS 60+ delinquency (%) | 2026-07-31 | 6.13 | 6.13 | WARN | 66.7* | 2026-01-31 |
| Moody's Baa minus 10y (%) | 2026-11-27 | 1.56 | 1.56 | ok | 10.4 | 1986-01-02 |
| CCC OAS (%) | 2026-11-27 | 14.09 | 14.09 | WARN | 99.8* | 2023-08-01 |
| HY OAS (%) | 2026-11-27 | 3.68 | 3.68 | ok | 85.1* | 2023-07-24 |
| HY OAS 3m change (pp) | 2026-11-27 | 3.68 | 1.05 | WARN | 85.1* | 2023-07-24 |
| IG OAS (%) | 2026-11-27 | 0.97 | 0.97 | ok | 76.0* | 2023-07-24 |
| SLOOS credit card net tightening, change vs prior quarter (pp) | 2026-10-01 | 4.0 | -2.7 | ok | 47.6 | 1996-01-01 |
| SLOOS C&I net tightening, change vs prior quarter (pp) | 2026-10-01 | 1.7 | 1.7 | ok | 53.1 | 1990-04-01 |
| Chicago Fed NFCI | 2026-11-20 | -0.444 | -0.444 | ok | 44.9 | 1971-01-08 |
| St. Louis Fed stress index | 2026-11-20 | -0.07 | -0.07 | ok | 61.2 | 1993-12-31 |
| 10y-3m spread (pp) | 2026-11-30 | 0.61 | 0.61 | ok | 26.4 | 1982-01-04 |
| Initial claims 4wk avg, 3m % change | 2026-11-21 | 196000.0 | -4.039 | ok | 1.8 | 1967-01-28 |
| Sahm rule indicator | 2026-10-01 | 0.0 | 0.0 | ok | 43.8 | 1959-12-01 |
| FINRA margin debt y/y (%) | 2026-10-01 | 1.448 | 22.4 | ok | 68.8 | 1998-01-01 |
| Broad USD index 3m % change | 2026-11-27 | 123.988 | 4.757 | WARN | 96.3 | 2006-01-02 |
| EM HY corporate OAS (%) | 2026-11-27 | 4.34 | 4.34 | ok | 87.8* | 2023-12-01 |
| Nonfinancial corp equity / GDP (%) - Buffett-style, percentile only | 2026-04-01 | 255.046 | 255.046 | CRIT | 100.0 | 1947-10-01 |
| USDJPY 3m % change (negative = yen carry unwind) | 2026-11-23 | 159.28 | 0.233 | ok | 71.3 | 1971-01-04 |
| VIX | 2026-11-27 | 23.81 | 23.81 | ok | 78.8 | 1990-01-02 |
| MOVE index (rates vol) | 2026-11-30 | 94.37 | 94.37 | ok | 67.8 | 2016-12-01 |
| VIX3M (info, not scored) | 2026-11-27 | 23.82 | 23.82 | n/a | 72.3 | 2007-12-04 |
| VIX / VIX3M (>1.0 = inverted, acute stress) | 2026-11-27 | 1.0 | 1.0 | ok | 89.8 | 2007-12-04 |

* percentile covers under 10 years of history (HY/IG/CCC/EM HY from 2023, subprime auto file): not a comparison with 2008 or 2020.

_Thresholds are judgment anchors, not backtested. This is a condition read, not a forecast or a timing signal._
