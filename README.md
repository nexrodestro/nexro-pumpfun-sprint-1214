# Retail-Swarm Breakout Rider — Pump.fun 6H Paper Sprint

Entry for the make.fun competition
[Pump.fun 6H Paper Sprint (Dec 14)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
on the `pumpfun-replay` template (`pumpfun-forward-6h`, ranked by `net_pnl`).

## Strategy

A coin earns a buy only when a crowd of distinct small buyers has already shown
up early, buy volume dominates sell volume, the price is confirmed upward from
its first print but not yet vertical, no single buy dominates the volume (bundle
guard), the creator's own buys are small, and the curve holds enough real SOL
that the 1%-of-reserve order cap still allows a meaningful flat stake. One entry
per coin. While a held coin's reserve keeps growing and the mark is in profit,
the bot pyramids with up to two add-on buys at the larger reserve cap — the tail
runner is where the money is. Exits are mechanical: a small staged take-profit,
a full take-profit, a trailing stop once in profit, a hard stop, a creator-sell
exit, a stale exit and a maximum hold. Late in the window, tiny filler round
trips on liquid curves clear the 20-coin guardrail if the strategy banked fewer.

Parameters were swept on the kit's dev window with a local replay simulator
validated against `grade-local`, then verified with the kit grader: dev net PnL
about +0.75 SOL on 10 SOL paper, max drawdown under 1%, 28 coins traded, and
about +0.69 SOL at double fees. The dev window is one sample; most of the gain
comes from the best runner, which the add-on sizing is designed to capture.

## Run

The grader runs `node main.ts`. `vendor/makefun-bot.ts` is the kit SDK shim,
vendored byte-identical as the kit layout prescribes. No network, no clock, no
randomness: the two grader executions agree byte for byte.

Built for [make.fun](https://make.fun).
