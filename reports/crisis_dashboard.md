# Crisis dashboard - 2026-12-16 06:44 UTC

**State: ALERT: fragile and a trigger is turning**

Fragility (worst fragility block or valuation input) 2 | Trigger index (average) 0.24 (0 normal, 1 warn, 2 critical)

Fast trigger lines (any WARN or worse flags a trigger):

- St. Louis Fed stress index: -0.452 - ok
- Chicago Fed NFCI: -0.422 - ok
- VIX: 24.61 - ok
- HY OAS 3m change (pp): 1.14 - WARN
- SLOOS C&I net tightening, change vs prior quarter (pp): 1.7 - ok
- SLOOS credit card net tightening, change vs prior quarter (pp): -2.7 - ok
- VIX / VIX3M (>1.0 = inverted, acute stress): 0.982 - ok
- MOVE index (rates vol): 92.36 - ok

Triggers hit: HY OAS 3m change (pp) (WARN)

| Block | Role | Score | n |
|---|---|---|---|
| Credit pricing | trigger | 0.29 | 7 |
| Household / consumer debt | fragility | 0.14 | 7 |
| Market leverage | fragility | 0.0 | 1 |
| Funding and liquidity | trigger | 0.0 | 2 |
| Growth and rates | trigger | 0.33 | 3 |
| Valuation, vol, global | mixed | 0.6 | 5 |
| Volatility regime | trigger | 0.0 | 2 |

| Indicator | As of | Value | Read | Status | Pctile (own history) | History from |
|---|---|---|---|---|---|---|
| Credit card delinquency rate, banks (%) | 2026-07-01 | 2.83 | 2.83 | ok | 31.5 | 1991-01-01 |
| Household debt service ratio (%) | 2026-04-01 | 11.111 | 11.111 | ok | 22.1 | 2005-01-01 |
| All-loan delinquency rate, banks (%) | 2026-07-01 | 1.39 | 1.39 | ok | 7.2 | 1985-01-01 |
| Single-family mortgage delinquency, banks (%) | 2026-07-01 | 1.81 | 1.81 | ok | 18.9 | 1991-01-01 |
| SLOOS net % tightening, credit cards | 2026-10-01 | 4.0 | 4.0 | ok | 47.6 | 1996-01-01 |
| SLOOS net % tightening C&I, large/mid firms | 2026-10-01 | 1.7 | 1.7 | ok | 53.1 | 1990-04-01 |
| Fitch subprime auto ABS 60+ delinquency (%) | 2026-07-31 | 6.13 | 6.13 | WARN | 66.7* | 2026-01-31 |
| Moody's Baa minus 10y (%) | 2026-12-14 | 1.62 | 1.62 | ok | 14.4 | 1986-01-02 |
| CCC OAS (%) | 2026-12-14 | 13.74 | 13.74 | WARN | 99.1* | 2023-08-01 |
| HY OAS (%) | 2026-12-14 | 3.85 | 3.85 | ok | 90.7* | 2023-07-24 |
| HY OAS 3m change (pp) | 2026-12-14 | 3.85 | 1.14 | WARN | 90.7* | 2023-07-24 |
| IG OAS (%) | 2026-12-14 | 1.01 | 1.01 | ok | 81.3* | 2023-07-24 |
| SLOOS credit card net tightening, change vs prior quarter (pp) | 2026-10-01 | 4.0 | -2.7 | ok | 47.6 | 1996-01-01 |
| SLOOS C&I net tightening, change vs prior quarter (pp) | 2026-10-01 | 1.7 | 1.7 | ok | 53.1 | 1990-04-01 |
| Chicago Fed NFCI | 2026-12-04 | -0.422 | -0.422 | ok | 47.1 | 1971-01-08 |
| St. Louis Fed stress index | 2026-12-04 | -0.452 | -0.452 | ok | 30.9 | 1993-12-31 |
| 10y-3m spread (pp) | 2026-12-15 | 0.45 | 0.45 | WARN | 21.5 | 1982-01-04 |
| Initial claims 4wk avg, 3m % change | 2026-12-05 | 191750.0 | -7.03 | ok | 1.1 | 1967-01-28 |
| Sahm rule indicator | 2026-11-01 | -0.03 | -0.03 | ok | 33.1 | 1959-12-01 |
| FINRA margin debt y/y (%) | 2026-10-01 | 1.448 | 22.4 | ok | 68.8 | 1998-01-01 |
| Broad USD index 3m % change | 2026-12-11 | 125.16 | 5.877 | WARN | 97.3 | 2006-01-02 |
| EM HY corporate OAS (%) | 2026-12-14 | 4.34 | 4.34 | ok | 89.2* | 2023-12-18 |
| Nonfinancial corp equity / GDP (%) - Buffett-style, percentile only | 2026-07-01 | 254.662 | 254.662 | CRIT | 99.7 | 1947-10-01 |
| USDJPY 3m % change (negative = yen carry unwind) | 2026-12-11 | 161.33 | 4.957 | ok | 71.9 | 1971-01-04 |
| VIX | 2026-12-14 | 24.61 | 24.61 | ok | 81.6 | 1990-01-02 |
| MOVE index (rates vol) | 2026-12-14 | 92.36 | 92.36 | ok | 65.8 | 2016-12-16 |
| VIX3M (info, not scored) | 2026-12-14 | 25.06 | 25.06 | n/a | 76.7 | 2007-12-04 |
| VIX / VIX3M (>1.0 = inverted, acute stress) | 2026-12-14 | 0.982 | 0.982 | ok | 85.8 | 2007-12-04 |

* percentile covers under 10 years of history (HY/IG/CCC/EM HY from 2023, subprime auto file): not a comparison with 2008 or 2020.

_Thresholds are judgment anchors, not backtested. This is a condition read, not a forecast or a timing signal._
