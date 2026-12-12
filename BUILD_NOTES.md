# Build notes — Sharp Liquidity-Momentum Bot

Competition: `u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3`. Sharp variant: stricter momentum filter, larger sizing and tighter stops, sized for a top-8 paid place where only a strong PnL ranks — while still protecting a finish above cash once in profit.

## Protocol (as implemented in `main.py`, from the kit's RULES/competition.yaml/protocol schema/Python SDK docs)

- Transport: newline-delimited JSON. Harness → bot on stdin: one `hello`
  (protocol `agent-fun/replay/v2`, capital 10 SOL, caps: 5 open positions,
  max order 100 bps = 1% of a curve's real SOL reserves per batch, 16 orders
  per batch, latency 2 slots; fees ≈95+30 bps per trade plus 0.000105 SOL tx
  fee per order), then `batch` messages (`seq`, `slot`, `events`, `marks`,
  `fills`, `account`), then `done`.
- Bot → harness on stdout: exactly one reply per batch,
  `{"type":"reply","seq":<batch seq>,"orders":[...]}`, flushed immediately.
  Buy orders carry `quote_lamports`, sells `token_amount`, both as decimal
  strings, plus `client_id` (`o1`, `o2`, …; never `_`-prefixed, which is
  reserved for harness closes) and `max_slippage_bps`.
- Events used: `CreateEvent` (mint age, initial reserves), `TradeEvent`
  (updated virtual/real reserves; flow direction inferred from the change in
  real SOL reserves), `CompleteEvent` (curve done — no more orders).
  `marks` refresh reserves for held coins; `fills` clear pending orders and
  record distinct mints bought; `account` is authoritative for cash/positions.
- Guardrails respected: ≥20 distinct mints (rotation + late small "probe"
  buys if short), max drawdown 50% (position caps + stops keep exposure far
  below this), round-trip minimum buy 0.01 SOL (all buys ≥0.012 SOL).
- Determinism: no clock/environment/randomness; candidate ties broken by mint;
  set iteration never affects order. A per-batch exception guard answers with
  empty orders instead of crashing the replay.

## Strategy and risk rules (original; no baseline/pilot code used)

Entry — all must hold, evaluated only for coins that traded in the batch:
mint age within the window below (not a brand-new mint, not stale); real SOL
reserves inside the liquidity window (enough depth that the 1% order cap
allows a meaningful buy, below near-completion); virtual quote reserves below
the cap (coin has not already multiplied many times from launch); minimum
trade count; real reserves up by the momentum threshold over ~150 slots with
no short-term rollover in the last ~40 slots; majority of trades adding SOL.
Never re-enter a mint already bought. At most 3 new buys per batch, ranked by
momentum score.

Sizing: initial buy = min(98% of the 1% order cap, target below, 25% of free
cash). Because the cap is 1% of real reserves, early positions are small;
scale-ins (≥110–140 slots apart, only while inflow continues and the position
is in profit) build toward the max position cost. Once estimated equity is
comfortably above the 10 SOL start, size scales down (×0.8, then ×0.55) to
protect the above-cash qualification; while flat/down, size stays normal
since a cash-level finish pays nothing.

Exits (checked before entries, every batch, valued at estimated curve payout
net of trade fees): hard stop; liquidity-outflow exit (real reserves down
sharply from their 100-slot peak — dump/rug pattern); trailing stop from the
peak mark once up ≥15%; partial take-profit (sell half, trail the rest);
time stop and hard max hold so slots recycle into fresh momentum; near the
end of the ~54,000-slot window, no new buys after slot-offset 50,500 and
profitable positions are sold to lock gains. Exit slippage tolerance is wider
(12–25%) than entry (9%) so stops actually fill after the 2-slot latency.

| Parameter | This entry | Sister entry |
|---|---|---|
| Initial buy target | 0.45 SOL (capped by 1%-of-real-reserve order cap) | 0.30 SOL |
| Max position cost (scale-ins) | 1.40 SOL | 0.90 SOL |
| Entry real-reserve window | 5–70 SOL | 4–65 SOL |
| Entry momentum (real reserves, ~150 slots) | ≥ +30% | ≥ +20% |
| Hard stop / trailing stop | −16% / 16% from peak | −20% / 20% from peak |
| Liquidity-outflow exit | ≥11% drop from 100-slot peak | ≥14% |
| Partial take-profit | sell half at +55% | sell half at +70% |
| Time stop / hard max hold | 3,300 / 7,200 slots | 4,200 / 9,000 slots |

## Local verification

- `python3 -m py_compile main.py` — passes.
- Synthetic smoke test (own harness, not shipped): hello + create + a coin
  whose real reserves grow 1→7 SOL over 400 slots triggers a buy; after a
  filled position rises then liquidity dumps, the bot sells half at the
  take-profit and then exits fully. Two runs produce byte-identical replies.
  Hello+done-only stream exits cleanly.
- Not run: the kit's local grader / dev-window backtest (per instructions not
  to run kit CLI code), so parameters are reasoned from the harness economics
  (fees, caps, latency), not fitted to the dev window. Main uncertainties:
  exact slot count of the 6h window (late-window rules use slot offsets from
  the first batch and degrade gracefully), and whether `marks` cover all
  held coins every batch (exits also work off trade events alone).
