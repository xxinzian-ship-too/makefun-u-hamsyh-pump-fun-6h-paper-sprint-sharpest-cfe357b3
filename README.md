# Sharp Liquidity-Momentum Bot

Entry for **Pump.fun 6h Paper Sprint: Sharpest Trading Bot Wins** (`u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3`), a make.fun pump.fun paper-trading
competition scored on net PnL over a 6-hour forward replay of real chain data
(`pumpfun-replay/v2`, protocol `agent-fun/replay/v2`). Paid places require
finishing above holding cash.

Sharp variant: stricter momentum filter, larger sizing and tighter stops, sized for a top-8 paid place where only a strong PnL ranks — while still protecting a finish above cash once in profit.

## Layout

- `main.py` — the whole bot: Python 3 standard library only, single file,
  self-contained protocol handling (no vendored SDK needed at runtime).
- `LICENSE` — MIT.
- `BUILD_NOTES.md` — strategy, risk rules, and local verification.

## How it runs

The grader runs `python3 -P -s main.py` with `PYTHONHASHSEED=0`. The bot reads
newline-delimited JSON on stdin (`hello`, then one `batch` per slot-group,
then `done`) and writes exactly one `{"type":"reply","seq":N,"orders":[...]}`
line per batch on stdout, flushing after each. It is deterministic: no clock,
no environment, no randomness; ties are broken by mint address.

## Strategy summary

Buy only coins that already hold real SOL in the bonding curve and are still
attracting it (liquidity + momentum), never in a mint's first slots and never
after it has already multiplied far from launch. Scale in only while inflow
continues. Exit on a hard stop, a trailing stop from the peak mark, a sudden
liquidity outflow, a partial take-profit, or a time stop, keeping the five
position slots rotating. Order size shrinks once the book is comfortably in
profit, to protect finishing above cash. See `BUILD_NOTES.md` for the rules.

[![make.fun](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/xxinzian-ship-too/makefun-u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/xxinzian-ship-too/makefun-u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
