# Active Execution Checklist — Carbon Margin Engine

> **Rule:** Work strictly top-to-bottom within the active milestone. Do not start Milestone 2 until all Milestone 1 tasks and the Definition of Done are checked off.

## Active Milestone: Milestone 1 — Agile Setup & Data Pipeline (`v0.1`)
**Target window:** Weeks 1–2  
**Goal:** Download public EEA EU ETS data, validate and load it with Python (`uv` + Polars + Pydantic), and produce the clean `marts.sector_carbon_exposure` table in Supabase using pure SQL.

### Phase 1A: Repository & Environment Setup
- [x] **T1.1:** Initialize Git repository (`carbon-margin-engine`), add `.gitignore` (Python, Node, `.env`), and place `AGENTS.md` + `docs/` files.
- [ ] **T1.2:** Configure public **GitHub Projects** Kanban board with columns: `Backlog v2`, `To Do`, `In Progress`, `Done`. Populate Milestone 1 cards.
- [ ] **T1.3:** Initialize Python environment with `uv init` (Python 3.12+) and install locked dependencies: `polars`, `pydantic`, `psycopg[binary]`, `python-dotenv`, plus dev tools `ruff` and `pytest`.
- [ ] **T1.4:** Create free Supabase project, retrieve PostgreSQL connection string, configure local `.env`, and commit `.env.example` with empty placeholders.

### Phase 1B: Data Extraction & Schema Inspection
- [ ] **T1.5:** Download the official EEA EU ETS dataset (`DAT-21-en` CSV) into a git-ignored `data/raw/` folder and inspect column names, distinct sectors, and `ets_information` values.
- [ ] **T1.6:** Define Pydantic v2 validation model in `etl/schemas.py` for incoming EU ETS rows (enforcing types, valid year range, and non-empty country/sector codes).
- [ ] **T1.7:** Write unit tests in `etl/tests/test_schemas.py` covering valid rows, missing numeric values, and malformed records. Run `uv run pytest`.

### Phase 1C: Database Load & Pure SQL Layers
- [ ] **T1.8:** Create `sql/01_raw_schema.sql` to initialize `raw`, `staging`, and `marts` schemas and create `raw.eu_ets_registry`.
- [ ] **T1.9:** Implement `etl/extract_load.py` using Polars to read the CSV, validate sample/rows via Pydantic, and bulk-load a focused industrial subset into `raw.eu_ets_registry` idempotently.
- [ ] **T1.10:** Create `sql/02_staging_eu_ets.sql` to remove aggregate rollups (avoid double-counting), standardize units to `tco2e`, and filter target industrial sectors.
- [ ] **T1.11:** Create `sql/03_mart_exposure.sql` to pivot/aggregate `verified_emissions_tco2e`, `free_allowances_tco2e`, `net_deficit_tco2e`, and `free_allocation_ratio` by `(country_code, sector_code, year)`.
- [ ] **T1.12:** Build `etl/run_pipeline.py` to execute load + SQL scripts in order inside database transactions and log row counts per layer.

### Phase 1D: Verification & Public Milestone Release
- [ ] **T1.13:** Run `uv run ruff check .`, `uv run pytest`, and `uv run python etl/run_pipeline.py` end-to-end with zero errors. Verify row counts in Supabase SQL Editor.
- [ ] **T1.14:** Write initial English `README.md` (business problem, architecture diagram, EEA data attribution, and how to run the ETL locally).
- [ ] **T1.15:** Tag commit as `v0.1` and publish Milestone 1 engineering log on LinkedIn (in English).

### Milestone 1 Definition of Done (DoD)
- [ ] Pipeline runs cleanly from scratch (`uv run python etl/run_pipeline.py`) without manual SQL edits.
- [ ] `marts.sector_carbon_exposure` contains verified, non-duplicated industrial data in Supabase.
- [ ] Zero secrets committed; `ruff` and `pytest` pass with 0 errors.

---

## Locked Upcoming Milestones (Do Not Start Yet)
* **Milestone 2 (`v0.2`):** TypeScript Financial Engine, Abatement Catalog & Vitest Suite.
* **Milestone 3 (`v0.3`):** Next.js Web Interface, Supabase Read-Only Integration & Vercel Deploy.
* **Milestone 4 (`v1.0`):** Variable-Width ECharts MACC Polish, Full README, Demo Video & Outreach.