# NBA Pressure Index — Project Instructions for Claude Code

## Project Summary

This project investigates whether NBA teams perform differently under measurable pressure conditions. The goal is to build a rigorous, data-driven pressure framework that distinguishes teams genuinely underperforming under pressure from teams that simply lost while executing well — pushing back on reductive media narratives. The San Antonio Spurs serve as the primary interpretive lens throughout analysis, but all NBA teams are in scope. The eventual goal is to extend this to players.

**Data scope:** All NBA teams, 1984–present (working target; to be confirmed by data availability audit in Step 1).

**Current phase:** Phase 1 — Planning and Setup. Steps 2 (pressure index design) and 3 (performance metrics) are complete. Step 1 (source validation and year range confirmation) is up next. Step 4 (pipeline build) is blocked until Step 1 is complete.

**Source of truth:** The project planning document (`NBA_Pressure_Analysis_Phase1_Plan_v2.docx` or later version) is the ultimate source of truth. This CLAUDE.md should be verified against it at the start of any session where the document has been updated.

---

## Non-Negotiable Design Decisions

These are settled. Do not reopen them, suggest alternatives, or work around them without an explicit instruction from the user.

1. **Baseline is pre-playoff regular season averages only.** Full-season averages are explicitly excluded to prevent data leakage. Playoff games must never contaminate the baseline.

2. **Deviation scores are per-team and outcome-independent.** Each game produces two independent deviation scores — one per team — computed without reference to the game result. A team can lose while outperforming their baseline.

3. **Win/loss and raw points are not outcome variables.** Points is excluded as redundant with the component metrics and reintroduces outcome-focused framing the project is designed to avoid.

4. **The pressure index is a vector of independent components.** Components are evaluated separately in EDA. They are not collapsed into a single composite score until after EDA establishes which dimensions carry meaningful signal. Every game produces two independent pressure scores — one per team — with no forced symmetry.

5. **Weights are derived empirically.** Weights for the pressure index components are derived from observed performance deviations. Manual labeling of pressure levels is not used as a construction method. Manual review serves only as post-hoc sanity check.

6. **Offensive and defensive performance metrics are tracked in separate tiers.** They are not combined in the core deviation score.

7. **Pace belongs in the pressure index, not the performance metric layer.** A team unable to impose its preferred pace may still execute well within the pace it is forced to play. All performance metrics are normalized per 100 possessions, not Per 36.

8. **Series state is encoded at full granularity** using exact series scores (1-0, 2-0, 2-1, 3-0, 3-1, 3-2, 3-3) from each team's perspective independently. Coarse bucketing (Ahead/Tied/Behind) is available as an aggregation only for cells with insufficient sample size. Full granularity is always the starting point.

9. **Elimination game status is implicit in the series score** and does not require a separate flag.

10. **Betting odds are excluded from the favorite status composite** due to data availability starting only around 1993–94 and likely high multicollinearity with other components.

11. **Relocated franchises are treated as continuous.** History and records follow the franchise, not the city (e.g., Seattle/OKC, New Jersey/Brooklyn, Vancouver/Memphis). This matches Basketball-Reference's treatment.

12. **Descriptive analysis before any predictive modeling.** EDA must be complete and the pressure index must be validated before any ML work begins. There is no ML phase currently scheduled.

---

## Data Sources

**Basketball-Reference (primary):** Game logs, season standings, historical playoff and championship results. Accessed via the `basketball_reference_web_scraper` Python library. Rate limit: 20 requests/minute — throttling is required in the pipeline.

**nba_api (primary for quarter splits):** Quarter-level statistical splits via the `BoxScoreTraditionalV2` endpoint. Also used as a cross-validation layer against Basketball-Reference for game logs in the ~1997–present overlap window. Requires request throttling due to NBA.com rate sensitivity.

**Head-to-head records** are derived from game logs, not pulled from a pre-built endpoint.

**Note on coverage:** Basic box score metrics (FG%, 3P%, FT%, turnovers) are reliable from 1984 onward. Pace-adjusted and possession-based advanced metrics use estimated possession counts pre-1996. Quarter-level splits are limited to ~1997–present.

---

## Storage Architecture

**Two-layer storage:**

1. **Raw cache (CSV):** Data pulled from Basketball-Reference and nba_api is written to CSV files under `data/raw/`, organized by source and data type. Each season is pulled once and never re-fetched. Files are treated as immutable.

2. **Analysis database (`data/nba_pressure_index.duckdb`):** Built from the raw CSVs using dbt (dbt-duckdb adapter). The dbt project lives in `transform/`. Always fully reconstructable from the raw CSV cache via `dbt run`. Models are organized in three layers: staging (read raw CSVs, cast types, apply franchise ID mapping), intermediate (derived fields: tov per 100 possessions, series state variables, head-to-head records), and marts (analysis-ready tables). Run `dbt test` to execute schema and data tests.

---

## Repository Layout

```
nba-pressure-index/
├── CLAUDE.md
├── README.md
├── pyproject.toml
├── .gitignore
├── .claude/
│   └── skills/
│       ├── data-ingestion/
│       ├── data-validation/
│       ├── sql-eda/
│       ├── python-eda/
│       └── core-model-implementation/
├── data/
│   ├── raw/                     # Immutable CSV cache by source and data type
│   ├── interim/                 # Cleaned but not fully processed
│   └── processed/               # Analysis-ready tables
├── notebooks/                   # Exploratory notebooks only
├── figures/                     # All plot outputs go here
├── src/
│   ├── ingestion/
│   ├── validation/
│   ├── models/                  # Pressure index and deviation score logic
│   └── utils/
├── sql/
│   ├── eda/
│   └── transforms/
├── transform/                   # dbt project (dbt-duckdb adapter)
│   ├── dbt_project.yml
│   ├── profiles.yml
│   ├── models/
│   │   ├── staging/             # Read raw CSVs, cast types, franchise ID mapping
│   │   ├── intermediate/        # Derived fields: tov/100, series state, H2H records
│   │   └── marts/               # Analysis-ready tables
│   └── tests/
├── tests/
└── documentation/
    ├── NBA_Pressure_Analysis_Phase1_Plan_v2.docx
    └── project_journal.md
```

---

## Journaling Convention

After any meaningful work session — a design decision, a pipeline run, a round of EDA — append a structured entry to `documentation/project_journal.md`. Do **not** create per-session files.

Entry format:
```
## YYYY-MM-DD — [Short description of session]

**What was done:** ...
**Decisions made:** ...
**Open questions:** ...
```

---

## Skills Reference

| Skill | Location | When to use |
|---|---|---|
| data-ingestion | `.claude/skills/data-ingestion/SKILL.md` | Fetching, loading, or updating NBA game data |
| data-validation | `.claude/skills/data-validation/SKILL.md` | Asserting data quality before any analysis runs |
| sql-eda | `.claude/skills/sql-eda/SKILL.md` | Writing exploratory SQL against the project database |
| python-eda | `.claude/skills/python-eda/SKILL.md` | Visualization and distribution analysis |
| core-model-implementation | `.claude/skills/core-model-implementation/SKILL.md` | Implementing deviation scores, pressure index components, performance metrics |

Read the relevant SKILL.md before starting any task that falls under one of these domains. The core-model-implementation skill is the authoritative source for all analytical constructs — all other code must defer to it.
