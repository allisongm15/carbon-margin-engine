# Architecture Specification — Carbon Margin Engine (MVP v1.0)

## 1. High-Level Data Flow

```text
[EEA EU ETS Public CSV (DAT-21-en)]
               │
               ▼
   /etl (Python 3.12 + uv + Polars + Pydantic)
   - Extract local/downloaded CSV
   - Validate schema & types (Pydantic v2)
   - Load into PostgreSQL via psycopg (v3)
               │
               ▼
   Supabase PostgreSQL (/sql — Pure SQL Layers)
   - raw.eu_ets_registry
   - staging.eu_ets_clean
   - marts.sector_carbon_exposure
               │
               ▼
   /web (Next.js App Router + TypeScript + ECharts)
   - Read-only queries to marts layer
   - Pure TS financial engine (web/src/lib/finance/)
   - Interactive MACC & Margin Simulator (Vercel)
```

## 2. Repository Structure

```text
carbon-margin-engine/
├── AGENTS.md                   # AI agent operational contract
├── README.md                   # Public portfolio showcase (English)
├── .env.example                # Required env vars (placeholders only)
├── pyproject.toml              # Python dependencies managed by uv
├── docs/
│   ├── PRD.md                  # Business scope, formulas, and non-goals
│   ├── ARCHITECTURE.md         # System design, schemas, and contracts
│   ├── TASKS.md                # Active milestone granular checklist
│   └── BACKLOG_V2.md           # Parked ideas for post-v1.0
├── etl/
│   ├── config.py               # Env loading and file paths
│   ├── schemas.py              # Pydantic v2 validation models
│   ├── extract_load.py         # Polars reader + psycopg batch loader
│   ├── run_pipeline.py         # Entrypoint: load raw -> run SQL transforms
│   └── tests/                  # Pytest unit tests for ETL logic
├── sql/
│   ├── 01_raw_schema.sql       # DDL for raw.eu_ets_registry
│   ├── 02_staging_eu_ets.sql   # Cleaned, typed, deduplicated records
│   └── 03_mart_exposure.sql    # Sector/country verified vs. free allowances
└── web/                        # Next.js App Router application (Milestone 3)
    ├── src/
    │   ├── app/                # Pages and Server Components
    │   ├── components/         # UI components and ECharts MACC wrapper
    │   └── lib/
    │       ├── db/             # Read-only Supabase client & queries
    │       └── finance/        # Pure TS calculation engine + Vitest specs
    └── package.json
```

## 3. Database Architecture (Supabase PostgreSQL)

All transformations run via idempotent pure SQL scripts executed in sequence by `etl/run_pipeline.py`.

### Layer 1: `raw.eu_ets_registry`
Stores raw records directly from the EEA EU ETS dataset without business filtering.
* `country_code` (`TEXT`)
* `country_name` (`TEXT`)
* `sector_code` (`TEXT`)
* `sector_name` (`TEXT`)
* `year` (`INTEGER`)
* `ets_information` (`TEXT`) — e.g., Verified emissions, Freely allocated allowances
* `value` (`NUMERIC`)
* `unit` (`TEXT`)
* `ingested_at` (`TIMESTAMPTZ DEFAULT NOW()`)

### Layer 2: `staging.eu_ets_clean`
* Filters out aggregate rollups (e.g., `"All stationary installations"`, `"EU27"` totals) to prevent double-counting.
* Standardizes units to metric tons of $CO_2e$ (`tco2e`).
* Casts nulls or non-numeric flags cleanly and keeps only industrial Scope 1 stationary sectors.

### Layer 3: `marts.sector_carbon_exposure`
Analytical table consumed by the web app. Primary key: `(country_code, sector_code, year)`.
* `country_code` (`TEXT`)
* `country_name` (`TEXT`)
* `sector_code` (`TEXT`)
* `sector_name` (`TEXT`)
* `year` (`INTEGER`)
* `verified_emissions_tco2e` (`NUMERIC`)
* `free_allowances_tco2e` (`NUMERIC`)
* `net_deficit_tco2e` (`NUMERIC`) — calculated as $\max(0, \text{verified\_emissions\_tco2e} - \text{free\_allowances\_tco2e})$
* `free_allocation_ratio` (`NUMERIC`) — ratio of free allowances to verified emissions

## 4. Financial Engine Contract (`web/src/lib/finance/`)

All financial calculations must remain **pure, deterministic TypeScript functions** decoupled from React state:

* `calculateComplianceExposure(input: ExposureInput): ExposureResult`
  Computes annual and 5-year cumulative carbon liability based on net deficit, carbon price, and free-allowance phase-out assumptions.
* `evaluateAbatementMeasure(measure: AbatementMeasure, carbonPrice: number): AbatementResult`
  Computes annualized CAPEX, net annual savings, Marginal Abatement Cost ($MAC$), and simple payback period.
* `buildMaccDataset(measures: AbatementResult[]): MaccBarPoint[]`
  Sorts measures ascending by $MAC$, calculates cumulative $x$-axis intervals (`xStart`, `xEnd`) representing abated $tCO_2e$, and classifies each bar as `profitable` ($MAC < 0$), `viable` ($0 \le MAC \le P_{CO_2}$), or `above_price` ($MAC > P_{CO_2}$).

## 5. Security & Infrastructure Rules
* **Read-Only Web Access:** Enable Row Level Security (RLS) on Supabase; expose `SELECT` only on `marts.sector_carbon_exposure`. Keep `raw` and `staging` schemas private.
* **Environment Variables:** Store `DATABASE_URL` in local `.env` (for ETL) and public read-only keys in `web/.env.local`. Never commit secrets.
* **Zero PII:** Only public aggregated EEA registry data is stored.