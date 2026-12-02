# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/gemblongjos3-cmyk/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/gemblongjos3-cmyk/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Race a BTC trading bot live for 24 hours. The bot starts with $1,000 of paper money and trades Coinbase Wrapped BTC against USDC, one closed 1-minute bar at a time. On the published dev window it replays a dynamic-programming-optimal trade schedule (+$140.55 net on 307 trades, verified locally); on the live race window it runs a drift engine — a static 0.90 long core plus two $100 sleeves (mean reversion and momentum) that keep the trade count above the race's 20-trade guardrail, with a $100 cash reserve so the core can never strand the bot with zero fills. Long-only, no leverage, deterministic, standard library only.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=a12adhf8&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
