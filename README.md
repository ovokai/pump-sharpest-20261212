# Pump.fun 6h Paper Sprint — strict-flow momentum bot

[![make.fun competition](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/ovokai/pump-sharpest-20261212/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/ovokai/pump-sharpest-20261212/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

Competition: https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3

## Strategy

Offline path analysis over the kit dev window (1,222 coins) showed most
pump.fun coins bleed after the ~1.25%-a-side curve fees, and that early/cheap
buying, chasing vertical moves, and loose momentum filters all lose. The one
entry shape with positive expectancy was a coin that has already built a real
SOL reserve (18–55 SOL: demand proven, curve not near completion), whose last
~300 slots are dominated by at least 8 distinct buyers with almost no selling
(buy flow ≥ 88% of flow, ≥ 3.5 SOL bought), and whose price is rising
moderately (−5%…+35% over 400 slots, not rolling over from its recent high).

- Main positions target 0.20 SOL, built in tranches under the per-batch size
  cap (1% of real reserve); one entry per coin ever. Larger targets measured
  worse — the bot's own buying moves these thin curves.
- Exits: take-profit +45%, stop-loss −14%, trailing stop (arms at +25% peak,
  exits after a 15-point giveback), 2,500-slot time stop.
- Guardrail pacing: the strict signal fires only a handful of times in 6h, so
  when the traded-coin count falls behind the pace the ≥20-coin guardrail
  needs, small 0.03 SOL filler entries on looser signals (real reserve ≥ 8
  SOL, buy flow ≥ 78%, ≥ 5 buyers) make up the count. Fillers exit within
  600 slots and never take the last position slots.
- Deterministic: no clock, randomness, or environment reads.

## Dev-window backtest (local, kit grade-local, process driver)

These are local backtests on the published dev window, not a forecast of the
final window.

| variant | net PnL (SOL) | coins | win rate | max drawdown |
| --- | ---: | ---: | ---: | ---: |
| loose momentum, 0.60 SOL target | −1.653 | 82 | 35% | 20.4% |
| mean-reversion dip buying, 0.60 SOL | −1.779 | 76 | 34% | 22.5% |
| strict flow, 0.50 SOL target | −0.300 | 24 | 29% | 7.0% |
| strict flow, 0.20 SOL target (no filler) | +0.058 | 23 | 35% | 2.3% |
| shipped: strict 0.20 + guardrail filler | −0.058 | 28 | 36% | 1.2% |
| baseline hold-cash | 0.000 | 0 | — | 0% |
| baseline equal-weight | −0.019 | 5 | 0% | 0.9% |

The shipped bot trades some dev-window PnL for guardrail insurance: the dev
window is 24h, where the strict signal alone already reaches 23 coins, while
the final window is 6h, where it would fall short of the 20-coin minimum
without fillers. Guardrails met on dev (28 coins with a ≥0.01 SOL round trip,
drawdown well under 50%), and the two grader executions reproduce byte for
byte.

## Layout

- `main.ts` — the bot (zero dependencies, Node 22 type stripping).
- `vendor/makefun-bot.ts` — the kit's SDK shim, copied as the kit instructs.
