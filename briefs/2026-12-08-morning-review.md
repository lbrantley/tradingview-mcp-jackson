# Scanner Review — 2026-12-08 (morning)

Generated: 2026-12-08T12:00:40.775Z

```
## The clock

It is **06:00 Chicago** — a **normal** hour at 1.10x an average one.
An order placed now rests through **the NY overlap** — about 5h of cover.
Next window: **NY overlap** in 1h.

_Morning pass. The NY overlap is the single best window of the day but it is the only one left before the afternoon goes dead, so this is the adjustment pass: the morning-skewed pairs, and anything that filled overnight._

## Where the energy is

**Running hot:** _nothing unusually active_
**Quiet:** EURNZD 0.90 · EURJPY 0.89 · NZDCHF 0.89 · GBPJPY 0.89 · CHFJPY 0.88 · NZDJPY 0.87

_Volatility persists for about two days, so a hot pair stays hot. It says nothing about direction — this picks the pair, the levels pick the side._

## Account

NAV **$511.70**   unrealised $-586.68   margin available $143.05   1 open

| pair | units | now | P/L | stop | distance | news lean |
|---|---|---|---|---|---|---|
| EURCAD | 17000 | 1.54665 | $-586.68 | **none** | — | 🔴 1 headwind |

**What the system reads on each position**

- **EURCAD** LONG — last WALL LONG 18h ago at 1.54742 — system stop 1.54509, target **1.59564**; 490p to that target from here

## What is coming, and which way it leans

**EURCAD LONG**
- ⚪ 12-09T09:45 CAD — BOC Rate Statement
- 🔴 12-09T09:45 CAD — Overnight Rate  (fc 2.75% vs prev 2.50%)
- ⚪ 12-09T10:30 CAD — BOC Press Conference
- ⚪ 12-09T14:45 CAD — Interest Rate

_Lean is read from forecast vs previous — which way consensus leans, not what will print._

## Order blocks live right now

### Daily

| pair | dir | limit | stop | 1R | spread | away | fills | waited | window | reaches 1R / 2R |
|---|---|---|---|---|---|---|---|---|---|---|
| AUDUSD | LONG | **0.65028** | 0.64297 | 73p $7.31 | 1% | 1.1R | 81% | 261d | 1.44x | 75% / 53% |
| EURNZD | SHORT | **2.05054** | 2.06979 | 192p $10.39 | 3% | 1.9R | 81% | 266d | 1.27x | 75% / 53% |

_6 more live but further out, 2.2R to 7.2R away. They alert on their own when they come within 1R._
_Older blocks run further: 60+ days reaches 2R 58% of the time against 34% for a same-day fill._

### 4-hour

| pair | dir | limit | stop | 1R | spread | away | fills | waited | window | reaches 1R / 2R |
|---|---|---|---|---|---|---|---|---|---|---|
| GBPAUD | LONG | **1.97364** | 1.96857 | 51p $3.34 | 9% | 0.5R | 87% | 0d | 1.34x | 70% / 46% |

_15 more live but further out, 3.2R to 7.4R away. They alert on their own when they come within 1R._
_H4 stops are a third of a daily one, so spread bites three times as hard — a bolded spread figure is most of the edge gone before price moves._

### In reach, drawn

_3 blocks within 2R of the limit. Blocks further out are in the tables above but not worth a picture yet._

**GBPAUD LONG** · 4-hour · 0.49R away · waited 0d

![GBPAUD H4 order block: how it formed, and where price is now](charts/2026-12-08/GBPAUD-H4-2026-12-07.svg)

**AUDUSD LONG** · daily · 1.10R away · waited 261d

![AUDUSD D order block: how it formed, and where price is now](charts/2026-12-08/AUDUSD-D-2025-11-19.svg)

**EURNZD SHORT** · daily · 1.93R away · waited 266d

![EURNZD D order block: how it formed, and where price is now](charts/2026-12-08/EURNZD-D-2025-11-24.svg)

_Left panel is the block forming, right is where price sits now. Legend is in each image._

## Scanner calls, last 1 day

| when | pair | dir | branch | firing | entry | stop | target | outcome |
|---|---|---|---|---|---|---|---|---|
| 12-07T14:00 | CADCHF | SHORT | REV | 7th | 0.59788 | 0.60300 | 0.57217 | open -0.43R |
| 12-07T14:00 | AUDJPY | SHORT | REV | 1st ⚠ | 105.526 | 106.892 | 99.187 | open -0.03R |
| 12-07T18:00 | CADJPY | LONG | REV | 2nd | 112.531 | 111.464 | 116.256 | open +0.09R |
| 12-07T18:00 | AUDNZD | LONG | REV | 1st ⚠ | 1.21919 | 1.21216 | 1.29364 | open -0.18R |
| 12-07T18:00 | GBPUSD | SHORT | REV | 3rd | 1.29976 | 1.30702 | 1.25180 | open +0.11R |
| 12-07T18:00 | EURCAD | LONG | WALL | 1st ⚠ | 1.54916 | 1.54509 | 1.59564 | open -0.60R |
| 12-07T22:00 | AUDNZD | LONG | REV | 6th | 1.21599 | 1.20527 | 1.29364 | open +0.18R |
| 12-07T22:00 | USDJPY | LONG | REV | 2nd | 160.283 | 159.323 | 164.544 | open +0.33R |
| 12-07T22:00 | GBPJPY | SHORT | WALL | 3rd | 208.224 | 209.306 | 200.360 | open -0.35R |
| 12-08T02:00 | NZDCHF | LONG | REV | 8th | 0.46138 | 0.45605 | 0.47913 | open +0.08R |
| 12-08T02:00 | NZDJPY | LONG | REV | 2nd | 86.811 | 85.645 | 89.156 | open -0.11R |
| 12-08T02:00 | EURNZD | SHORT | REV | 9th | 2.01064 | 2.02889 | 1.97663 | open +0.05R |
| 12-08T02:00 | USDCAD | SHORT | REV | 2nd | 1.42612 | 1.43558 | 1.39952 | open +0.01R |
| 12-08T02:00 | EURAUD | SHORT | REV | 5th | 1.65316 | 1.66841 | 1.52860 | open +0.19R |
| 12-08T02:00 | USDJPY | LONG | REV | 3rd | 160.622 | 159.636 | 164.544 | open -0.02R |
| 12-08T02:00 | AUDJPY | LONG | REV | 1st ⚠ | 105.582 | 104.346 | 109.952 | open -0.02R |
| 12-08T06:00 | CADJPY | LONG | REV | 3rd | 112.628 | 111.477 | 116.256 | open +0.00R |
| 12-08T06:00 | GBPCHF | LONG | WALL | 4th | 1.11148 | 1.10582 | 1.12975 | open +0.00R |
| 12-08T06:00 | EURUSD | SHORT | REV | 4th | 1.08471 | 1.09518 | 1.04893 | open +0.00R |
| 12-08T06:00 | EURCAD | SHORT | REV | 1st ⚠ | 1.54670 | 1.55785 | 1.49662 | open +0.00R |
| 12-08T06:00 | GBPNZD | LONG | REV | 2nd | 2.40673 | 2.38667 | 2.43525 | open +0.00R |
| 12-08T06:00 | EURJPY | SHORT | REV | 1st ⚠ | 174.201 | 175.511 | 167.938 | open +0.00R |

## Running tally, last 30 days

11 resolved · 0 target / 11 stopped · **-11.0R** · -1.000R per call · 49 still open

```
