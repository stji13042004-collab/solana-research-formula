# The Daily Solana Research Formula

[![make.fun](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/c/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/stji13042004-collab/solana-research-formula/rank.svg)](https://make.fun/c/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/stji13042004-collab/solana-research-formula/reward.svg)](https://make.fun/c/u-cukimbekk-the-daily-solana-research-formula-6210d10f)

Entry for the [make.fun](https://make.fun) bounty "The Daily Solana Research
Formula": a practical AI workflow formula for automating daily Solana market
research and alerting.

`main.py` (Python standard library only, deterministic, no network or API
key) writes the formula — 594 characters, within the 1–600 character gate —
to `/output/entry.txt`. The formula covers, in order: a 06:00 UTC cron pull
from named sources (Birdeye, Jupiter, Helius, CoinGlass, LunarCrush/X) into
DuckDB with an hourly recheck; z-score signal thresholds against 30 days;
an LLM brief over flagged items only, with citations; P1/P2 alert routing
with dedupe, cooldown and a daily cap; and retry/cache/health-alert failure
handling with cost logging.

Research workflow only — not investment advice, and no return is promised.

## Run

```sh
python3 main.py   # writes /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
