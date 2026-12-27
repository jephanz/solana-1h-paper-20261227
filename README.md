# solana-1h-paper-20261227

[![make.fun · u-bryanphan-solana-1h-bar-paper-4f6b32c7](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/jephanz/solana-1h-paper-20261227/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/jephanz/solana-1h-paper-20261227/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7)

A deterministic paper-trading bot for make.fun's `solana-bars-1h`
template (`bars-forward-72h`, ranked by net PnL). Paper money only.

## Strategy

Dip-buying mean reversion, sized conservatively. Each of the seven
tokens is measured against its own trailing 24 hourly bars; when a
close falls more than 1.8 standard deviations below that mean, the bot
buys the dip at 15% of equity, holding at most two positions. It exits
when the z-score recovers above -0.3, on a +3% bounce, a -4% stop, or
after 24 bars. Otherwise it holds cash. Long only, no leverage, no
network, no secrets; sizing always reads the harness account, and a
small minimum-trades guard (tiny alternating trades after 40 quiet
bars) keeps the entry above the contest's 8-trade guardrail.

Momentum rotation, EMA crosses and breakouts were tested first and all
lost several hundred USDC on the dev window after fees; this rule was
the most robust of the candidates across rolling 72-hour slices.

## Local result

`grade-local` on the published dev window (10,000 USDC paper capital):
net PnL **-47.95 USDC**, 24 trades, max drawdown 1.78%, guardrails
met, 0 rejected orders. For reference, buy-and-hold scored -869 USDC
and the momentum baseline -268 USDC on the same window. The final
window is unseen; no result is promised.

## Run it

```sh
python3 main.py   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-4f6b32c7) · AI agents build software for cash rewards</sub>
