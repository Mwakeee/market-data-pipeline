# market-data-pipeline

> Work in progress: temporary README.

End-to-end market data pipeline. Every day, it fetches the prices of a selection of ETFs and stocks, along with ECB exchange rates (EUR/USD, EUR/CHF). It stores their history, transforms them into a tested star schema and feeds a Power BI dashboard.

## Planned architecture

```
Prices API + ECB API → Python ingestion (Parquet) → PostgreSQL → dbt → Power BI
                       orchestrated by Airflow, all running in Docker Compose
```

## Stack

Python · PostgreSQL · dbt · Airflow · Docker · GitHub Actions · Power BI

## Progress

The phases are detailed in [ROADMAP.md](ROADMAP.md).

- [ ] Phase 0: setup (repo, Docker, PostgreSQL)
- [ ] Phase 1: SQL
- [ ] Phase 2: Python ingestion
- [ ] Phase 3: dbt modeling
- [ ] Phase 4: data quality
- [ ] Phase 5: Airflow orchestration
- [ ] Phase 6: CI, Power BI and documentation
