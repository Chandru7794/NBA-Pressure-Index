# NBA Pressure Index — Project Journal

## 2026-04-08 — Adopted dbt as transformation layer

**What was done:** Added dbt (dbt-duckdb adapter) as the transformation layer. Created `transform/` at the project root with standard dbt scaffolding: `dbt_project.yml`, `profiles.yml`, and empty `models/staging/`, `models/intermediate/`, `models/marts/`, and `tests/` directories. Updated the Storage Architecture section of CLAUDE.md to describe the three-layer model structure. Updated the Repository Layout in CLAUDE.md to include `transform/`. Added `dbt-duckdb>=1.8.0` to `pyproject.toml`.

**Decisions made:** dbt replaces the previous description of manual SQL pipeline construction for Layer 2. The `profiles.yml` points to `../data/nba_pressure_index.duckdb` relative to the `transform/` directory. Staging models materialize as views; marts materialize as tables. The three model layers map directly to the project's data flow: staging (raw CSV reads + franchise ID mapping), intermediate (tov/100, series state, H2H), marts (analysis-ready output).

**Open questions:** Minimum dbt-duckdb version to confirm once DuckDB version is pinned after Step 1 data audit. Whether `profiles.yml` should be gitignored or committed (currently committed with a relative path, no credentials involved).
