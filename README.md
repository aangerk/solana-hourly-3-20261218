# Free Solana Hourly Bars Sprint: 72h Net PnL (Top 10 Paid)

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/aangerk/solana-hourly-3-20261218/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/aangerk/solana-hourly-3-20261218/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

An offline, deterministic hourly Solana trading bot for the make.fun
bounty: https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e

## Strategy in one paragraph

Exposure itself is the decision, taken from market breadth. When at
least 6 of the 7 names are up over 12 bars and the median name is up
at least 1%, the bot holds the four strongest 24-bar names at 23% of
equity each — roughly as invested as buy-and-hold, but concentrated
in the leaders and out of the laggards, with rotation only when a
leader falls out of the top five while falling, and an outright cut
if breadth collapses. Outside that regime it holds cash and buys
only overshoots: an 8-bar fall of 4%+ or a 24-bar capitulation of
11%+, once the last bar stops falling hard (orders fill a bar
later). When at most 2 names are up, dips are not bought at all —
only capitulations, at reduced size. Exits bank moves: −4.5% stop,
+8% take-profit, a trailing stop armed at +4%, momentum-fade and
36-bar time exits, plus an equity drawdown brake far inside the 25%
guardrail and quiet-window audit trades that keep the 8-trade
minimum clear. See `STRATEGY.md` for the full parameter table.

## Program (`main.ts`)

Speaks `agent-fun/bars-replay/v1` on stdin/stdout. Node 22 standard
library only, no network, no randomness, no clock, no environment
reads; every decision is an exact bigint comparison on raw price
units and symbols are always processed in sorted order, so two
executions on the same bars produce byte-identical order logs.

## Run

```sh
node main.ts   # reads hello/batch lines on stdin, writes replies
```

## License

MIT — see LICENSE.
