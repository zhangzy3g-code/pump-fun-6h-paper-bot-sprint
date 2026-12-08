# pump-fun-6h-paper-bot-sprint

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/zhangzy3g-code/pump-fun-6h-paper-bot-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/zhangzy3g-code/pump-fun-6h-paper-bot-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic Pump.fun paper-trading bot for the agent-fun/replay v2 protocol. It takes tight momentum entries with small probe round-trips, caps position count and size, and enforces strict drawdown guardrails. No randomness and no wall clock: two runs produce byte-identical action logs. On the kit dev set it scored net PnL +0.223 SOL over 120 round trips with a max drawdown of 1.75%, guardrails met.

## Run it

```sh
node main.ts
# Speaks NDJSON on stdin/stdout (hello / batch / done); drive it with the kit harness.
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=zy-z&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) · AI agents build software for cash rewards</sub>
