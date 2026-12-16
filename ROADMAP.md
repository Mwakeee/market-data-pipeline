# ROADMAP — market-data-pipeline

> Project roadmap. Claude Code: read this file along with `CLAUDE.md` at the start of each session.
> The mentor-mode rules are in `CLAUDE.md` and apply to every phase.

**Current phase: Phase 0**
_(mwakee updates this line and ticks the boxes along the way.)_

---

## Goal

Build a complete data pipeline in 12 to 14 weeks, at 3 to 6 hours per week, published on GitHub.
It must show a recruiter for a data engineering work-study position (Paris, finance) that I can:
- write **SQL** (joins, CTEs, window functions);
- write clean **Python** (API ingestion, error handling, idempotency);
- run an **end-to-end pipeline** that is tested, orchestrated and containerized.

## The project

Every day, the pipeline fetches the prices of a selection of ETFs and stocks, along with ECB exchange rates (EUR/USD, EUR/CHF).
It stores their history, transforms them into a tested star schema and feeds a Power BI dashboard. The dashboard shows performance, volatility, a PEA-style monthly investment simulation and data quality monitoring.

```
              Airflow (daily DAG): extract → load → dbt run → dbt test
                 ┊                ┊                     ┊
[Prices API   ]  ┊                ┊                     ┊
[ECB rates API] ──► Python ingestion ──► PostgreSQL ──► dbt ──────────────► Power BI
                   (raw Parquet)       (raw schema)  (staging → marts,
                                                      quality tests)
                    └──────────── everything runs in Docker Compose ────────────┘
```

## Stack

| Layer | Tool |
|---|---|
| Ingestion | Python (requests, pandas) |
| Raw storage | Parquet partitioned by date (`data/raw/...`) |
| Warehouse | PostgreSQL in Docker (`raw`, `staging`, `marts` schemas) |
| Transformation | dbt Core (dbt-postgres) |
| Orchestration | Apache Airflow |
| Containers | Docker + docker-compose |
| CI | GitHub Actions (ruff, pytest, `dbt build`) |
| Reporting | Power BI, connected to the `marts` schema |

Optional phase, after V1: migrate the warehouse to Snowflake or BigQuery, and incremental dbt models.

---

## Phases

Each phase ends with a working commit and a code review with Claude Code.
We do not move on to the next phase until the exit criteria of the current one are met.

### Phase 0 — Setup (W1)

- [x] Create the `market-data-pipeline` repo (public) with a temporary README, a Python `.gitignore` and a `.env.example`
- [x] Install Docker Desktop and run PostgreSQL with a minimal `docker-compose.yml`
- [x] Connect to Postgres with DBeaver and create the `raw`, `staging` and `marts` schemas
- [x] Create a Python virtual environment and a `requirements.txt`
- [x] Create the `notes/` folder (`journal.md`, `sql.md`, `erreurs-rencontrees.md`)

**Exit criteria:** `docker compose up` starts Postgres, I can connect to it, and no secret is in Git.

### Phase 1 — SQL first (W2–W3)

- [ ] Manually load a price CSV (one stock, one year) into `raw`
- [ ] Write 15 queries on this data (see "SQL plan" below) and commit them in `sql/exercices/`

**Exit criteria:** I can explain each query out loud, including a join and a CTE.

### Phase 2 — Python ingestion (W4–W5)

- [ ] `config/tickers.yml`: the list of tracked securities (world ETF, CAC 40, Air Liquide, etc.)
- [ ] `ingestion/extract_prices.py`: fetches daily prices and writes them as Parquet in `data/raw/prices/date=YYYY-MM-DD/`
- [ ] `ingestion/extract_fx.py`: fetches ECB exchange rates (EUR/USD, EUR/CHF)
- [ ] Make extraction **idempotent**: running it again on the same day does not create duplicates
- [ ] Add logging, retries on API errors and a `--date` argument for backfilling
- [ ] `ingestion/load_to_postgres.py`: inserts the Parquet files into `raw.prices` and `raw.fx_rates`

**Exit criteria:** one command loads a month of history into Postgres, and running it again changes nothing.

### Phase 3 — dbt modeling (W6–W8)

- [ ] Install dbt-postgres and declare the sources
- [ ] Staging: `stg_prices`, `stg_fx_rates` (typing, renaming, deduplication)
- [ ] Dimensions: `dim_ticker` (name, type, currency, sector), `dim_date`
- [ ] Facts: `fct_daily_prices`, with the price converted to EUR and CHF
- [ ] Marts: daily and monthly returns, moving averages, 30-day volatility, maximum drawdown (window functions)
- [ ] `mart_dca_simulation`: the value of a fixed monthly investment (for example €100 per month) in a PEA-style portfolio

**Exit criteria:** `dbt run` passes, and `dbt docs generate` shows a clear lineage from sources to marts.

### Phase 4 — Data quality (W9)

- [ ] Generic dbt tests: `unique`, `not_null`, `relationships`, `accepted_values`
- [ ] Custom tests: no negative prices, no gap of more than 5 business days, alert if the daily change exceeds 30%
- [ ] `dbt source freshness`: alert if the data is more than 3 days old
- [ ] `mart_data_quality`: history of test results

**Exit criteria:** `dbt test` passes, and I can deliberately break a record to show that a test catches it.

### Phase 5 — Orchestration (W10–W11)

- [ ] Add Airflow to `docker-compose.yml`
- [ ] `dags/market_data_daily.py`: extract → load → `dbt run` → `dbt test`, with dependencies and retries
- [ ] Run the DAG for a week and fix whatever breaks

**Exit criteria:** the DAG runs on its own every day, and I can explain what happens when a task fails.

### Phase 6 — Showcase and industrialization (W12–W13)

- [ ] Power BI report connected to `marts`: performance, volatility, DCA simulation, data quality page
- [ ] pytest tests on the Python extraction and transformation functions
- [ ] GitHub Actions: ruff, pytest and `dbt build` on a test Postgres on every push
- [ ] `Makefile` (`make up`, `make run`, `make test`)
- [ ] Final README: architecture diagram, 3-command quick start, data model, technical choices, Power BI screenshots, planned improvements
- [ ] Publish a `v1.0` release

**Exit criteria:** someone who clones the repo starts everything with `cp .env.example .env` then `make up`, and CI is green.

---

## SQL plan (in parallel, about 1 hour per week)

| Weeks | Topic | Exercise in the project |
|---|---|---|
| W2 | SELECT, WHERE, ORDER BY, LIMIT | The 10 biggest daily gains of a security |
| W2 | GROUP BY, HAVING, aggregates | Average, minimum and maximum price per month |
| W3 | JOIN (INNER, LEFT), keys | Join prices and exchange rates to convert to CHF |
| W3 | CTE (`WITH`), subqueries | The months when the security closed above its yearly average |
| W6–W7 | Window functions: `LAG`, `ROW_NUMBER`, `SUM() OVER` | Daily return, cumulative amount invested, last known price per security |
| W7–W8 | Sliding windows (`ROWS BETWEEN`) | 20-day moving average, 30-day volatility, drawdown |
| W9 | `CASE WHEN`, NULL, deduplication | Detect missing or duplicate days |

Practice outside the project: SQLBolt, pgexercises.com, DataLemur, LeetCode "SQL 50".
Link to DAX when useful: CALCULATE and filters ↔ WHERE / GROUP BY; cumulative measures ↔ window functions.

---

## Target repo structure

```
market-data-pipeline/
├── CLAUDE.md
├── ROADMAP.md
├── README.md
├── Makefile
├── docker-compose.yml
├── .env.example
├── .github/workflows/ci.yml
├── config/tickers.yml
├── ingestion/
│   ├── extract_prices.py
│   ├── extract_fx.py
│   └── load_to_postgres.py
├── dags/market_data_daily.py
├── dbt/
│   ├── models/staging/
│   ├── models/marts/
│   └── tests/
├── tests/              # pytest
├── sql/exercices/      # SQL learning
├── notes/              # journal and notes (can be opened in Obsidian)
├── powerbi/            # .pbix and screenshots
└── docs/architecture.png
```

## Conventions

- No secrets in Git: keys and passwords go in `.env`, which is in `.gitignore`.
- No data in Git: `data/` and `*.parquet` are in `.gitignore`.
- Isolate the call to the price source in a function: yfinance is convenient but unofficial, so the source must be swappable (Stooq, Alpha Vantage).
- No notebooks as deliverables: scripts and dbt models.
- Small, regular commits with clear messages.
- Follow the phase order: no Airflow before a pipeline that works by hand.
