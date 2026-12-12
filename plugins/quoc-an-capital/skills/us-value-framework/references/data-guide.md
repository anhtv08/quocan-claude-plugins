# Quoc An Capital MCP — data guide

## Tools
**Fundamentals & valuation**
- `get_financial_statements` — income, balance sheet, cash flow (annual / quarterly / ttm)
- `get_valuation_snapshot` — live price, market cap, EV, P/E, P/B, P/S, EV/EBITDA, EV/EBIT, FCF yield, dividend yield, payout
- `get_valuation_ratios_by_year` — split-adjusted ratios per fiscal year plus LTM (use for history)
- `get_valuation_history` — daily series, last couple of months only
- `evaluate_custom_formula`, `create_custom_metric`, `compare_custom_metric_peers`, `list_screenable_metrics`, `screen_companies` (some may require a higher tier)

**Filings & management**
- `list_filings` / `get_filing` — 10-K, 10-Q, 8-K, DEF 14A, 20-F, Form 4, with sec.gov links (list/filter only, no full-text search)
- `list_earnings_transcripts` / `get_earnings_transcript`
- `list_investor_letters` / `get_investor_letter` — curated investor-letter library
- `get_insider_activity` — Form 4 open-market activity

**Super-investors (13F)**
- `list_super_investors` / `get_super_investor` / `get_super_investor_holdings` / `get_super_investor_changes`
- `find_holding_owners` — which super-investors hold a security (CUSIP or issuer name)

**Quoc An Capital research**
- `list_model_portfolios` / `get_model_portfolio` — model_id 1 = Quoc An Capital Long Term Fund
- `list_research_posts` / `get_research_post` — published Quoc An theses

**User workspace (writes only when the user asks)**
- `list_my_notes` / `get_my_note` / `set_my_note` — per-ticker notes (`set_my_note` replaces the whole note)
- `list_journal_entries` / `get_journal_entry` / `add_journal_entry` / `update_journal_entry` / `delete_journal_entry`
- `list_watchlists` / `get_watchlist` / `create_watchlist` / `add_watchlist_company` / `remove_watchlist_company`

Coverage: top ~500 US public companies, by ticker only (no name search).

## Data quirks
- Values are **raw USD** (not millions); columns are **newest first**; ratios are decimals.
- `fcf` = `cfo − capex`, **not SBC-adjusted**. Owner earnings = FCF − SBC (show both). For heavy-investment years also show maintenance owner earnings ≈ CFO − D&A − SBC (estimate).
- `net_debt` = debt − `cash_and_equivalents` and **ignores short-term investments**. Recompute net cash = cash + short-term investments − short- and long-term debt. Mention leases if material.
- `roic` is a derived figure: check one-off years (tax-reform charges, impairments, acquisitions) and normalise; one year never drives a pass/fail.
- `get_valuation_ratios_by_year` multiples are at **fiscal-year-end price** on trailing earnings — use for own-history median/min/max.
- Omitted fields mean the data doesn't exist (e.g. no dividend), not zero.
- Fiscal years differ (e.g. MSFT ends June) — say which FY.
- Banks/insurers use different templates; rows like `gross_margin` may be meaningless — use the sector add-ons.
