# Hi, I'm Pavan

Data Analytics Engineer focused on reliable, well-governed data. I build
automated pipelines with testing and CI/CD, model data for analytics, and
support executive-level reporting in Tableau and Power BI.

## Featured project: FOMC decisions and media stocks

How did media stocks move around Federal Reserve rate decisions since 2020, and
does the tone of the Fed's statements matter too?

```mermaid
flowchart LR
    FRED[FRED rates] --> load[dlt + Dagster]
    Tiingo[Daily prices] --> load
    Fed[Fed statements and minutes] --> load
    load --> raw[(Databricks raw)]
    raw --> lakeflow[Lakeflow pipeline: silver and gold]
    lakeflow --> bi[Tableau and Power BI]
```

| Repo | What it does |
| ---- | ------------ |
| [de-fomc-media-stocks-dagster](https://github.com/pavanmummasani/de-fomc-media-stocks-dagster) | Loads rates, prices and Fed texts with dlt; Dagster runs it every weekday and starts the Databricks job |
| [de-fomc-media-stocks-databricks](https://github.com/pavanmummasani/de-fomc-media-stocks-databricks) | Lakeflow pipeline: clean tables, returns around each decision, rate regimes, rate sensitivity, and the tone of each Fed text |

Inside: weekday schedules, freshness checks, data expectations, tests in CI,
decision records for every major choice, and secret scanning. Next: the same
gold layer in Snowflake with dbt, checked against Databricks.

## Project templates

Every project above starts from one of these [Copier](https://copier.readthedocs.io)
templates, so each repo gets the same checks from day one.

| Template | For |
| -------- | --- |
| [de-python-template](https://github.com/pavanmummasani/de-python-template) | Python ingestion and orchestration (dlt, Dagster) |
| [de-databricks-template](https://github.com/pavanmummasani/de-databricks-template) | Databricks bundles: jobs and Lakeflow pipelines |
| [de-dbt-core-template](https://github.com/pavanmummasani/de-dbt-core-template) | dbt Core on Snowflake |

## Tools

Python · SQL · Dagster · dlt · Databricks (Lakeflow, bundles) · dbt · Snowflake ·
Tableau · Power BI · GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/pavanmummasani/)
