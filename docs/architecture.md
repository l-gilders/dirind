# Architecture & Project State

## 1. Current Project State

- **Phase:** `Planning & Design` (Phase 0)
- **Implementation Status:** No source code, database schema, backtester, broker integration, or API endpoints have been implemented yet.
- **Repository Contents:** Documentation only (`README.md`, `docs/architecture.md`) and initial Git setup.
- **Immediate Next Milestone:** Finalize stack/data-source choices and define the dual-currency tax-lot ledger schema before starting Phase 1 implementation.

---

## 2. High-Level System Architecture

The system is organized around a single **Dual-Currency Tax-Lot Ledger** that serves as the shared source of truth for both historical simulations (backtesting) and live IBKR execution/tax reporting.

```mermaid
flowchart TD
    subgraph Ingestion["1. Data & Market Feeds"]
        SP500["S&P 500 Constituents & Weights"]
        Prices["Daily Prices & Corporate Actions"]
        FX["ECB Daily EUR/USD FX Rates"]
    end

    subgraph Core["2. Core Domain & Storage"]
        Ledger[("Dual-Currency Tax-Lot Ledger\n(Lots, Fills, Dividends, FX)")]
        TaxEngine["Dual-Country Tax Engine\n(US IRS + DE Anlage KAP)"]
    end

    subgraph Research["3. Research & Simulation"]
        Backtester["Cadence & Tax-Drag Backtester\n(Frequency / Drift / Commission Sweep)"]
        Metrics["Comparison Reports\n(After-Tax CAGR, Tracking Error, Turnover)"]
    end

    subgraph Live["4. Live Execution (IBKR)"]
        Planner["Buy-Sell Rebalance Planner\n(Drift Bands + Wash-Sale Guard)"]
        Broker["IBKR Adapter\n(Dry-Run / Paper / Live via ib_async)"]
        Flex["IBKR Flex Query Sync\n(Settlement & Dividend Reconciliation)"]
    end

    subgraph Reporting["5. Tax Reporting Service"]
        API["Tax Reporting HTTP API"]
        Tables["Auto-Generated Tables\n(CSV / XLSX / HTML / JSON)"]
    end

    SP500 --> Backtester
    Prices --> Backtester
    FX --> Backtester
    Backtester --> TaxEngine
    Backtester --> Metrics

    SP500 --> Planner
    Prices --> Planner
    Ledger --> Planner
    Planner --> Broker
    Broker -.-> Flex
    Flex --> Ledger
    FX --> Ledger

    Ledger --> TaxEngine
    TaxEngine --> API
    API --> Tables
```

---

## 3. Subsystem Breakdown

### 3.1 Data & Market Feed Layer
Provides reproducible, timestamped inputs for both simulation and live runs:
- **Index Constituents & Weights:** Daily S&P 500 constituent lists and target weights (e.g., sourced from ETF holdings feeds or a market data API), archived with snapshot timestamps.
- **Market Data & Corporate Actions:** Daily prices (for drift calculation and backtesting) plus splits, reverse splits, mergers, spin-offs, and ticker changes so cost basis remains continuous.
- **FX Reference Rates:** Official daily ECB EUR/USD rates, required for converting every acquisition, disposal, and dividend event into EUR for German tax accounting.

### 3.2 Dual-Currency Tax-Lot Ledger
Every buy, sell, corporate action, and dividend is tracked at the **individual tax-lot level**:
- **Lot attributes:** `lot_id`, `ticker`, `isin`/`cusip`, `acquired_at`, `quantity` (fixed-precision decimal), `unit_price_usd`, `commission_usd`, `fx_rate_eur_usd`, `cost_basis_usd`, `cost_basis_eur`, `source` (`simulated` vs. `ibkr_flex`).
- **Why dual-currency is foundational:** A single trade can produce different taxable outcomes in the US vs. Germany because:
  - **US (IRS)** calculates gains/losses in **USD** (short-term `<= 1 year` vs. long-term `> 1 year`) and enforces the **30-day wash-sale rule**.
  - **Germany (Finanzamt)** calculates gains/losses in **EUR**, converting both purchase and sale proceeds at each respective date's FX rate (capturing embedded currency gain/loss), mandates **FIFO** per security per account, and segregates equity losses in the **`Aktienverlusttopf`** (stock losses can only offset stock gains, not dividends).

### 3.3 Cadence & Tax-Drag Backtester
Designed to answer the project's core empirical question: *Does frequent buy-sell rebalancing improve index tracking enough to outweigh the heavier realized tax drag and commission costs?*

- **Configurable experiment parameters:**
  - Rebalancing cadence: weekly, bi-weekly, monthly, quarterly, semi-annual, or **drift-band triggered** (trade only when weight deviation exceeds a threshold).
  - Universe coverage: full 500 constituents vs. top `N` holdings vs. minimum trade notional filter.
  - Execution cost model: IBKR Tiered US equity commission structure (including per-order minimums) and configurable slippage/spread.
  - Tax model: US federal short/long-term rates, German Abgeltungsteuer (~26.375%), FIFO lot matching, EUR/USD FX conversion, `Aktienverlusttopf` carry-forward, and US-Germany foreign tax credit interaction.
  - Optional toggle for **Tax-Loss Harvesting (TLH)** with a 30-day wash-sale guard.
- **Output metrics:** Pre-tax vs. after-tax CAGR, tracking error vs. S&P 500 / SPY, annual portfolio turnover, total commissions paid, total US/DE taxes triggered, and net after-tax delta across cadences.

### 3.4 Live Rebalancing & IBKR Execution Engine
- **Order Planner (Pure Logic):** Reads current reconciled positions, cash balance, and target S&P 500 weights to compute a buy-sell order plan respecting drift thresholds, fractional share support, minimum order size, and a **30-day wash-sale guard**.
- **Safety Gate:** Defaults to **dry-run mode**, outputting a full pre-trade summary (orders, estimated commissions, estimated realized gains/losses in USD and EUR) before any broker submission.
- **IBKR Adapter:** Connects to TWS / IB Gateway (planned via `ib_async`) to submit orders in Paper Trading or Live accounts, with rate limiting, market-hours checks, and idempotency keys.
- **Flex Query Reconciliation:** Periodically ingests IBKR Flex Query reports after trade settlement so the tax-lot ledger reflects authoritative broker fills, actual commissions, dividends, and US withholding taxes rather than relying solely on order submission logs.

### 3.5 Tax Reporting Service (Endpoint & Table Generation)
Exposes a dedicated HTTP API backed by the reconciled ledger and tax engine:
- **Planned Endpoints:**
  - `GET /tax/{year}/summary` — High-level US & DE tax summary for the year.
  - `GET /tax/{year}/us/form-8949` — Short-term and long-term realized disposals in USD, including wash-sale adjustments.
  - `GET /tax/{year}/de/anlage-kap` — FIFO-matched realized disposals in EUR with buy/sell FX rates and `Aktienverlusttopf` balance.
  - `GET /tax/{year}/dividends` — Gross dividends and US withholding tax (`Quellensteuer`) in both USD and EUR.
- **Automatic Table Generation:** Each endpoint supports structured export formats (`json`, `csv`, `xlsx`, `html`) so ready-to-review tax tables can be generated on demand or scheduled at year-end.

---

## 4. Key Engineering & Compliance Constraints

1. **PFIC Avoidance:** Restricting v1 to S&P 500 US-domiciled stocks avoids single-stock PFIC exposure. Any future international expansion will require an explicit PFIC eligibility/blocklist layer.
2. **Ground-Truth Reconciliation:** Tax tables must be computed from reconciled broker settlement data (IBKR Flex Queries), never from unverified local order intents.
3. **Deterministic Reproducibility:** Every rebalance decision and backtest run stores its input snapshot (weights, prices, FX rates, parameters) so historical outputs can be audited and reproduced.
4. **High-Precision Arithmetic:** All share quantities, prices, FX rates, and tax amounts must use exact decimal arithmetic (never binary floating-point) to prevent rounding drift in lot accounting.

---

## 5. Proposed Technology Stack (Pending Confirmation)

| Layer | Proposed Choice | Rationale |
| :--- | :--- | :--- |
| Language | Python 3.12+ | Strong quantitative, broker API, and data ecosystem |
| API & Table Export | FastAPI + Pydantic + openpyxl/pandas | Clean typed endpoints with native CSV/XLSX/HTML export |
| Database | SQLite (dev/single-user) → PostgreSQL | Easy local start with clean migration path via SQLAlchemy |
| Backtesting / Analytics | `pandas` or `polars` + `Decimal` in ledger | Fast vectorized sweeps with exact accounting in the ledger |
| Broker Integration | `ib_async` + IBKR Flex Web Service | Mature async IBKR wrapper + automated reconciliation |

---

## 6. Open Questions to Resolve Before Phase 1

1. Confirm preferred tech stack (Python / FastAPI / SQLite vs. alternatives).
2. Decide whether the Phase 2 backtester should evaluate pure rebalancing only or also compare Tax-Loss Harvesting (TLH).
3. Define representative portfolio size(s) and contribution schedules for the cadence/commission sensitivity tests.
4. Select the historical S&P 500 constituent & price data source for backtesting.
