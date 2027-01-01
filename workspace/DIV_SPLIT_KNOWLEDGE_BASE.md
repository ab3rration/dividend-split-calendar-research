# DIVIDEND, SPLIT & FILING-CALENDAR ANOMALIES KNOWLEDGE BASE

All autonomous agents (`scout`, `quant`, `auditor`) MUST follow these domain rules and anti-leakage guardrails.

---

## 1. TARGET RESEARCH DOMAIN

Explore **only** corporate calendar & filing-delay anomalies using `yfinance` (`auto_adjust=False, actions=True` for exact dividends/splits) + SEC EDGAR (`efts.sec.gov` / `data.sec.gov`):
1. **Ex-Dividend Capture / Post-Ex-Date Mean-Reversion:** Pre-ex-date run-up (`T_ex - 5` -> `T_ex - 1 Close`, strictly avoiding dividend tax drag) or post-ex-date oversold bounce (`T_ex Open -> T_ex + 3/5 Close`) on liquid dividend-paying stocks/ETFs.
2. **Special Cash Dividend & Dividend-Initiation / Hike Drift:** `8-K` / `yfinance` special-dividend or `>= +20%` dividend-hike announcements (`T+1 Open -> T+10/20 Close`).
3. **Large/Mid-Cap Forward Stock Split Drift (`>= $5B` mcap):** Forward split (`2-for-1` to `10-for-1`) announcement-to-effective or post-split drift (strictly excluding micro-cap reverse splits!).
4. **`Form NT` (`NT 10-Q` / `NT 10-K`) Filing-Delay Overreaction / Recovery:** Post-`NT` filing oversold bounce or short-horizon recovery on solvent (`Price > $5`, `ADV > $10M`) issuers.

---

## 2. EXPLICIT EXCLUSIONS (DO NOT TEST)

- **Pre-earnings / Post-earnings Item 2.02 drift:** Excluded (Repos #1 & #5).
- **Large-cap `Form 4` / `SC 13D` / `8-K 5.02`:** Excluded (Repo #2).
- **Micro-cap reverse splits / `8-K` 1-share round-ups / `SC TO-I` / `SC 13E-3`:** Excluded (Repo #3 & `scanner_live_80.py`).

---

## 3. CRITICAL ANTI-LEAKAGE & EXECUTION RULES

1. **Zero Look-Ahead:** All entries MUST occur strictly AFTER announcement/filing `acceptanceDateTime` (`T+1 Open` or later). For ex-dividend trades, use `auto_adjust=False, actions=True` and account properly for the ex-date drop!
2. **ZERO Synthetic Data (HARD KILL):** NEVER use `np.random`, `random.*`, `hashlib.*`, or dummy dates.
3. **Slippage & Cash Account Realism:** `15 bps` RT for large/mega-cap (`ADV > $20M`), `30 bps` RT for mid-cap. Simulate `< $2,000` long-only Fidelity cash account ($0 commissions, T+1 settled cash, `$250–$500` per position).
4. **Hard Out-of-Sample (2025–2026) Kill Gates:** `OOS Events >= 60`, `OOS Net PF >= 1.25`, `OOS Net Expectancy > 0`, `t-stat >= 2.0`, beats matched non-event calendar control by `>= +0.25%` per trade.
