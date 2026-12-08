# Product Requirements Document (PRD) — Carbon Margin Engine (MVP v1.0)

## 1. Problem Statement
Industrial companies operating in the European Union (under **EU ETS** and **CBAM**) and Canada (under federal/provincial **OBPS**) face direct operating margin erosion from carbon pricing. Standard environmental software reports emissions in metric tons ($tCO_2e$) and focuses on regulatory checklists, while CFOs and plant directors allocate capital based on **cash flow, payback period, and margin protection**.

## 2. Product Objective
Build an open-source web simulator backed by real European Union Emissions Trading System (EU ETS) registry data that translates industrial Scope 1 emissions into:
1. Quantified annual and 5-year financial exposure under real **net compliance deficits** (verified emissions minus free allowances).
2. An interactive **Marginal Abatement Cost Curve (MACC)** ranking engineering interventions from highest financial return to highest cost.

## 3. Target Audience
* CFOs, Industrial Directors, and Sustainability/EHS Leaders in Europe and Canada.
* Environmental/ESG consulting firms needing transparent capital-allocation visuals.
* Hiring managers in ClimateTech, Data Engineering, and Software Engineering evaluating domain-specific technical depth.

## 4. Core Domain & Financial Formulas

All formulas must be documented in the UI so financial stakeholders can audit every number.

### 4.1 Net Compliance Deficit
Under EU ETS, companies pay for emissions exceeding freely allocated allowances:
$$D_t = \max(0, E_t - A_t)$$
Where $E_t$ is verified emissions ($tCO_2e$) and $A_t$ is freely allocated allowances ($tCO_2e$) in year $t$.

### 4.2 Annual Carbon Liability
$$C_{\text{carbon}} = D_t \times P_{CO_2}$$
Where $P_{CO_2}$ is the carbon price per metric ton (default preset: EUR for EU ETS; editable switch for CAD benchmark).

### 4.3 Five-Year Cumulative Exposure
Projects annual liability over 5 years allowing the user to adjust:
* Annual carbon price growth rate ($g_p$, default $5\%$/year).
* Annual free-allowance phase-out rate ($r_a$, default $10\%$/year, reflecting EU ETS tightening).

### 4.4 Marginal Abatement Cost (MAC)
For each engineering measure with total investment $\text{CAPEX}$, asset lifetime $n$ (years), annual operational/energy savings $S_{\text{OpEx}}$, and annual abated volume $E_{\text{abated}}$ ($tCO_2e/\text{year}$):
$$MAC = \frac{\frac{\text{CAPEX}}{n} - S_{\text{OpEx}}}{E_{\text{abated}}}$$

Classification thresholds:
* $MAC < 0$: **Self-funding** (improves EBITDA even at zero carbon price).
* $0 \le MAC \le P_{CO_2}$: **Cost-effective** (cheaper than paying the carbon price).
* $MAC > P_{CO_2}$: **Uneconomic today** (defer until carbon price rises or grants apply).

### 4.5 Simple Payback Period
$$\text{Payback (years)} = \frac{\text{CAPEX}}{S_{\text{OpEx}} + (E_{\text{abated}} \times P_{CO_2})}$$

## 5. Curated Abatement Catalog (MVP Defaults)
The simulator ships with 6 editable Scope 1 industrial engineering levers (values scaled relative to selected plant/sector baseline, fully editable by the user):
1. **Variable Frequency Drives (VFDs) & Compressed Air Leak Repair** (typically $MAC < 0$).
2. **Boiler Combustion & Steam Trap Optimization** (typically $MAC < 0$).
3. **Industrial Waste Heat Recovery** (low positive or negative $MAC$).
4. **Process Thermal Insulation & Kiln Efficiency** (low positive $MAC$).
5. **Partial Fuel Switching (Biomass / Biogas Co-firing)** (medium $MAC$).
6. **Industrial Heat Pumps / Process Electrification** (higher CAPEX, price-sensitive $MAC$).

## 6. MVP Functional Scope

### In Scope (v1.0)
* Public EEA EU ETS dataset (`DAT-21-en`) ingested for selected industrial sectors (e.g., Cement/Lime, Iron & Steel, Pulp & Paper, Refining/Chemicals).
* Sector and country selector populated from Supabase `marts.sector_carbon_exposure`.
* Interactive controls for Carbon Price (EUR / CAD preset), 5-year price growth, free-allowance phase-out, and editable measure parameters.
* Executive KPI strip: **5-Year Unmitigated Exposure**, **Potential Net Savings**, and **Blended Payback (months)**.
* Interactive abatement ranking table + **MACC chart** (initial bar chart upgraded to variable-width ECharts MACC).
* CSV export of the current simulation scenario.

### Explicitly Out of Scope (Do Not Build in MVP)
* User authentication, accounts, or saved cloud scenarios.
* Scope 2 (purchased electricity) and Scope 3 (supply chain) accounting.
* Live market API feeds for EUA futures prices.
* PDF report generation, multi-tenancy, FastAPI backend, or `dbt Core` migration.
* Canadian ECCC database ingestion (schema supports it, ingestion parked in v2).

## 7. Milestone Acceptance Summary
* **v0.1 (Weeks 1–2):** GitHub repo + Kanban board + local Python ETL loading EEA data into Supabase (`raw` -> `staging` -> `marts`).
* **v0.2 (Weeks 3–4):** Pure TypeScript financial engine + 6 documented abatement measures + 100% passing Vitest suite.
* **v0.3 (Weeks 5–6):** Deployed Next.js app on Vercel connected to Supabase with interactive simulator and chart.
* **v1.0 (Week 7):** Polished English `README.md`, variable-width MACC refinement, 90-second demo video, and public release tag.