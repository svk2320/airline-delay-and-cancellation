# Architecture — US Airline Delay & Cancellation Analytics

> **US Domestic Flights 2014–2018 · End-to-End Analytics Pipeline**
> Stack: Python · DuckDB · dbt · PostgreSQL · Apache Airflow · Tableau

---

## Architecture Diagram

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

## Architecture Highlights

- 30M+ flight records across 5 years (2014–2018)
- DuckDB as the primary analytical warehouse
- dbt-managed star schema (8 dimensions + 1 fact table)
- Apache Airflow orchestration inside Docker
- 70 passing dbt tests — zero failures
- PostgreSQL serving layer for Tableau connectivity
- Tableau dashboard with 21 sheets across 5 pages
- Fully reproducible via Docker + Conda

---

## Architecture Summary

Raw airline, weather, economic, and fuel-price datasets are ingested into DuckDB and transformed through a dbt-managed star schema. Aggregated marts are exported to PostgreSQL for Tableau consumption, while analytical notebooks query DuckDB directly. Apache Airflow orchestrates the end-to-end workflow.

---

## Architecture Principles

- **Single source of truth** — DuckDB is the canonical warehouse for all raw, staging, and mart data
- **Transformations owned exclusively by dbt** — Python scripts are observability-only and never write to the warehouse
- **Analytical marts optimized for BI consumption** — pre-aggregated at the right grain for each dashboard page
- **Idempotent pipeline execution** — every run produces the same output regardless of prior state
- **Separation between warehouse and serving layer** — DuckDB for computation, PostgreSQL for Tableau connectivity
- **Reproducible environment** — Conda `environment.yml` + Docker Compose pin all dependencies

---

## Overview

This project is a full end-to-end data analytics pipeline covering 30M+ US domestic flight records from 2014 to 2018. Raw data from multiple sources is ingested into DuckDB, transformed through a dbt-managed star schema, exported to PostgreSQL, analyzed in Jupyter notebooks, and visualized in a Tableau dashboard. The pipeline is orchestrated by Apache Airflow running inside Docker.

---

## Tech Stack

| Layer            | Tool                    | Version | Role                                                       |
| ---------------- | ----------------------- | ------- | ---------------------------------------------------------- |
| Language         | Python                  | 3.11    | Ingestion, generation, preprocessing, export               |
| Warehouse        | DuckDB                  | 1.3.x   | Primary OLAP warehouse for all transformation and analysis |
| Transformation   | dbt-core + dbt-duckdb   | 1.8.0   | Staging and mart layer                                     |
| Serving DB       | PostgreSQL              | 15      | Tableau serving layer                                      |
| Orchestration    | Apache Airflow          | 2.10.x  | Pipeline DAG                                               |
| Containerization | Docker + Docker Compose | —       | Airflow runtime                                            |
| Analysis         | Jupyter Lab             | —       | Exploratory and statistical notebooks                      |
| Visualization    | Tableau Desktop         | —       | Final dashboard (5 pages)                                  |
| Environment      | Conda                   | —       | Local development                                          |

---

## Scale

| Metric          | Value     |
| --------------- | --------- |
| Flight Records  | 30.1M     |
| Airports        | 395       |
| Carriers        | 25        |
| Weather Records | 566K      |
| Years Covered   | 2014–2018 |
| Final Fact Rows | ~30M      |
| Mart Tables     | 6         |

---

## Pipeline Performance

| Stage                | Runtime |
| -------------------- | ------- |
| Ingestion            | ~4 min  |
| dbt Build            | ~2 min  |
| Export to PostgreSQL | ~1 min  |
| Total Pipeline       | ~7 min  |

---

## Data Quality Results

| Check                | Result                            |
| -------------------- | --------------------------------- |
| Null Primary Keys    | 0                                 |
| Duplicate Flights    | 0                                 |
| Invalid Distances    | 0                                 |
| Broken FK References | 0                                 |
| dbt Tests Passed     | 70                                |
| Assumption Tests     | 14 Pass / 6 Warn (all documented) |

---

## Data Modeling Strategy

The warehouse follows a layered analytics architecture:

| Layer              | Tables                   | Description                                                    |
| ------------------ | ------------------------ | -------------------------------------------------------------- |
| Raw Layer          | `raw_*`                  | Raw ingested data — no transformations                         |
| Staging Layer      | `stg_*`                  | Cleaned, renamed, type-cast staging views                      |
| Dimensional Layer  | `dim_*` + `fact_flights` | Star schema — conformed dimensions and flight-level fact table |
| Presentation Layer | `mart_*`                 | Pre-aggregated tables optimized for BI consumption             |

---

## High-Level Data Flow

```
External Sources
  (Kaggle, EIA, FRED, Meteostat)
         │
         ▼
  data/raw/          ← Raw CSVs, Parquet, JSON.GZ
         │
         │  src/ingest/load_raw.py
         ▼
     DuckDB          ← raw_* tables (Raw Layer · 30M+ rows)
         │
         │  dbt staging layer
         ▼
     DuckDB          ← stg_* views (Staging Layer · cleaned, renamed)
         │
         │  dbt marts layer
         ▼
     DuckDB          ← dim_* + fact_flights (Dimensional Layer · star schema)
         │            ← mart_* tables (Presentation Layer · pre-aggregated)
         │
         │  src/export/export_to_postgres.py
         ▼
   PostgreSQL         ← dim_* + mart_* tables (serving layer)
         │             Note: PostgreSQL exists because Tableau provides more stable
         │             connectivity and extract workflows with PostgreSQL than with
         │             local DuckDB files.
         ▼
  Tableau Desktop     ← 5-page dashboard (Extract mode → .hyper file)
```

---

## Data Sources

| Source                              | Format                     | Tables Created              | Notes                                                      |
| ----------------------------------- | -------------------------- | --------------------------- | ---------------------------------------------------------- |
| Kaggle — BTS On-Time data           | CSV (yearly)               | raw_flights                 | 30,144,615 rows across 5 years                             |
| Kaggle — Airport lookup             | CSV                        | raw_airports                | 395 airports; 16 missing codes added manually in staging   |
| Kaggle — Carrier lookup             | CSV                        | raw_carriers                | 21 carriers; 4 missing codes (mergers) added manually      |
| EIA — Jet fuel spot prices          | CSV                        | raw_fuel_prices             | 1,255 daily records; aggregated to monthly in dbt          |
| FRED — Unemployment (UNRATE)        | CSV                        | raw_fred_unemployment       | 60 monthly records                                         |
| FRED — CPI (CPIAUCSL)               | CSV                        | raw_fred_cpi                | 60 monthly records                                         |
| FRED — Consumer Sentiment (UMCSENT) | CSV                        | raw_fred_consumer_sentiment | 60 monthly records                                         |
| Meteostat bulk data                 | Parquet (yearly) + JSON.GZ | raw_dim_weather (generated) | 566,396 rows; 320 of 395 airports matched via ICAO mapping |
| Generated — dim_date.py             | CSV                        | raw_dim_date                | 1,826 rows (2014-01-01 → 2018-12-31)                       |
| Generated — dim_holiday.py          | CSV                        | raw_dim_holiday             | 55 rows (11 US federal holidays × 5 years)                 |

---

## Ingestion Layer (`src/ingest/load_raw.py`)

Flight CSVs are loaded using **DuckDB's native CSV reader** (`read_csv_auto`) rather than pandas. This streams 30M rows directly into DuckDB without loading them into Python memory. All other sources (small lookup files) are loaded via pandas.

The trailing empty column (`Unnamed: 27`) in flight CSVs is excluded during ingestion via DuckDB's `EXCLUDE` clause.

Raw tables follow the naming convention `raw_*`. No transformations happen at this stage.

---

## Reference Data Generation (`src/generate/`)

Three reference dimensions cannot be downloaded directly — they are generated by Python scripts before ingestion:

| Script           | Output            | Logic                                                                                                                                                        |
| ---------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `dim_date.py`    | `dim_date.csv`    | Generates one row per calendar date 2014–2018 with time parts, week numbers, weekend flag                                                                    |
| `dim_holiday.py` | `dim_holiday.csv` | Uses the `holidays` Python library to enumerate US federal holidays per year                                                                                 |
| `dim_weather.py` | `dim_weather.csv` | Reads Meteostat parquet files, maps airport IATA codes to ICAO station IDs (e.g. ATL → KATL), joins with station metadata, outputs daily weather per airport |

IATA → ICAO mapping rules for US airports:

| Region         | Prefix | Example     |
| -------------- | ------ | ----------- |
| Continental US | K      | ATL → KATL  |
| Alaska         | PA     | ANC → PANC  |
| Hawaii         | PH     | HNL → PHNL  |
| Puerto Rico    | TJ     | SJU → TJSJU |

320 of 395 airports were matched via ICAO conversion. The remaining 59 airports are primarily small regional facilities lacking usable Meteostat station mappings and represent less than 2% of total flights. Unmatched airports have NULL weather columns in `fact_flights` after joining.

---

## dbt Transformation Layer

All transformations live in dbt. Python scripts are observability-only (profiling, validation, testing) — they do not transform data.

### Materialization Strategy

| Layer                 | Materialization | Reason                                                |
| --------------------- | --------------- | ----------------------------------------------------- |
| Staging               | View            | No storage cost; always reads from raw tables         |
| Dimensions            | Table           | Materialized for fast join lookups                    |
| fact_flights          | Table           | 30M rows — must be materialized for query performance |
| mart\_\* (aggregated) | Table           | Pre-aggregated for Tableau; never flight-level        |

### Staging Layer

Three staging models clean and standardize the raw tables. No business logic — only renaming, type casting, filtering, and null handling.

| Model        | Source       | Key Changes                                                                                                                                                          |
| ------------ | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| stg_flights  | raw_flights  | Renamed all columns to snake_case; cast CANCELLED/DIVERTED to boolean; filtered DISTANCE ≤ 0 and null CRS_ELAPSED_TIME; nulled actual_dep_time for cancelled flights |
| stg_airports | raw_airports | Renamed columns; added 16 missing regional airports manually                                                                                                         |
| stg_carriers | raw_carriers | Renamed columns; added 4 missing carriers (EV, FL, US, VX — all mergers/acquisitions)                                                                                |

### Marts Layer — Star Schema

```
                    dim_date
                        |
dim_airport ──── fact_flights ──── dim_carrier
(origin/dest)           |
                        |
                dim_distance_bucket

Enrichment dimensions (joined in mart models only):

dim_weather     — airport_code + date
dim_holiday     — date
dim_fuel_price  — year + month (aggregated from daily)
dim_economy     — year + month
```

**Dimension tables:**

| Model               | Rows    | Grain                                   | Key                 |
| ------------------- | ------- | --------------------------------------- | ------------------- |
| dim_airport         | 395     | One row per airport                     | airport_code        |
| dim_carrier         | 25      | One row per carrier                     | carrier_code        |
| dim_date            | 1,826   | One row per calendar date               | date_key (YYYYMMDD) |
| dim_distance_bucket | 3       | SHORT / MEDIUM / LONG                   | distance_bucket_key |
| dim_holiday         | 55      | One row per US federal holiday per year | holiday_key         |
| dim_weather         | 566,396 | One row per airport per day             | airport_code + date |
| dim_fuel_price      | 1,255   | One row per trading day                 | date                |
| dim_economy         | 60      | One row per month                       | year + month        |

**Fact table:**

| Model        | Rows | Grain              | Build Time  |
| ------------ | ---- | ------------------ | ----------- |
| fact_flights | ~30M | One row per flight | ~79 seconds |

`fact_flights` holds all flight-level metrics and foreign keys to all dimension tables. It does not join enrichment dimensions directly — those joins happen in mart models only.

**Aggregated mart tables (Tableau layer):**

| Model                      | Grain                                                               | Business Question                                                         |
| -------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| mart_airline_performance   | carrier × year × month                                              | How does each airline perform on delays, cancellations, and on-time rate? |
| mart_airport_performance   | airport × year × month                                              | Which airports have the worst delays and cancellation rates?              |
| mart_monthly_trends        | year × month × quarter × day_of_week                                | How do delays trend over time by month, quarter, and day of week?         |
| mart_weather_impact        | airport × year × month × weather_delay_category                     | How does weather severity affect delays and cancellations?                |
| mart_cancellation_analysis | carrier × airport × year × month × cancellation_reason × is_holiday | Why are flights cancelled — and does the holiday period matter?           |
| mart_distance_analysis     | distance_bucket × carrier × year                                    | Do longer flights delay more than shorter ones?                           |

`mart_delay_analysis` is a legacy row-level model (~30M rows) retained for lineage traceability. It is not connected to Tableau.

### dbt Tests

70 tests in total across schema tests and custom data tests, all passing (PASS=70, WARN=0, ERROR=0).

**Schema tests** (`staging.yml`, `marts.yml`): not_null and unique constraints on all primary and foreign keys; accepted_values tests on categorical columns (weather_delay_category, cancellation_reason, is_holiday, distance_bucket).

**Custom data tests** (`dbt/airline/tests/`):

| Test                                 | Logic                                                  |
| ------------------------------------ | ------------------------------------------------------ |
| assert_distance_positive             | No rows where distance_miles ≤ 0                       |
| assert_cancelled_no_arr_delay        | Cancelled flights have NULL arr_delay                  |
| assert_carrier_referential_integrity | All carrier codes in fact_flights exist in dim_carrier |
| assert_airport_referential_integrity | All origin codes in fact_flights exist in dim_airport  |

---

## Validation Layer (`src/validation/`, `src/features/`)

Two Python scripts sit between ingestion and dbt as an observability layer:

**assumption_test.py** — runs 34 business rule tests against DuckDB and saves results to `logs/assumption_tests/run_YYYY_MM_DD_HHMM.json`. Final result: PASS=14, FAIL=0, WARN=6 (all warnings documented and accepted — extreme delays kept as real events, BTS quirks nulled in staging).

**feature_validation.py** — verifies that dbt-built features joined correctly: distance bucket coverage, on-time flag distribution, weather enrichment coverage (320 airports), fuel price coverage (71.31% — trading days only), and economy coverage (100%).

Neither script transforms data. All transforms are owned by dbt.

---

## Export Layer (`src/export/export_to_postgres.py`)

DuckDB mart tables are exported to PostgreSQL to serve Tableau. The export uses a two-step approach to keep RAM flat:

```
DuckDB mart table
    ↓  COPY TO (columnar streaming)
Parquet file (data/processed/)
    ↓  COPY FROM STDIN via psycopg2
PostgreSQL table
```

Tables are auto-discovered by prefix: `dim_*` and `mart_*` are exported; `raw_*`, `stg_*`, and `fact_*` are skipped. Small dimension tables use pandas `to_sql`; large tables (≥ 1M rows) use the Parquet COPY path.

On re-runs, existing Parquet files are reused to skip the DuckDB write step. PostgreSQL tables are fully replaced on each run (`if_exists="replace"`), which is appropriate for this fixed 2014–2018 dataset.

---

## Orchestration — Airflow DAG

File: `airflow/dags/airline_pipeline.py`

The full pipeline runs as a single 4-task DAG:

```
ingest → preprocess → dbt_run → export
```

| Task       | Script                           | What it does                                         |
| ---------- | -------------------------------- | ---------------------------------------------------- |
| ingest     | src/ingest/load_raw.py           | Loads all raw sources into DuckDB                    |
| preprocess | src/preprocess/clean.py          | Generates before/after audit log                     |
| dbt_run    | `dbt run`                        | Builds all staging, dimension, fact, and mart models |
| export     | src/export/export_to_postgres.py | Exports DuckDB mart tables to PostgreSQL             |

Airflow runs inside Docker (custom image built from `Dockerfile`). The DuckDB file, dbt project, and Python source are mounted as volumes into the container — no data is copied into the image itself.

**Docker services:**

| Service             | Memory Limit | Purpose                      |
| ------------------- | ------------ | ---------------------------- |
| airflow-webserver   | 2GB          | Airflow UI (port 8080)       |
| airflow-scheduler   | 2GB          | Executes DAG tasks           |
| postgres (metadata) | 512MB        | Airflow internal metadata DB |

The export task connects to a PostgreSQL serving database separate from the Airflow metadata database.

---

## Analysis Layer (`notebooks/`)

Five analytical notebooks query DuckDB directly (not PostgreSQL) for performance:

| Notebook                      | Focus                                                                    |
| ----------------------------- | ------------------------------------------------------------------------ |
| 03_delay_analysis.ipynb       | YoY delay trends, delay type breakdown, economic correlations            |
| 04_airport_analysis.ipynb     | Worst/best airports, state-level performance, delay-prone routes         |
| 05_carrier_analysis.ipynb     | Carrier rankings, delay type stacks, YoY trends                          |
| 06_time_analysis.ipynb        | Monthly/weekly seasonality, holiday effect, distance vs delay            |
| 07_statistical_analysis.ipynb | ANOVA, chi-square, Mann-Whitney U, time series decomposition, regression |

All notebooks use `duckdb.connect("../data/airline.duckdb")` and query the mart tables.

---

## Visualization Layer (Tableau)

The dashboard connects to PostgreSQL in Extract mode, pulling all mart data into a `.hyper` file at build time. This means PostgreSQL does not need to be running when the workbook is opened or published.

**Data model in Tableau:**

```
mart_monthly_trends (root)
    ├── mart_airline_performance  (year + month)
    │       └── dim_carrier       (carrier_code)
    ├── mart_airport_performance  (year + month)
    │       └── dim_airport       (airport_code)
    ├── mart_weather_impact       (year + month)
    ├── mart_cancellation_analysis (year + month)
    └── mart_distance_analysis    (year only)
```

**Dashboard pages:**

| Page                    | Mart(s) Used                                                                                 |
| ----------------------- | -------------------------------------------------------------------------------------------- |
| D1 — Executive Overview | mart_monthly_trends, mart_airline_performance                                                |
| D2 — Carrier Analysis   | mart_airline_performance, mart_cancellation_analysis                                         |
| D3 — Airport Analysis   | mart_airport_performance                                                                     |
| D4 — Time Analysis      | mart_monthly_trends                                                                          |
| D5 — Delay Deep Dive    | mart_distance_analysis, mart_cancellation_analysis, mart_weather_impact, mart_monthly_trends |

Total: 21 sheets across 5 dashboards.

---

## Non-Functional Characteristics

- **Reproducible** — identical results on every run from the same raw inputs
- **Idempotent** — re-running any stage does not produce duplicate or corrupt data
- **Modular** — each pipeline stage (ingest, transform, export) is independently executable
- **Testable** — dbt owns all transforms; 70 schema + custom tests validate correctness
- **Local-first** — entire stack runs on a laptop without cloud dependencies
- **Memory efficient** — DuckDB streams 30M rows without loading into Python memory; Parquet COPY keeps export RAM flat

---

## Running the Pipeline

```bash
# Run each stage individually
make generate   # Generate reference CSVs (dim_date, dim_holiday, dim_weather)
make ingest     # Load all raw sources into DuckDB
make dbt        # Run dbt build (staging → dims → fact → marts)
make validate   # Run assumption tests and feature validation
make export     # Export mart tables to PostgreSQL
```

Or run the full pipeline via Airflow in Docker:

```bash
docker compose up
```

The Airflow DAG (`airline_pipeline`) runs all four stages in sequence: `ingest → preprocess → dbt_run → export`.

---

## Key Design Decisions

**DuckDB as the primary warehouse.** DuckDB handles 30M row analytical workloads on a laptop without a server process. PostgreSQL is used only as a serving layer for Tableau and would be replaced by an in-process DuckDB connection in a production setup.

**Parquet staging for the export.** Direct pandas `to_sql` on a 30M row table would require 4–6GB of Python memory. The Parquet + PostgreSQL COPY approach keeps RAM flat by processing one chunk at a time.

**Aggregated marts instead of row-level Tableau connections.** Tableau connecting to a 30M row table produces slow dashboards and complex in-tool calculations. The 6 aggregated mart tables are pre-computed at the right grain for each dashboard page — Tableau only reads thousands of rows, never millions.

**dbt owns all transforms; Python owns observability.** Profiling, assumption testing, and feature validation scripts read from DuckDB but never write to it. This keeps the transformation lineage entirely in dbt, which is testable, version-controlled, and reproducible.

**`flight_id` natural key — 3-part composite.** `fact_flights` uses `flight_date || carrier_code || flight_num` as its natural key to avoid the cost of a `row_number()` surrogate key across 30M rows. This key is not guaranteed to be globally unique — the same flight number can operate multiple legs on the same day (e.g. AA 100 JFK→LAX and AA 100 LAX→JFK). A `unique` dbt test is intentionally omitted on `flight_id` for this reason. All analytical queries in the mart layer aggregate at a grain where this does not cause double-counting. If strict row-level uniqueness is required, the key should be extended to include `origin_airport_code` and `dest_airport_code`.

**Extract mode in Tableau.** Live connections to a localhost PostgreSQL cannot be published to Tableau Public. Extract mode embeds the mart data in the `.hyper` file, so the workbook is fully self-contained for sharing and publishing.

---

## Repository Structure

```
airline-delay-and-cancellation/
│
├── .env                        ← DB connection config (DuckDB path, PostgreSQL creds)
├── Makefile                    ← Command shortcuts for all pipeline steps
├── Dockerfile                  ← Custom Airflow image with all Python dependencies
├── docker-compose.yml          ← Airflow webserver + scheduler + metadata PostgreSQL
├── requirements.txt            ← pip dependencies
├── environment.yml             ← Conda environment definition
│
├── data/
│   ├── airline.duckdb          ← Primary warehouse (all raw, staging, and mart tables)
│   └── raw/
│       ├── on_time/            ← flights_2014.csv → flights_2018.csv (Kaggle)
│       ├── weather/            ← Meteostat yearly parquet files + stations JSON.GZ
│       ├── generated/          ← Python-generated CSVs (dim_date, dim_holiday, dim_weather)
│       ├── airports.csv        ← Airport lookup (Kaggle)
│       ├── carriers.csv        ← Carrier lookup (Kaggle)
│       ├── jet_fuel_prices.csv ← EIA daily Gulf Coast jet fuel spot prices
│       ├── fred_unemployment.csv
│       ├── fred_cpi.csv
│       └── fred_consumer_sentiment.csv
│
├── src/
│   ├── config.py               ← get_duckdb_conn() and get_pg_engine()
│   ├── ingest/load_raw.py      ← Loads all raw sources into DuckDB
│   ├── generate/
│   │   ├── dim_date.py         ← Generates dim_date.csv (1,826 rows)
│   │   ├── dim_holiday.py      ← Generates dim_holiday.csv (55 rows)
│   │   └── dim_weather.py      ← Matches Meteostat parquet → dim_weather.csv (566,396 rows)
│   ├── preprocess/clean.py     ← Before/after row count audit (no transforms — dbt owns those)
│   ├── validation/assumption_test.py  ← Business rule tests, saves JSON log to logs/
│   ├── features/feature_validation.py ← Post-dbt feature coverage and distribution checks
│   └── export/export_to_postgres.py   ← DuckDB → Parquet → PostgreSQL COPY bulk load
│
├── dbt/airline/
│   ├── dbt_project.yml         ← Staging: view | Marts: table
│   ├── models/
│   │   ├── staging/            ← stg_flights, stg_airports, stg_carriers
│   │   └── marts/              ← 8 dims + fact_flights + 6 aggregated mart tables
│   └── tests/                  ← 4 custom data tests (referential integrity, distance, cancellation)
│
├── airflow/
│   ├── dags/airline_pipeline.py ← 4-task DAG: ingest → preprocess → dbt_run → export
│   └── plugins/hooks/
│
├── notebooks/
│   ├── 00_explore.ipynb        ← Schema exploration, null analysis, distributions
│   ├── 01_profile.ipynb        ← Deep column profiling
│   ├── 02_cleaning.ipynb       ← Cleaning rule documentation
│   ├── 03_delay_analysis.ipynb ← Delay trends, type breakdown
│   ├── 04_airport_analysis.ipynb
│   ├── 05_carrier_analysis.ipynb
│   ├── 06_time_analysis.ipynb
│   └── 07_statistical_analysis.ipynb ← Hypothesis tests, regression, time series
│
├── logs/
│   └── assumption_tests/       ← JSON run logs from validation/assumption_test.py
│
└── dashboard/
    ├── airline-delay-and-cancellation.twb  ← Tableau workbook
    ├── airline-delay-and-cancellation.pdf  ← dashboard pdf file
    └── *.hyper                             ← Extracted data (PostgreSQL → Tableau)
```
