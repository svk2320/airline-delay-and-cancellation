# US Airline Delay & Cancellation Analytics (2014–2018)

![Python](https://img.shields.io/badge/Python-3.11-blue)
![dbt](https://img.shields.io/badge/dbt-core-orange)
![DuckDB](https://img.shields.io/badge/DuckDB-OLAP-yellow)
![Airflow](https://img.shields.io/badge/Airflow-DAG-green)
![Tableau](https://img.shields.io/badge/Tableau-Dashboard-blue)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED)

> End-to-end analytics pipeline on 30M+ US domestic flight records — identifying root causes of delays, benchmarking carrier and airport performance, and surfacing actionable scheduling recommendations.

---

## Project Objective

This project analyzes 30M+ US domestic flight records (2014–2018) to identify the key drivers of flight delays and cancellations across airlines, airports, and time periods.

The objective is to transform raw aviation data into a structured analytics system that enables:

- Identification of systemic delay patterns across carriers and airports
- Quantification of the impact of weather, operational inefficiencies, and network effects
- Statistical validation of whether observed differences in delay performance are significant
- Data-driven recommendations to improve scheduling, reduce delay propagation, and optimize airline operations

The project simulates a real-world airline analytics platform combining data engineering, statistical analysis, and business intelligence to support operational decision-making.

---

## Quick Summary

|                 |                                                                                                             |
| --------------- | ----------------------------------------------------------------------------------------------------------- |
| 📊 **Dataset**  | US domestic flights — January 2014 to December 2018 (BTS)                                                   |
| 🏢 **Scope**    | 30,144,615 flights · 25 carriers (21 in BTS source + 4 added) · 395 airports (379 in BTS source + 16 added) |
| ⚙️ **Stack**    | DuckDB · dbt · Apache Airflow · PostgreSQL · Tableau                                                        |
| 🧠 **Analysis** | Delay causes · seasonality · carrier benchmarking · statistical testing · ML prediction                     |
| 📈 **Output**   | 5-page Tableau dashboard · 21 visualizations · Random Forest delay predictor                                |

---

## 📏 Project Scale

| Metric             | Value      |
| ------------------ | ---------- |
| Flight records     | 30,144,615 |
| Airports           | 379        |
| Airlines           | 21         |
| Raw datasets       | 8          |
| dbt models         | 15+        |
| dbt tests          | 70         |
| Analytical marts   | 6          |
| Tableau pages      | 5          |
| Visualizations     | 21         |
| Analysis notebooks | 5          |

---

## 🏗️ Architecture

```text
   Sources
   (Kaggle · EIA · FRED · Meteostat)
                 │
                 ▼
   DuckDB Raw Layer
   (raw_*)
                 │
                 ▼
   Cleaning Audit
   (clean.py)
                 │
                 ▼
   dbt Staging Layer
   (stg_*)
                 │
                 ▼
   Data Quality Validation
   (assumption_test.py)
                 │
                 ▼
   dbt Star Schema
   (dim_* + fact_flights)
                 │
                 ▼
   dbt Mart Layer
   (mart_*)
                 │
                 ▼
   Feature Validation
   (feature_validation.py)
                 │
                 ▼
   PostgreSQL
   (serving layer)
                 │
                 ▼
   Tableau Desktop
```

**Airflow DAG**

```text
ingest → preprocess → dbt_run → export
```

---

## 📌 Quick Navigation

- 🎯 [What This Project Demonstrates](#-what-this-project-demonstrates)
- 💡 [Key Insights](#-key-insights)
- 📊 [Key Outcomes](#-key-outcomes)
- 🚀 [Impact](#-impact)
- 🖼️ [Dashboard Preview](#-dashboard-preview)
- ▶️ [Pipeline Overview](#-pipeline-overview)
- ⚙️ [Tech Stack](#-tech-stack)
- 📂 [Repository Structure](#-repository-structure)
- 🚀 [Setup](#-setup--running-the-pipeline)
- 📄 [Documentation](#-documentation)
- 🔍 [How to Explore This Project](#-how-to-explore-this-project)

---

## 🎯 What This Project Demonstrates

- Designed and orchestrated an end-to-end analytics pipeline across ingestion, modeling, statistical analysis, and BI delivery
- Built a star schema data model in DuckDB handling 30M+ rows with sub-second aggregation query performance
- Performed statistical validation of delay patterns using ANOVA, chi-square, Mann-Whitney U, and OLS regression
- Trained a Random Forest model achieving MAE = 8.9 minutes and R² = 0.84 for arrival delay prediction
- Delivered a 5-page Tableau dashboard with 21 visualizations covering carrier, airport, time, and weather dimensions

---

> For the business problem, findings, and recommendations, see the [root README](../README.md). This document covers technical implementation only.

---

## 💡 Key Insights

1. **Late-aircraft and carrier delays together account for the majority of delayed minutes** — weather, while dramatic, is a smaller contributor on average across the system.
2. **Friday at 18:00 in June is the single worst combination** for delay risk; Tuesday in October is consistently among the best.
3. **Departure delay predicts arrival delay with r ≈ 0.99** — a flight that departs late almost always arrives late, confirming delay propagation as the dominant mechanism.
4. **Airport geography matters more than airline choice** for weather-related cancellations; Midwest and Northeast hubs cancel at significantly higher rates.
5. **Carrier and month differences are statistically significant** (ANOVA p < 0.05) — these are not random patterns.
6. **Flying on a federal holiday measurably increases delay risk** (Mann-Whitney U p < 0.05).
7. **A small number of hub-to-hub routes account for a disproportionate share of system-wide delays.**

---

## 📊 Key Outcomes

- Built an end-to-end analytics platform processing 30M+ flight records
- Designed a star schema with 8 dimensions, 1 fact table, and 6 analytical marts
- Implemented 70 dbt tests with 100% pass rate
- Orchestrated the pipeline using Apache Airflow in Docker
- Delivered a 5-page Tableau dashboard with 21 visualizations
- Trained a Random Forest model achieving R² = 0.84 and MAE = 8.9 minutes

---

## 🚀 Impact

This project simulates a real airline analytics platform used for operational decision-making, enabling:

- **Delay reduction strategies** — identifying carriers and routes with disproportionate late-aircraft cascades
- **Carrier benchmarking** — statistically validated ranking of all 21 carriers by on-time rate and delay composition
- **Airport performance monitoring** — flagging highest-delay origin airports for targeted intervention
- **Data-driven scheduling optimization** — evidence for buffer scheduling, first-flight prioritization, and seasonal staffing adjustments

---

> Recommendations are in the [root README](../README.md#so-what-should-operations-actually-do).

---

## 🖼️ Dashboard Preview

The Tableau dashboard covers 5 pages:

![Executive Overview](dashboard/images/01_executive_overview.png)
_01 — Executive Overview: System-wide KPIs, monthly delay trend, top 5 delayed carriers_

![Carrier Analysis](dashboard/images/02_carrier_analysis.png)
_02 — Carrier Analysis: Carrier ranking, delay type breakdown, YoY performance trends_

![Airport Analysis](dashboard/images/03_airport_analysis.png)
_03 — Airport Analysis: Top 10 worst airports, US state delay map, airport detail table_

![Time Analysis](dashboard/images/04_time_analysis.png)
_04 — Time Analysis: Month × day heatmap, seasonal trends, fuel price overlay_

![Delay Deep Dive](dashboard/images/05_delay_deep_dive.png)
_05 — Delay Deep Dive: Distance bucket analysis, weather impact, cancellation by reason_

> Dashboard screenshots: `dashboard/images/` · Full PDF: `dashboard/airline-delay-and-cancellation.pdf`

---

## ▶️ Pipeline Overview

End-to-end pipeline from raw flight, weather, fuel, and economic data through DuckDB, dbt, PostgreSQL, and Tableau.

See Architecture section above for full data flow.

---

## ⚙️ Tech Stack

| Layer           | Tool                                                      |
| --------------- | --------------------------------------------------------- |
| Warehouse       | DuckDB (primary OLAP), PostgreSQL (Tableau serving layer) |
| Transformations | dbt-core + dbt-duckdb 1.8.0                               |
| Orchestration   | Apache Airflow (Docker)                                   |
| Analysis        | Python 3.11, Jupyter Lab                                  |
| Visualization   | Tableau Desktop                                           |
| Environment     | Conda, Docker + Docker Compose                            |

Full design rationale → [`docs/architecture_report.md`](docs/architecture_report.md)

---

## 🧠 Skills Demonstrated

- Designing end-to-end analytics pipelines (multi-source ingestion → dimensional modeling → BI)
- Building star schema data models for large-scale datasets (30M+ rows, 8 dimensions, 6 aggregated marts)
- Performing statistical analysis for operational decision-making (ANOVA, chi-square, Mann-Whitney U, OLS)
- Training ML models for delay prediction (Random Forest R² = 0.84, MAE = 8.9 min)
- Orchestrating batch pipelines with Airflow inside Docker
- Optimizing BI performance using pre-aggregated marts (Tableau reads thousands of rows, never millions)

---

## 📂 Repository Structure

```
airline-delay-and-cancellation/
│
├── data/
│   ├── airline.duckdb            ← Primary OLAP warehouse
│   └── raw/
│       ├── on_time/              ← flights_2014.csv → flights_2018.csv (BTS)
│       ├── weather/              ← Meteostat yearly parquet + stations JSON.GZ
│       ├── generated/            ← dim_date, dim_holiday, dim_weather CSVs
│       ├── airports.csv · carriers.csv · jet_fuel_prices.csv
│       └── fred_unemployment.csv · fred_cpi.csv · fred_consumer_sentiment.csv
│
├── src/
│   ├── config.py                 ← DuckDB / PostgreSQL connection helpers
│   ├── ingest/load_raw.py        ← All raw sources → DuckDB
│   ├── generate/                 ← dim_date, dim_holiday, dim_weather generators
│   ├── preprocess/clean.py       ← Row count audit (before/after)
│   ├── validation/assumption_test.py  ← 34 business rule tests → JSON log
│   ├── features/feature_validation.py ← Post-dbt enrichment coverage checks
│   └── export/export_to_postgres.py   ← DuckDB → Parquet → PostgreSQL COPY
│
├── dbt/airline/
│   ├── models/
│   │   ├── staging/              ← stg_flights, stg_airports, stg_carriers
│   │   └── marts/                ← 8 dims + fact_flights + 6 aggregated marts
│   └── tests/                    ← 4 custom data tests (70 total — all passing)
│
├── airflow/dags/airline_pipeline.py   ← 4-task orchestration DAG
│
├── notebooks/
│   ├── 00_explore.ipynb → 02_cleaning.ipynb   ← Profiling and cleaning
│   └── 03_delay_analysis.ipynb → 07_statistical_analysis.ipynb ← Full analysis
│
├── dashboard/                    ← Tableau .twb, .hyper extract, PDF, screenshots
├── docs/
│   ├── requirements.md           ← Stakeholder ask and scope agreed before analysis began
│   ├── technical_overview.md     ← This document
│   ├── architecture_report.md
│   ├── data_dictionary_report.md
│   ├── data_quality_report.md
│   └── business_insights_report.md
├── Dockerfile · docker-compose.yml  ← Airflow runtime
├── Makefile                      ← Pipeline command shortcuts
└── environment.yml               ← Conda environment
```

---

## 🚀 Setup & Running the Pipeline

**Prerequisites:** Python 3.11 (Miniconda) · PostgreSQL 15 · Docker + Docker Compose · Tableau Desktop

### Quick start (manual)

```bash
git clone https://github.com/svk2503/airline-delay-and-cancellation.git
cd airline-delay-and-cancellation
conda env create -f environment.yml
conda activate airline-delay-and-cancellation
cp .env.example .env          # add DB credentials
make generate-all             # generate dim_date, dim_holiday, dim_weather
make ingest                   # load all raw sources into DuckDB
make preprocess && make validate
cd dbt/airline && dbt run && dbt test
make export                   # export marts to PostgreSQL
make jupyter                  # launch analysis notebooks
```

### Via Airflow (Docker)

```bash
docker compose build
docker compose up airflow-init
docker compose up -d
# Open http://localhost:8080 (admin / admin) and trigger airline_pipeline DAG
```

Full setup guide → [`docs/setup.md`](docs/setup.md)

**Key make commands:** `make test-db` · `make generate-all` · `make ingest` · `make validate` · `make export` · `make jupyter`

---

## 📄 Documentation

| Document                                               | Description                                                                           |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| [Requirements](docs/requirements.md)                   | Stakeholder ask, scope boundaries, and success criteria defined before analysis began |
| [Architecture](docs/architecture_report.md)            | End-to-end data flow, star schema diagram, design decisions                           |
| [Data Dictionary](docs/data_dictionary_report.md)      | Every column across raw, staging, dim, fact, and mart tables                          |
| [Data Quality](docs/data_quality_report.md)            | Null analysis, cleaning rules, 34 assumption test results, known issues               |
| [Business Questions](docs/business_insights_report.md) | 21 analytical findings mapped to notebooks and statistical tests                      |

---

## 🔍 How to Explore This Project

1. **Start with Key Insights** — business findings at a glance
2. **Read `docs/business_insights_report.md`** — 21 findings with statistical evidence and interpretation
3. **Open `notebooks/03` → `07`** — full delay, airport, carrier, time, and statistical analysis
4. **Review `dbt/airline/models/`** — staging and mart modeling logic
5. **Open the Tableau dashboard** (`dashboard/airline-delay-and-cancellation.twb`) — final BI output

---

## Data Sources

| Dataset                                 | Source                                                                                                                |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| BTS On-Time Flight Data                 | [Kaggle — yuanyuwendymu](https://www.kaggle.com/datasets/yuanyuwendymu/airline-delay-and-cancellation-data-2009-2018) |
| Airport & Carrier Lookup                | [Row Zero](https://rowzero.com/datasets/us-flights-dataset)                                                           |
| Jet Fuel Spot Prices                    | [U.S. EIA](https://www.eia.gov/dnav/pet/hist/EER_EPJK_PF4_RGC_DPGw.htm)                                               |
| Unemployment / CPI / Consumer Sentiment | [FRED](https://fred.stlouisfed.org) — UNRATE, CPIAUCSL, UMCSENT                                                       |
| Weather Data                            | [Meteostat Bulk Data](https://dev.meteostat.net/data)                                                                 |

---

## Lessons Learned

- **DuckDB is genuinely competitive with cloud warehouses for single-machine analytical workloads** — 30M rows, aggregation queries in seconds, no server required
- **Pre-aggregating to mart tables before connecting a BI tool eliminates the biggest source of dashboard slowness** — Tableau reads thousands of rows, never millions
- **dbt's separation of staging and marts keeps lineage clear** — all transforms are testable and version-controlled; Python scripts stay as observability-only
- **Median and percentile metrics tell a more honest story than averages** for right-skewed delay data
- **Designing KPIs before building dashboards** produces more coherent visualizations than building charts first and labeling them later

---

<details>
<summary>🔧 Extension Opportunities</summary>

- Real-time delay monitoring via BTS live feed integration
- Predictive delay forecasting using ARIMA or gradient boosting on historical patterns
- Weather API integration for forward-looking risk scoring by route and date
- Route optimization analysis — identifying systematic underperformers for schedule restructuring
- Incremental Airflow pipeline runs instead of full-replace export on each execution

</details>

---

## Notes on Repository Scope

This repository contains the dbt models, notebooks, and full documentation for this project.

The following are intentionally excluded from this public repository:

- **Pipeline scripts** (`src/ingest`, `src/preprocess`, `src/validation`, `src/export`, `src/generate`) — kept private; the logic, design decisions, and results they produce are fully documented in [`docs/architecture_report.md`](docs/architecture_report.md) and [`docs/data_quality_report.md`](docs/data_quality_report.md)
- **Raw data files** (`data/raw/`, `data/airline.duckdb`) — not committed due to file size and third-party data redistribution terms (BTS, EIA, FRED, Meteostat)
- **Local environment credentials** (`.env`) — never committed for security
- **Airflow orchestration internals** (`airflow/plugins/`) — kept private

The dbt models, all 8 analysis notebooks, and every business/technical finding are fully available in this repository.
