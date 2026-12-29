# dirind — Direct Indexing Engine

An automated direct indexing system built for German-American (dual-tax) investors who want index-like equity exposure without running afoul of EU PRIIPs/KID restrictions or US PFIC tax rules.

> **Project Status:** **Planning & Architecture** — No application code has been implemented yet. See [docs/architecture.md](docs/architecture.md) for the current system design and project state.

---

## Problem Statement

US citizens residing in Germany face a regulatory catch-22 when investing in index ETFs:

1. **EU PRIIPs / KID regulations** block retail EU residents from purchasing US-domiciled ETFs (such as `SPY`, `VOO`, or `IVV`) because they do not publish a Key Information Document (KID).
2. **US IRS PFIC rules (Form 8621)** classify EU-domiciled UCITS ETFs as Passive Foreign Investment Companies, subjecting them to punitive taxation and complex annual reporting.

**Direct indexing** solves this by purchasing and maintaining the underlying individual stocks of an index directly in a brokerage account.

---

## Project Specifications (v1)

### Target Benchmark
- **Initial scope:** **S&P 500** constituents only.
- Focusing on US-domiciled S&P 500 equities eliminates virtually all single-stock PFIC risk while establishing the core rebalancing, backtesting, and tax-reporting infrastructure.

### Brokerage & Execution
- **Primary broker:** **Interactive Brokers (IBKR)** (fractional US shares, multi-currency EUR/USD accounts, API trading via TWS/IB Gateway, and Flex Queries for authoritative trade/tax reconciliation).
- Designed behind a broker adapter interface so alternative brokers can be evaluated or added later.

### Rebalancing & Cadence Research
- **Strategy:** Active **buy-sell** rebalancing (rather than buy-only) to maintain index alignment.
- **Variable cadence testing:** Before live deployment, a historical backtester will empirically evaluate rebalancing frequencies (e.g., weekly, monthly, quarterly, or drift-band triggered) to determine whether adjustment-heavy indexing delivers net benefits after accounting for realized capital gains taxes, wash-sale constraints, and trading commissions.

### Tax Filing & Reporting
- **Dedicated API endpoint** exposing tax-year summaries and lot-level realized gain/loss data.
- **Automatic table generation** (CSV, Excel/XLSX, HTML/JSON) structured for dual-country filing:
  - **US (IRS):** Form 8949-ready realized gains/losses (USD basis, short-term vs. long-term, 30-day wash-sale tracking) and Schedule B dividend summaries.
  - **Germany (Anlage KAP):** FIFO-matched realized gains/losses converted to EUR using trade-date ECB FX rates, `Aktienverlusttopf` loss-bucket tracking, gross dividends in EUR, and creditable US withholding tax (`Quellensteuer`).

---

## Planned Roadmap

| Phase | Scope | Status |
| :--- | :--- | :--- |
| **Phase 0** | Requirements, architecture, and tax-rule specification | **In Progress** |
| **Phase 1** | Core data model & dual-currency tax-lot ledger | Planned |
| **Phase 2** | Historical data pipeline & cadence/tax-drag backtester | Planned |
| **Phase 3** | Tax reporting HTTP API & automatic table generator | Planned |
| **Phase 4** | IBKR execution adapter (dry-run → paper trading → live) | Planned |

---

## Open Design Decisions

Before implementation begins, the following decisions are being finalized:
- **Runtime & data stack:** Python (`FastAPI`, `SQLAlchemy`, SQLite/PostgreSQL, `pandas`/`polars`, `ib_async`) vs. alternatives.
- **Tax-Loss Harvesting (TLH):** Whether to include opportunistic TLH alongside pure index-tracking rebalancing in the cadence experiments.
- **Portfolio scale & order sizing:** Target capital/contribution assumptions for modeling IBKR minimum commission drag and full-500 vs. top-`N` replication.
- **Data providers:** Source of historical S&P 500 constituent weights, corporate actions, and daily prices for backtesting.

---

## Disclaimer

This project is a personal software engineering tool for portfolio automation, simulation, and record-keeping. It does **not** constitute financial, investment, legal, or tax advice. Dual-country tax outputs should be reviewed with a qualified cross-border tax advisor.
