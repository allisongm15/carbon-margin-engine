# AGENTS.md — Carbon Margin Engine (MVP v1.0)

## Project Overview
Carbon Margin Engine is an open-source web application and data pipeline that translates industrial greenhouse gas emissions from the EU Emissions Trading System (EU ETS) into financial exposure, payback periods, and a Marginal Abatement Cost Curve (MACC).

All code, SQL, documentation, commit messages, and UI labels must be written in **English**.

## Locked Tech Stack (MVP)
- **Data Pipeline (`/etl`):** Python 3.12+, `uv`, Polars, Pydantic v2, psycopg (v3), Ruff, Pytest.
- **Database (`/sql`):** PostgreSQL hosted on Supabase (free tier). Transformations use **pure SQL scripts** organized in `raw` -> `staging` -> `marts`.
- **Web Application (`/web`):** Next.js (App Router), TypeScript (`strict: true`), Tailwind CSS, shadcn/ui, Apache ECharts, Vitest.
- **Deployment:** Vercel (web app). ETL runs locally in Milestone 1.

## Strict Boundaries (Do Not Violate)
1. **Zero Paid Services:** Use only free-tier infrastructure and public EU ETS data. Never introduce paid APIs, cloud warehouses, or external LLM calls.
2. **No Scope Creep:** Do NOT add `dbt Core`, FastAPI, GitHub Actions, user authentication, multi-tenancy, or Scope 2/3 calculations during the MVP. Log any new suggestion in `docs/BACKLOG_V2.md`.
3. **One Task at a Time:** Work strictly on the active task from `docs/TASKS.md`. Never scaffold future milestones or unrelated files.
4. **Approval Before Structural Changes:** Ask before adding new dependencies, changing database schemas, or altering financial formulas defined in `docs/ARCHITECTURE.md`.
5. **No Black-Box Code:** Keep modules small and readable. After every code edit, provide a concise explanation (3–5 bullet points) of what changed and why so the developer maintains full ownership of the codebase.

## Coding Standards
- **Python:** Use type hints everywhere. Validate ingested records with Pydantic before database writes. Format and lint with `ruff`. Never use `pandas`—use `polars`.
- **SQL:** Use explicit column names (no `SELECT *` in staging/marts), lowercase `snake_case`, and idempotent scripts (`CREATE TABLE IF NOT EXISTS` or `TRUNCATE` + `INSERT` inside transactions).
- **TypeScript:** Keep all financial and MACC calculations inside pure functions under `web/src/lib/finance/` with zero UI coupling and full Vitest unit test coverage.
- **Secrets:** Never commit `.env` or `.env.local` files. Always maintain `.env.example` with placeholder keys.

## Standard Commands
- **Python lint & format:** `uv run ruff check .` and `uv run ruff format .`
- **Python tests:** `uv run pytest`
- **Run ETL locally:** `uv run python etl/run_pipeline.py`
- **Web lint & typecheck:** `npm run lint` and `npx tsc --noEmit` (inside `/web`)
- **Web unit tests:** `npm run test` (inside `/web`)
- **Web build check:** `npm run build` (inside `/web`)

## Session Protocol
1. Read `docs/ARCHITECTURE.md` and `docs/TASKS.md` before writing code.
2. Confirm the single task to implement and list the exact files you plan to touch.
3. Implement, run the relevant lint/test command, and verify zero errors.
4. Update `docs/TASKS.md` when a task is verified complete.