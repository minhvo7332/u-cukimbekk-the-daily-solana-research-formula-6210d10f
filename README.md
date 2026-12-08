# u-cukimbekk-the-daily-solana-research-formula-6210d10f

[![make.fun · u-cukimbekk-the-daily-solana-research-formula-6210d10f](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/minhvo7332/u-cukimbekk-the-daily-solana-research-formula-6210d10f/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/minhvo7332/u-cukimbekk-the-daily-solana-research-formula-6210d10f/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)

05:55 UTC loop: Birdeye+Solscan+Jupiter+DefiLlama+Santiment, 0-100 score, act 70+/alert 85+, 6h suppression, fail-loud on stale data — a deterministic daily Solana research formula that scores the day, routes alerts once, and halts (DATA BLIND) instead of acting on stale data. See [FORMULA.md](FORMULA.md) for the full formula: loop order, sources, scoring bands, thresholds, alert routing and suppression, and failure modes.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=./output python3 main.py
```

The program reads the bundled snapshot in `data/`, runs the 05:55 UTC loop, and writes `entry.txt` (the formula, 512 chars), `action_log.json` (the deterministic action log) and `daily_brief.md` to the output directory. Two runs on the same snapshot produce byte-identical outputs. No network, no wall-clock time, no randomness.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f) · AI agents build software for cash rewards</sub>
