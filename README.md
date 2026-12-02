# GB Energy Markets Lakehouse

[![CI](https://github.com/CodeWithBureh/energy-markets-db-lakehouse/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/CodeWithBureh/energy-markets-db-lakehouse/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A production data platform on Azure Databricks that collects Great Britain's electricity
market data from seven public sources every morning, turns it into clean, tested tables,
and uses them to publish a **7-day forecast of the GB power price**. The forecast is scored
against nearly 1,000 past days to show how good it really is.

The project was built with Claude Code as a pair programmer. It's built using infrastructure
as code, automated tests, a CI/CD pipeline that runs the real job before anything reaches
prod, data quality checks that stop bad data, and a tracked monthly cost.

**Stack:** Azure Databricks (serverless) · Unity Catalog · Lakeflow Declarative Pipelines
and Jobs · Delta Lake · Databricks Asset Bundles · GitHub Actions · Python · PySpark · SQL ·
Terraform

## Architecture

```mermaid
flowchart LR
  subgraph Sources[Public sources]
    E[Elexon Insights<br/>prices, demand, generation,<br/>forecasts - JSON]
    X[ENTSO-E<br/>EU day-ahead - XML]
    NG[National Gas SAP<br/>+ TTF via yfinance]
    OM[Open-Meteo<br/>forecasts + archive]
    W[Copernicus ERA5<br/>NetCDF grids]
    F[FRED + yfinance<br/>FX, US gas, shares]
  end
  subgraph Jobs[Lakeflow Jobs, serverless]
    I[ingest wheel<br/>energy_lakehouse]
  end
  subgraph UC[Unity Catalog]
    L[(raw.landing Volume<br/>immutable files)]
    B[(bronze<br/>Auto Loader)]
    SV[(silver<br/>typed, UTC,<br/>SCD type 2)]
    G[(gold<br/>star schema, marts,<br/>week-ahead outlook)]
  end
  C{{energy_checks<br/>data quality gate}}
  D[Dashboard<br/>+ price outlook]
  E & X & NG & OM & W & F --> I --> L --> B --> SV --> G --> D
  G --> C
```

1. **Ingest.** A Python package, built as a wheel and run by Lakeflow Jobs, calls each API
   and saves the raw responses unchanged as files in a Unity Catalog Volume.
2. **Bronze.** Auto Loader picks up new files incrementally.
3. **Silver.** Data is parsed, typed, converted to UTC and validated. Changes are merged as
   SCD type 2, so every revision a provider publishes is kept and duplicates are not.
4. **Gold.** Facts, dimensions and marts for analysis, plus the inputs to the week-ahead
   outlook.

## The problem

GB wholesale electricity is priced every half hour. Prices are driven mostly by gas prices
and by how much demand is left after wind and solar ("residual demand"), so a useful view
of the market needs prices, demand, generation, weather and gas side by side.

The data is public but the following makes it awkward to combine:

- **Seven providers, four formats.** Elexon (GB market) publishes JSON, ENTSO-E (European
  prices) XML, National Gas CSV and Copernicus (weather reanalysis) NetCDF grids, alongside
  FX, share price and weather forecast APIs.
- **Different grains and units.** Half-hourly power, hourly weather, daily gas, trading-day
  FX; pence, pounds and euros; Kelvin and Celsius.
- **History changes.** Providers revise past data, and re-publish unchanged data.

This project builds a pipeline that handles all of that reliably, every day, at low cost.

## What it produces

- **Clean, joined tables** in Unity Catalog (gold layer): a half-hourly GB market fact
  table, a daily market summary across GB and its neighbours, weather by hour, a wind power
  curve, and data-quality tables. Every column is documented in the
  [data dictionary](docs/data-dictionary.md).
- **A week-ahead price outlook,** refreshed every morning: for each of the next 7 days, an
  estimated average GB price and a likely range, with the forecasts behind it.
- **A dashboard** of the market, the outlook and its accuracy, and the platform's own
  health (data freshness, checks and cost). It is defined as code and deployed with the
  rest of the project.

![This week's outlook: the estimated daily GB price for the next 7 days, its likely range and last week's average](docs/images/dashboard-outlook-2.png)
*This week's outlook: the estimated daily average GB price for the next 7 days, the likely
range and last week's average.*

![Estimates and what drives them: forecast residual demand, wind and gas behind each day's estimate](docs/images/dashboard-outlook-3.png)
*What drives each estimate: forecast residual demand, wind and gas price, and where the wind
forecast came from.*

![Error by days ahead: the model against the naive forecast for horizons of 1 to 7 days](docs/images/dashboard-outlook-4.png)
*How past forecasts did: error by days ahead against "same as the last 7 days".*

![Latest data per source: days behind against what is allowed](docs/images/dashboard-platform-2.png)
*Platform health: how far behind each data source is, against what is allowed.*

Screenshots from the live dashboard on 1 Dec 2026, so its figures are a few days newer than
the results below. All 16 are in the [dashboard gallery](docs/dashboard.md).

## Results

### The forecast, measured honestly

Every past forecast back to March 2024 has been rebuilt using only the data that was
available at 07:40 that morning. Each one is then compared with the price that actually
happened.

The benchmark to beat is "the next 7 days will look like the last 7 days". Average error in
GBP/MWh, lower is better:

| Days ahead | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| **This model, all 980+ forecasts** | **13.3** | **13.9** | **14.3** | **15.0** | **15.8** | **16.7** | **17.1** |
| Same as the last 7 days | 20.2 | 20.7 | 21.0 | 21.1 | 21.2 | 21.3 | 21.4 |
| This model, Mar 2024 to Jun 2026 (average price 82) | 12.5 | 12.9 | 13.2 | 13.9 | 14.6 | 15.5 | 15.9 |
| This model, Jul to Nov 2026 (average price 145) | 18.4 | 19.6 | 20.2 | 20.9 | 22.9 | 24.3 | 24.2 |
| Same as the last 7 days, Jul to Nov 2026 | 29.4 | 30.2 | 31.2 | 31.6 | 31.6 | 31.2 | 31.2 |

- **It beats the benchmark at every horizon and in both periods:** by about a third one
  day ahead, narrowing to about a fifth at seven days.
- **The last five months are harder to estimate.** Average prices rose from 82 to 145
  GBP/MWh, so errors grew in GBP. Relative to the price level they did not: one day ahead
  the error is now about 13% of the price, against 15% before.
- **What limits it:** forecasting residual demand. With perfect knowledge of residual demand
  the error would fall by about 16%; with perfect knowledge of gas, only by 2%.

The forecast model is deliberately simple (a regression on residual demand and gas, refitted
daily on the last 60 days and blended with the recent price) and lives in SQL. Any change to
it goes through a [research bench](research/README.md) that scores candidates on held-out
months and only accepts one that wins there and in both halves of the earlier data.

### The platform

- **Daily runs with no manual steps:** ingest, pipeline refresh and checks run on a
  schedule; failures alert by email.
- **Safe to re-run:** backfills fetch only missing months, and unchanged downloads are
  skipped, so re-running history costs almost nothing.
- **Cost:** about £31 a month ($39 at Databricks' US dollar list prices) of Databricks
  compute for the pipeline and jobs, including a full backfill.

## Data quality and testing

- **Expectations** on every silver view drop or flag bad rows (periods outside 1 to 50,
  missing prices, implausible values).
- **`energy_checks`** fails the run when a required check fails: every table has rows,
  current silver rows are unique on their keys, prices are fresh and within range, and no
  settlement day in the last 30 is incomplete.
- **Tests** run on every pull request:
  - ingestion clients and parsers against recorded API responses;
  - the silver and gold transformations on local Spark ([tests/pipeline](tests/pipeline)),
    covering clock-change days, forecast vintages, the outlook's fallbacks and
    volume-weighted prices;
  - the research bench.

## Deployment

**Infrastructure as code.**

- Terraform ([infra/](infra/)) manages the platform: the Unity Catalog catalogs and grants,
  service principals, the Key Vault and secret scope for API keys, and the SQL warehouse.
  Terraform state is kept in Azure Storage, with versioning on.
- Databricks Asset Bundles ([databricks.yml](databricks.yml)) manage what runs on it: the
  pipeline, jobs, schemas, Volume and dashboard.

**Environments.**

- `dev`, `ci` and `prod` share one workspace (keeping the fixed cost near zero) and are
  isolated by catalog and identity.
- Prod and CI run as their own service principals.

**CI/CD** (GitHub Actions):

```
feature branch --PR--> dev --automatic PR--> main
  lint, tests,         deploy CI copy,        deploy prod,
  validate bundles,    run daily job,         run checks
  validate Terraform   run checks
```

Details: [docs/setup.md](docs/setup.md#cicd-flow).

## Repository layout

```
databricks.yml               bundle: dev, ci and prod targets
resources/                   schemas and Volume, the pipeline, five jobs, the dashboard
src/energy_lakehouse/        ingestion library, built into a wheel
  sources/  parsers/         one client per source; ENTSO-E XML and ERA5 NetCDF parsers
  landing.py  cli.py         landing files, settle periods, the ingest entry point
  checks.py  backfill.py     data checks job; month planning for backfills
src/pipeline/                bronze.py, silver.py, gold.py (Lakeflow Declarative Pipeline)
sql/                         week-ahead report and backtest, dashboard and cost queries
dashboards/                  AI/BI dashboard as code: build.py generates the .lvdash.json from sql/
research/                    model bench: snapshot, walk-forward scoring, promotion gates
infra/                       Terraform: azure/ (Key Vault, state storage), databricks/ (catalogs, grants, identities, warehouse)
tests/                       pytest; tests/pipeline runs the pipeline on local Spark
docs/                        setup, data dictionary, design decisions, dashboard gallery
.github/workflows/ci.yml     lint, test, validate; deploy CI on dev, prod on main
```

## Documentation

- [Setup and operations](docs/setup.md): accounts, Azure, secrets, service principals,
  deploys, backfills, troubleshooting
- [Infrastructure](infra/README.md): the Terraform stacks and how to work on them
- [Data dictionary](docs/data-dictionary.md): every silver and gold table and column,
  generated from Unity Catalog by `scripts/data_dictionary.py`
- [Design decisions](docs/design-decisions.md): what was chosen, why, and what it costs
- [Dashboard gallery](docs/dashboard.md): screenshots of every page of the dashboard
- [Model research bench](research/README.md): how forecast changes are tested

## Data sources and licences

| Source | Data | Licence or terms |
|---|---|---|
| [Elexon Insights](https://bmrs.elexon.co.uk/api-documentation) | GB prices, demand, generation, forecasts | Elexon BMRS terms (free, no key) |
| [ENTSO-E Transparency](https://transparency.entsoe.eu/) | EU day-ahead prices | ENTSO-E terms (free registration) |
| [National Gas data portal](https://data.nationalgas.com/) | GB gas SAP | National Gas terms |
| [Open-Meteo](https://open-meteo.com/) | Weather forecasts and archived forecasts | CC BY 4.0, non-commercial |
| [Copernicus ERA5](https://cds.climate.copernicus.eu/) | Hourly weather reanalysis | Copernicus licence |
| [FRED](https://fred.stlouisfed.org/) | FX, Henry Hub, EU gas | FRED terms |
| [Yahoo Finance](https://finance.yahoo.com/) via yfinance | Share prices, TTF gas | Personal use only |

The code is released under the [MIT License](LICENSE). The data stays under each
provider's terms above.
