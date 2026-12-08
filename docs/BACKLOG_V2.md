# Backlog v2 — Idea Parking Lot

> **Purpose:** Capture every valuable feature, tool upgrade, or domain expansion that appears during MVP development **without** expanding v1.0 scope. Items here are prioritized only after `v1.0` is live on Vercel and published on LinkedIn.

## 1. Data Engineering Upgrades (High Portfolio Value)
- [ ] **Migrate Pure SQL to `dbt Core`:** Convert `sql/02_staging_eu_ets.sql` and `sql/03_mart_exposure.sql` into dbt models with `schema.yml` data quality tests (`not_null`, `unique`, `accepted_values`) and an interactive dbt lineage graph.
- [ ] **Automate ETL via GitHub Actions:** Schedule monthly or annual checks against the EEA dataset with CI lint/test gates (`ruff`, `pytest`, `vitest`).
- [ ] **Ingest Canadian Industrial Emissions (ECCC GHGRP):** Add Environment and Climate Change Canada facility-level emissions dataset into the same `marts` schema with Canadian OBPS pricing trajectories.
- [ ] **Live Carbon Price Feed:** Integrate a free public market reference or automated scraper for EU ETS (EUA) spot/futures prices.

## 2. Financial & Environmental Domain Depth
- [ ] **Discounted Cash Flow MACC (WACC / NPV / IRR):** Upgrade simple annualized CAPEX to Capital Recovery Factor (CRF) using user-defined WACC so CFOs can evaluate discounted payback and IRR.
- [ ] **CBAM Importer Simulator:** Allow non-EU exporters (e.g., steel, cement, aluminum, fertilizers) to calculate Carbon Border Adjustment Mechanism certificates required to sell into Europe.
- [ ] **Scope 2 & Scope 3 Modules:** Add grid emission factors by country (Scope 2) and upstream supplier emission benchmarks (Scope 3).
- [ ] **Executive Business Case PDF Export:** Generate a clean 2-page boardroom memo summarizing exposure, recommended CAPEX sequence, and ISO 14001 PDCA action plan.

## 3. Software Engineering & Product Expansion
- [ ] **Dedicated Python API (`FastAPI`):** Expose financial and optimization endpoints via serverless or container deployment if heavy server-side optimization (e.g., linear programming for CAPEX-constrained abatement portfolios) is added.
- [ ] **User Accounts & Saved Scenarios:** Add Supabase Auth so consultants can save and compare multiple client baselines.
- [ ] **EHS & Ergonomics Margin Erosion Module:** Add a second vertical applying the same financial-erosion logic to occupational safety (OSHA Safety Pays / Workers' Comp / EMR impact on net profit margin).