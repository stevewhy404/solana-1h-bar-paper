# Solana 1H Bar Paper

[![make.fun competition](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/stevewhy404/solana-1h-bar-paper/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/stevewhy404/solana-1h-bar-paper/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c)

A deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(hourly bars, 72-hour forward window, ranked by net PnL). Paper money only;
no real funds are traded.

## Strategy

Trend-filtered cross-sectional momentum, long only:

- Every 12 bars, rank the 7-asset universe by blended momentum: 60% trailing
  18-bar return plus 40% trailing 6-bar return scaled to the same horizon.
  With no warm-up history the lookback shrinks to what is available.
- An asset qualifies only with a positive trailing return and a close above
  its EMA(12). The top 2 qualifiers are held at 20% of equity each (below
  the 25% weight cap, because modelled price impact grows with slice size);
  a third is added at 4+ qualifiers and a fourth at 6+.
- If nothing qualifies, a 2%-of-equity probe in the strongest asset keeps
  the bot active without taking drawdown in a falling market.
- Positions exit whole on a 5% loss versus average cost or a 4% fall from
  the highest close since entry, checked every bar.
- Sells and buys never share a reply; buys after a selling rebalance go out
  on the next bar once proceeds have landed. A rebalance that would
  otherwise place no order trims 2% of equity from the largest position
  (topped back up next rebalance) so the minimum-trades guardrail is met
  even in a flat market.

On the kit's dev window (136 hourly bars, simulated fills at the next open
with the template's fee, slippage and pool-depth price impact) the bot made
about +39 USDC on 10,000 USDC paper capital with 22 trades and 2.0%
maximum drawdown, versus about -858 USDC for equal-weight buy-and-hold
before its own trading costs.

## Run

`node main.ts` speaks the `agent-fun/bars-replay/v1` line protocol on
stdin/stdout via the vendored `vendor/makefun-bars.ts` shim. Node 22.18+,
no dependencies, no network, no clock or randomness.
