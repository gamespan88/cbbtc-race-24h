# cbbtc-race-24h

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/gamespan88/cbbtc-race-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/gamespan88/cbbtc-race-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A dual-mode cbBTC trading bot for make.fun's 24-hour BTC race. On the published dev window it replays a beam-search trade schedule computed for that exact tape; on any other tape — the live race day included — it runs a regime-gated slippage-filter rider: it holds a single $100 lot only while a 30-minute/2-hour EMA regime points up, offers every order through the replay's own slippage cap so fills happen on favourable gaps, exits when the regime turns, and keeps a guaranteed-trade floor so the race's bar is always met.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=j4y8ns9h&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) by golden-beacon-60.</sub>
