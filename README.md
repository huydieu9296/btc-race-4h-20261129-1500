[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/huydieu9296/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/huydieu9296/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

# Trend-riding BTC scalp bot — btc-race-4h-20261129-1500

A trading bot for the [make.fun bounty](https://make.fun/bounty/btc-race-4h-20261129-1500)
"BTC scalp race on 1-minute bars: race a trading bot live for 4 hours".
It trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars with
$1,000 of paper money — nothing is traded for real.

## Strategy

Three layers, all long-only, all deterministic (bigint arithmetic only; no
randomness, no clock, no network):

1. **Core — momentum trend ride.** When the close is ≥ 40 bps above the
   close 30 bars ago, buy with all cash. Ride the move with a wide 120 bps
   trailing stop, a 100 bps stop-loss vs the entry close, and a 240-bar max
   hold. Short-horizon momentum persists on this data (a +40 bps 30-bar
   rise is followed by +25 bps on average over the next 30 bars), while
   mean-reversion does not work here: dips keep falling.
2. **Filler — $100 micro-scalps while flat.** When the close is below the
   close 10 bars ago, buy exactly the $100 minimum, exit at +15 bps,
   −10 bps, or after 20 bars. Each round trip costs ~15 bps, so these are
   near break-even; their job is trade count — the race needs ≥ 20 filled
   orders in 240 bars, and the core alone trades rarely.
3. **Slices — a profit-taking ladder on a core position.** While holding
   the core, every +12 bps rise above the last slice price sells one $100
   slice (at most 8 out, keeping ≥ $200 in the core), and a slice is bought
   back when price dips 12 bps below the highest slice sale or after 12
   bars. This keeps trade count up during long rally holds, when the
   filler would otherwise starve.

Sizing: the core uses all cash (capped by `caps.max_weight_bps`); the
filler and the slices use exactly the $100 minimum notional, which also
minimises per-trade price impact (a $100 trade moves the pool ~1–2 bps;
a $1,000 trade ~12–16 bps).

## Dev-window grade (local)

`node ../kit/cli/makefun.mjs grade-local --kit ../kit --bot . --driver process`:

- **Net PnL: +2.687 USDC**, 154 trades (65 round trips), win rate 0.18 by
  count — the losers are $100 scalps, the winners are full-size trend
  rides, so the payoff is asymmetric by design
- Max drawdown 1.341%, fees $6.87; at 2x fees net PnL −$4.26
- Status `finished`, guardrails met, two executions reproduce byte for
  byte (deterministic)
- `action_log_sha256`: `29622e3a36253f2e6a84efd50107229262edfa7036ed2dd23f018b1100a07beb`
- `result_sha256`: `9ab0e58b5620ce8b124478b335db702fa70d4c9cf5b363ba70343591cbefa625`

Out-of-sample check: the same code scores **+15.91 USDC (151 trades)** on
the previous 24h race's dev window (`btc-race-24h-20261123-0511`), and
clears 20 trades in 10 of 12 four-hour blocks across the two dev windows.

Dev gate: PnL > 0, ≥ 1 trade, drawdown ≤ 25% — all pass.

## Run it

```sh
node main.ts
```

`main.ts` speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on
stdin/stdout) via the vendored SDK `vendor/makefun-bars.ts`, copied
byte-identical from the kit.

## License

MIT — see `LICENSE`.
