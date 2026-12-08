# The Daily Solana Research Formula

**One-line version (what `main.py` writes to `entry.txt`, 512 chars):**

> 05:55 UTC SOL loop. 1) Ingest Birdeye price, Solscan txns, Jupiter quotes,
> DefiLlama TVL, Santiment sentiment (5m timeout, 3 retries). 2) Score 0-100:
> momentum 30, volume 25, on-chain 25, sentiment 20. 3) GLM-5.3 drafts the brief;
> numbers rule: act >=70 (1% NAV), alert >=85: Telegram P1, Discord P2.
> 4) Suppress repeats 6h; one digest 18:00 UTC. 5) Any source stale >15m or
> missing: DATA BLIND - halt, page on-call, no trades. Quiet Sunday: same loop,
> alerts need 2-of-4 signals. Cost <=$0.40/day, cached reads.

## 1. When it runs

- **05:55 UTC daily**, one pass, in fixed order. The loop is the same every day;
  only the inputs change. No intraday re-runs: a second pass the same day is a
  new digest, never a new decision.
- **One digest at 18:00 UTC** even on quiet days, so silence is reported, not
  assumed.

## 2. What it reads (named sources, fixed fields)

| # | Source | Fields read | Why it is there |
|---|--------|-------------|-----------------|
| 1 | **Birdeye** | SOL price, 24h change, 24h volume, volume vs 30d median | Price + momentum + volume |
| 2 | **Solscan** | txns/24h, active wallets/24h, both vs 30d median | Real on-chain activity, not price alone |
| 3 | **Jupiter** | SOL/USDC quote, slippage (bps) | Whether the quoted move is actually tradable |
| 4 | **DefiLlama** | SOL TVL, 7d TVL change | Capital staying or leaving the chain |
| 5 | **Santiment** | weighted sentiment (-1..+1), social volume vs 30d median | Crowd positioning vs the tape |

Each source gets a **5-minute timeout and 3 retries**. Reads are cached per
day; the whole loop costs **<= $0.40/day** (cached reads + one model call for
the brief draft).

## 3. The score (0-100, fixed weights and bands)

| Family | Weight | Subscore rule |
|--------|--------|---------------|
| Momentum | 30 | `clamp(50 + 10 x 24h % change)` |
| Volume | 25 | vs-30d-median ratio: >=1.50 -> 90; 1.20-1.50 -> 75; 1.00-1.20 -> 60; 0.90-1.00 -> 45; <0.90 -> 25 |
| On-chain | 25 | same bands on the mean of txn ratio and wallet ratio |
| Sentiment | 20 | `(weighted sentiment + 1) x 50` |

Score = weighted sum, rounded to an integer. No discretionary override: the
model drafts the brief, the numbers make the decision.

## 4. Thresholds — what separates noise from action

| Score | Decision |
|-------|----------|
| < 70 | **WATCH** — no action, no alert; digest only |
| >= 70 | **ACT** — publish an action note, sized at 1% of NAV |
| >= 85 | **ALERT** — P1 Telegram + P2 Discord, same note attached |

A score of 70-84 that never reaches 85 is a normal active day, not a missed
alert: the gap between ACT and ALERT is the noise filter.

## 5. Alerting — raised, routed, never repeated

- **Raised:** only on ALERT (>= 85). One alert per decision, with the score,
  the four subscores, and the single strongest signal attached.
- **Routed:** P1 -> Telegram (on-call phone), P2 -> Discord (#sol-desk).
  A WATCH or ACT day routes nothing.
- **Suppressed:** the same alert kind inside a **6-hour window** is dropped
  and noted in the log; the 18:00 UTC digest carries it instead. A repeat is
  never re-paged.
- **Quiet Sunday rule:** when the volume ratio is below 0.70, the day counts
  as quiet and an ALERT additionally needs **2-of-4 signal families >= 60**.
  A quiet day with one hot family and three cold ones stays WATCH/ACT.

## 6. Failing safely and loudly

- **Any source stale > 15 minutes or missing -> DATA BLIND.** The program
  prints `DATA BLIND`, exits non-zero, writes no brief and no action, and the
  on-call is paged. It never acts on partial data.
- **A source that times out after 3 retries** is treated as missing: same
  DATA BLIND path, not a silent zero.
- **Rate limits:** back off, retry the 3 times, then DATA BLIND. The loop never
  hammers a source to catch up.
- **A violent day** (score >= 85 with all four families hot) still goes through
  the same steps in the same order — the formula has no fast path that skips
  the freshness check.

## 7. What the program does

`main.py` (stdlib only, no network, no wall-clock time, no randomness) runs
the loop over the bundled snapshot in `data/`, writes `entry.txt` (the formula
above), `action_log.json` (the deterministic action log), and `daily_brief.md`.
Two runs on the same snapshot produce byte-identical outputs.

Sample run (bundled snapshot, 2026-12-08 05:55 UTC): SOL $142.30 (+3.2%),
volume 1.24x median, 5.8M txns/day, Jupiter slippage 8 bps, TVL $9.4B
(+1.1% 7d), sentiment +0.42 -> subscores 82 / 75 / 60 / 71 -> **score 73,
decision ACT** (publish action note, 1% NAV; no alert, 73 < 85).
