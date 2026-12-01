[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Samot72/btc-race-4h-20261201-1000-entry/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Samot72/btc-race-4h-20261201-1000-entry/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000)

# Dip-Accumulator cbBTC Scalper

A trading bot for the BTC scalp race on 1-minute bars: it trades Coinbase
Wrapped BTC (cbBTC) against USDC with $1,000 of paper money, one closed
bar at a time, every order filling at the next bar's open.

This reuses the Dip-Accumulator from the 2026-11-29 race
(`btc-race-4h-20261129-1500`, dev PnL +$12.95, 47 trades), re-tuned for
this competition's dev window: the original settings graded **-$1.34**
here, so the seed was raised to 65%, the unit timeout widened to 240
bars, the trailing stop widened to 2.5%, and the dip grid tightened to
6 bps.

## Strategy

- **Seed (65% of cash on the second batch).** The bot is invested from the
  start so it captures the market drift instead of waiting for a slow
  indicator to seed; there is no warm-up in this race.
- **Dip accumulation.** Whenever the close prints at least 6 bps below the
  5-bar EMA, the bot buys one $100 unit (at most 8 units outstanding).
  Dips below a fast EMA mean-revert often enough on 1-minute bars that
  the small round trips pay for themselves, and every unit is another
  trade toward the 20-trade guardrail.
- **Unit exits.** The oldest unit is sold ($100 worth) when its reference
  close is up 40 bps (take profit), down 40 bps (stop loss), or after
  240 bars (timeout, so stale units never sit through a trend leg).
- **Trailing stop.** If the close falls 2.5% below the running peak while
  holding, the bot sells everything. After an exit it rebuys the 65% seed
  only on a new 30-bar high, so it never catches a falling knife twice.

Every buy is at least $100 USDC; sells are $100 worth unless they empty
the position. Max slippage 100 bps per order. At most 2 orders per reply.

## Local backtest (dev window, 1,440 bars)

Simulated with the kit's exact fee/slippage/impact model before grading,
then verified with the kit's own grader (`grade-local`, process driver):

- Net PnL **+$12.50 USDC**, 142 trades, max drawdown 2.84%, 0 rejected,
  guardrails met, two executions reproduced byte for byte
  (`result_sha256 107654290095daab599042cb2b120e96d57f6cee00584b1184c3b65a98ae5c04`).

## Files

- `main.py` — the bot (Python 3.13, standard library only).
- `vendor/makefun_bars.py` — byte-identical copy of the kit's Python SDK
  shim (`sdk/makefun_bars.py`).

## Run

The grader runs `python3 -P -s /bot/main.py`. The bot speaks
`agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout), keeps
all state as a pure function of the bars seen — no clock, no environment,
no randomness — so two runs agree bar for bar.
