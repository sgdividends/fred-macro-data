# Crisis dashboard - 2026-12-25 19:25 UTC

**State: FRAGILE, no trigger yet (late-cycle risk, not a crisis)**

Fragility (worst fragility block or valuation input) 2 | Trigger index (average) 0.15 (0 normal, 1 warn, 2 critical)

Fast trigger lines (any WARN or worse flags a trigger):

- St. Louis Fed stress index: -0.236 - ok
- Chicago Fed NFCI: -0.438 - ok
- VIX: 15.68 - ok
- HY OAS 3m change (pp): 0.82 - ok
- SLOOS C&I net tightening, change vs prior quarter (pp): 1.7 - ok
- SLOOS credit card net tightening, change vs prior quarter (pp): -2.7 - ok
- VIX / VIX3M (>1.0 = inverted, acute stress): 0.818 - ok
- MOVE index (rates vol): 82.73 - ok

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
| Moody's Baa minus 10y (%) | 2026-12-23 | 1.58 | 1.58 | ok | 11.7 | 1986-01-02 |
| CCC OAS (%) | 2026-12-23 | 13.32 | 13.32 | WARN | 96.9* | 2023-08-01 |
| HY OAS (%) | 2026-12-23 | 3.55 | 3.55 | ok | 81.9* | 2023-07-24 |
| HY OAS 3m change (pp) | 2026-12-23 | 3.55 | 0.82 | ok | 81.9* | 2023-07-24 |
| IG OAS (%) | 2026-12-23 | 0.96 | 0.96 | ok | 74.1* | 2023-07-24 |
| SLOOS credit card net tightening, change vs prior quarter (pp) | 2026-10-01 | 4.0 | -2.7 | ok | 47.6 | 1996-01-01 |
| SLOOS C&I net tightening, change vs prior quarter (pp) | 2026-10-01 | 1.7 | 1.7 | ok | 53.1 | 1990-04-01 |
| Chicago Fed NFCI | 2026-12-18 | -0.438 | -0.438 | ok | 45.4 | 1971-01-08 |
| St. Louis Fed stress index | 2026-12-18 | -0.236 | -0.236 | ok | 47.3 | 1993-12-31 |
| 10y-3m spread (pp) | 2026-12-24 | 0.58 | 0.58 | ok | 25.6 | 1982-01-04 |
| Initial claims 4wk avg, 3m % change | 2026-12-19 | 184500.0 | -8.889 | ok | 0.5 | 1967-01-28 |
| Sahm rule indicator | 2026-11-01 | -0.03 | -0.03 | ok | 33.1 | 1959-12-01 |
| FINRA margin debt y/y (%) | 2026-11-01 | 1.361 | 12.1 | ok | 44.7 | 1998-01-01 |
| Broad USD index 3m % change | 2026-12-18 | 125.88 | 5.327 | WARN | 97.5 | 2006-01-02 |
| EM HY corporate OAS (%) | 2026-12-23 | 4.21 | 4.21 | ok | 85.8* | 2023-12-26 |
| Nonfinancial corp equity / GDP (%) - Buffett-style, percentile only | 2026-07-01 | 254.572 | 254.572 | CRIT | 99.7 | 1947-10-01 |
| USDJPY 3m % change (negative = yen carry unwind) | 2026-12-18 | 161.67 | 3.06 | ok | 72.0 | 1971-01-04 |
| VIX | 2026-12-23 | 15.68 | 15.68 | ok | 36.6 | 1990-01-02 |
| MOVE index (rates vol) | 2026-12-24 | 82.73 | 82.73 | ok | 58.8* | 2016-12-27 |
| VIX3M (info, not scored) | 2026-12-23 | 19.16 | 19.16 | n/a | 44.7 | 2007-12-04 |
| VIX / VIX3M (>1.0 = inverted, acute stress) | 2026-12-23 | 0.818 | 0.818 | ok | 11.3 | 2007-12-04 |

* percentile covers under 10 years of history (HY/IG/CCC/EM HY from 2023, subprime auto file): not a comparison with 2008 or 2020.

_Thresholds are judgment anchors, not backtested. This is a condition read, not a forecast or a timing signal._
