# Strategy note — breadth-regime rotation, capitulation rebounds, cash otherwise

## The problem

72 forward hourly bars, 7 Solana assets (FARTCOIN, JITOSOL, POPCAT,
RAY, SOL, WETH, WIF), $10,000 paper, long only, no leverage, 25% max
weight per name, 10 bps fee + 5 bps slippage per side plus pool-depth
impact, orders fill one bar after they are decided. A prize requires
net PnL above the house buy-and-hold baseline, at least 8 trades, and
max drawdown at most 25%.

Buy-and-hold is fully invested from the first scored bar in all seven
names: it wins a smooth broad rally by default and rides every
correlated bleed at full size, diluting any leader with six laggards.
The available edge is making exposure itself a decision — near-full
and concentrated when breadth confirms an advance, cash when it does
not, and dip-buying only where a move has overshot.

## Rules

| Piece | Setting |
|---|---|
| Risk-on regime | ≥6 of 7 up over 12 bars and median 12-bar return ≥ +1% |
| Leader book (risk-on only) | top 4 by 24-bar return, each 24-bar ≥ +2%, 6-bar rising and ≤ +12% → 23% of equity |
| Leader rotation | out of top 5 and 6-bar falling after ≥9-bar hold; cut all leaders if median 12-bar ≤ −1.5% |
| Dip entry (not risk-off) | 8-bar ≤ −4% and last bar > −0.8% → 18% of equity |
| Capitulation entry | 24-bar ≤ −11% and last bar > −1.2% → 22% of equity (15% risk-off) |
| Risk-off | ≤2 of 7 up over 12 bars: no dips, reduced capitulations only |
| Positions | at most 5, each ≤25% cap, targets scaled to cash |
| Exits | −4.5% hard stop; +8% take-profit; trail armed +4%, 1.5% pullback; fade −3%/6 bars (non-leaders); 36-bar time exit |
| Cooldown | 5 bars after a sale, 10 after a stop-out |
| Drawdown brake | sizes halve past −7% equity drawdown, stop past −11% |
| Entry cutoff | no fresh entries from scored bar 63 once the trade minimum is met |
| Trade-minimum guardrails | quiet window: 3% probe round trips (bars 34–51, <6 orders); from bar 52 dip threshold −1.2% / strongest-name buy (<10 orders); from bar 64 profit-bank rotation (<8 orders) |
| Slippage cap | 100 bps past decision close on every order |

All decisions are exact bigint comparisons on raw price units; no
floats, clock, randomness, network, or environment reads, so two
executions on the same bars produce byte-identical action logs.

## Why these choices

- **Breadth, not a single chart, sets exposure.** One name pumping
  while six bleed is not a rally worth full investment; six names up
  with a median gain of 1%+ over 12 hours is. The strict gate keeps
  the leader book out of bear-market bounces, which is where a
  momentum book bought at full size does its worst damage.
- **Concentration is how a rally is beaten, not just joined.** Four
  leaders at 23% is ~92% invested — close to buy-and-hold's exposure
  — but none of it sits in the three weakest names. Rotation needs
  both a rank drop and a falling 6-bar window after a minimum hold,
  so fees are not spent on one noisy hour.
- **Overshoots pay for the round trip.** A −4% eight-hour dip or a
  −11% day that retraces a third of itself covers the ~0.3%
  round-trip cost several times over. The stabilization condition
  (last bar not falling hard) skips fills into a still-accelerating
  fall, where the one-bar latency gap is worst.
- **Cash when breadth is poor** is the main drawdown control: in a
  correlated bleed every "dip" is just the trend. The equity brake
  is the second line, sized to keep the 25% guardrail out of reach.
- **Guardrail trades are bought cheaply.** Failing the 8-trade
  minimum ranks below every entry that meets it, but banking
  full-size positions early to manufacture trades is expensive.
  Probe round trips at 3% of equity cost about $1 per two trades;
  the profit-bank rotation is only the last resort, and no fresh
  position is opened in the final bars once the minimum is met.
- **Known weakness:** a slow, narrow grind upward that never trips
  the breadth gate leaves the bot mostly in cash and behind
  buy-and-hold. That is the accepted cost of refusing bear-market
  bounces; the dip sleeve still participates on pullbacks.
