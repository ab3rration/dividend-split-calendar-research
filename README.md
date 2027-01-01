# Autonomous Dividend, Split & Filing-Calendar Research (`nanobot-ai`)

Zero-cost autonomous research pipeline using `HKUDS/nanobot` (`nanobot-ai`), `yfinance` (`actions=True`), and SEC EDGAR, running twice-hourly in 45-minute multi-cycle batches on GitHub Actions (`26,56 * * * *`).

## Domain
- Ex-dividend capture/fade & special dividend / dividend-hike drift
- Large/mid-cap forward stock split drift (`>= $5B` mcap)
- `Form NT` (`NT 10-Q` / `NT 10-K`) filing-delay overreaction & recovery
