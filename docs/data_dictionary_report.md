# Data Dictionary

**Project:** Airline On-Time Performance Analytics  
**Period:** 2014 – 2018  
**Warehouse:** DuckDB  
**Pipeline:** dbt (staging → dims → fact → marts)

**Refresh Frequency:** Historical dataset (2014–2018) — no incremental refresh

---

## Source Systems

| System                                    | Description                                                |
| ----------------------------------------- | ---------------------------------------------------------- |
| BTS (Bureau of Transportation Statistics) | On-time flight records (`raw_flights`)                     |
| EIA (Energy Information Administration)   | Daily jet fuel spot prices (`raw_fuel_prices`)             |
| FRED (Federal Reserve Economic Data)      | Monthly unemployment, CPI, consumer sentiment              |
| Meteostat                                 | Daily weather observations per airport (`raw_dim_weather`) |

---

## Data Flow

```
Raw Sources (BTS, EIA, FRED, Meteostat)
          ↓
  src/ingestion/   →   Raw Tables (DuckDB)
          ↓
  dbt Staging Models   →   stg_* Tables
          ↓
  dbt Dimension Models →   dim_* Tables
          ↓
  dbt Fact Model       →   fact_flights
          ↓
  dbt Mart Models      →   mart_* Tables
          ↓
  Power BI Dashboard
```

---

## 1. Raw Sources

These tables are loaded as-is by `src/ingestion/`. No transformations applied.

| Table                         | Source File                            | Rows (approx) | Description                                                                              |
| ----------------------------- | -------------------------------------- | ------------- | ---------------------------------------------------------------------------------------- |
| `raw_flights`                 | `data/raw/on_time/flights_YYYY.csv`    | ~30M          | BTS on-time flight records, 2014–2018                                                    |
| `raw_airports`                | `data/raw/airports.csv`                | 379           | Airport lookup — code, name, city, state (16 more added manually in staging → 395 total) |
| `raw_carriers`                | `data/raw/carriers.csv`                | 21            | Airline carrier lookup — code, name (4 more added manually in staging → 25 total)        |
| `raw_fuel_prices`             | `data/raw/jet_fuel_prices.csv`         | ~1,300        | EIA daily jet fuel spot price (Gulf Coast)                                               |
| `raw_fred_unemployment`       | `data/raw/fred_unemployment.csv`       | 60            | FRED monthly US unemployment rate (UNRATE)                                               |
| `raw_fred_cpi`                | `data/raw/fred_cpi.csv`                | 60            | FRED monthly CPI (CPIAUCSL)                                                              |
| `raw_fred_consumer_sentiment` | `data/raw/fred_consumer_sentiment.csv` | 60            | FRED monthly consumer sentiment (UMCSENT)                                                |
| `raw_dim_date`                | `data/raw/generated/dim_date.csv`      | 1,826         | Generated calendar spine, 2014-01-01 to 2018-12-31                                       |
| `raw_dim_holiday`             | `data/raw/generated/dim_holiday.csv`   | ~50           | US federal holidays, 2014–2018                                                           |
| `raw_dim_weather`             | `data/raw/generated/dim_weather.csv`   | ~700K         | Daily weather per airport (Meteostat parquet)                                            |

### raw_flights — Key Columns

| Column                | Type    | Description                                            |
| --------------------- | ------- | ------------------------------------------------------ |
| `FL_DATE`             | date    | Flight date                                            |
| `OP_CARRIER`          | varchar | Carrier IATA code (e.g. `AA`, `DL`)                    |
| `OP_CARRIER_FL_NUM`   | int     | Flight number                                          |
| `ORIGIN`              | varchar | Origin airport IATA code                               |
| `DEST`                | varchar | Destination airport IATA code                          |
| `CRS_DEP_TIME`        | int     | Scheduled departure time (HHMM)                        |
| `CRS_ARR_TIME`        | int     | Scheduled arrival time (HHMM)                          |
| `CRS_ELAPSED_TIME`    | float   | Scheduled flight duration (minutes)                    |
| `DEP_TIME`            | float   | Actual departure time (HHMM); null if cancelled        |
| `ARR_TIME`            | float   | Actual arrival time (HHMM); null if cancelled          |
| `ACTUAL_ELAPSED_TIME` | float   | Actual flight duration (minutes)                       |
| `AIR_TIME`            | float   | Time in the air (minutes)                              |
| `TAXI_OUT`            | float   | Taxi-out time (minutes)                                |
| `TAXI_IN`             | float   | Taxi-in time (minutes)                                 |
| `DEP_DELAY`           | float   | Departure delay (minutes); negative = early            |
| `ARR_DELAY`           | float   | Arrival delay (minutes); negative = early              |
| `CARRIER_DELAY`       | float   | Delay attributed to carrier (minutes)                  |
| `WEATHER_DELAY`       | float   | Delay attributed to weather (minutes)                  |
| `NAS_DELAY`           | float   | Delay attributed to National Airspace System (minutes) |
| `SECURITY_DELAY`      | float   | Delay attributed to security (minutes)                 |
| `LATE_AIRCRAFT_DELAY` | float   | Delay due to late incoming aircraft (minutes)          |
| `CANCELLED`           | int     | `1` = cancelled, `0` = not cancelled                   |
| `CANCELLATION_CODE`   | varchar | `A`=Carrier, `B`=Weather, `C`=NAS, `D`=Security        |
| `DIVERTED`            | int     | `1` = diverted, `0` = not diverted                     |
| `DISTANCE`            | float   | Route distance (miles)                                 |
| `source_year`         | int     | Year the record was ingested from (2014–2018)          |

---

## 2. Staging Layer

Staging models standardize column names, apply business rules, and filter invalid records. Built by dbt in `models/staging/`.

### stg_flights

**Purpose:** Standardize flight records and apply core business rules.

**Key Transformations:**

- Rename all BTS columns to snake_case
- Cast `CANCELLED` and `DIVERTED` int flags to boolean
- Filter out rows where `DISTANCE <= 0` or `CRS_ELAPSED_TIME` is null/zero
- Null-coalesce `actual_dep_time` and `actual_arr_time` to `null` when flight is cancelled
- Derive `is_on_time` flag: `arr_delay_min <= 15 → true`

### stg_airports

**Purpose:** Clean airport lookup with manually patched missing records.

**Key Transformations:**

- Rename columns to snake_case
- 16 airports missing from the source CSV are manually added via `UNION ALL` (e.g. `CEC`, `EFD`, `YNG`)

### stg_carriers

**Purpose:** Clean carrier lookup with manually patched missing records.

**Key Transformations:**

- Rename columns to snake_case
- 4 carriers missing from source (`EV`, `FL`, `US`, `VX`) are manually added

---

## 3. Dimension Tables

Built by dbt dimension models in `models/dimensions/` and used to enrich `fact_flights`.

### dim_airport

**Grain:** One row per airport.

**Primary Key:** `airport_key`

| Column         | Type    | Notes                             |
| -------------- | ------- | --------------------------------- |
| `airport_key`  | int     | Surrogate key (from `airport_id`) |
| `airport_code` | varchar | IATA code — unique, not null      |
| `airport_name` | varchar | Full name                         |
| `city`         | varchar | City                              |
| `state_code`   | varchar | State abbreviation                |
| `state_name`   | varchar | Full state name                   |

### dim_carrier

**Grain:** One row per carrier.

**Primary Key:** `carrier_key`

| Column         | Type    | Notes                        |
| -------------- | ------- | ---------------------------- |
| `carrier_key`  | int     | Surrogate key (row_number)   |
| `carrier_code` | varchar | IATA code — unique, not null |
| `airline_name` | varchar | Full airline name            |

### dim_date

**Grain:** One row per calendar date (2014-01-01 to 2018-12-31).

**Primary Key:** `date_key`

| Column         | Type    | Notes                               |
| -------------- | ------- | ----------------------------------- |
| `date_key`     | int     | YYYYMMDD integer — unique, not null |
| `date`         | date    | Full calendar date                  |
| `year`         | int     | 2014–2018                           |
| `quarter`      | int     | 1–4                                 |
| `month`        | int     | 1–12                                |
| `month_name`   | varchar | e.g. `January`                      |
| `month_abbr`   | varchar | e.g. `Jan`                          |
| `month_year`   | varchar | e.g. `Jan-2014`                     |
| `day`          | int     | Day of month (1–31)                 |
| `day_of_week`  | int     | 0=Monday, 6=Sunday                  |
| `day_name`     | varchar | e.g. `Monday`                       |
| `is_weekend`   | int     | `1` if Saturday or Sunday, else `0` |
| `week_of_year` | int     | ISO week number (1–53)              |

### dim_distance_bucket

**Grain:** One row per distance category. Static lookup — 3 rows only.

**Primary Key:** `distance_bucket_key`

| Column                | Type    | Notes                          |
| --------------------- | ------- | ------------------------------ |
| `distance_bucket_key` | int     | 1=SHORT, 2=MEDIUM, 3=LONG      |
| `bucket_name`         | varchar | `SHORT`, `MEDIUM`, or `LONG`   |
| `min_distance`        | int     | Lower bound (miles, inclusive) |
| `max_distance`        | int     | Upper bound (miles, inclusive) |

**Bucket definitions:**

| Bucket | Range           |
| ------ | --------------- |
| SHORT  | 0–499 miles     |
| MEDIUM | 500–1,500 miles |
| LONG   | >1,500 miles    |

### dim_economy

**Grain:** One row per month.

**Primary Key:** `(year, month)`

Monthly economic indicators joined from three FRED series.

| Column               | Type  | Notes                                            |
| -------------------- | ----- | ------------------------------------------------ |
| `date`               | date  | First day of the month                           |
| `year`               | int   | 2014–2018                                        |
| `month`              | int   | 1–12                                             |
| `unemployment_rate`  | float | US unemployment rate (%) — UNRATE                |
| `cpi`                | float | Consumer Price Index — CPIAUCSL                  |
| `consumer_sentiment` | float | University of Michigan sentiment index — UMCSENT |

### dim_fuel_price

**Grain:** One row per trade date.

**Primary Key:** `date`

Daily jet fuel prices from EIA (Gulf Coast spot price).

| Column                      | Type  | Notes                   |
| --------------------------- | ----- | ----------------------- |
| `date`                      | date  | Trade date              |
| `year`                      | int   | 2014–2018               |
| `month`                     | int   | 1–12                    |
| `jet_fuel_price_per_gallon` | float | Price in USD per gallon |

> **Note:** Weekends and federal holidays have no price — NULLs are expected when joining to `fact_flights` on those dates.

### dim_holiday

**Grain:** One row per federal holiday date.

**Primary Key:** `holiday_key`

US federal holidays generated via the Python `holidays` library.

| Column         | Type    | Notes                                         |
| -------------- | ------- | --------------------------------------------- |
| `holiday_key`  | int     | Surrogate key (row_number)                    |
| `date`         | date    | Holiday date                                  |
| `year`         | int     | 2014–2018                                     |
| `month`        | int     | 1–12                                          |
| `holiday_name` | varchar | e.g. `Christmas Day`, `Thanksgiving`          |
| `is_holiday`   | int     | Always `1` (table only contains holiday rows) |

### dim_weather

**Grain:** One row per airport per date.

**Primary Key:** `(airport_code, date)`

Daily weather per airport from Meteostat parquet files. Joined via ICAO → IATA mapping.

| Column             | Type    | Notes                                    |
| ------------------ | ------- | ---------------------------------------- |
| `airport_code`     | varchar | IATA airport code                        |
| `date`             | date    | Observation date                         |
| `temp_min_c`       | float   | Daily minimum temperature (°C)           |
| `temp_max_c`       | float   | Daily maximum temperature (°C)           |
| `temp_avg_c`       | float   | Derived: `(temp_min_c + temp_max_c) / 2` |
| `precipitation_mm` | float   | Daily precipitation (mm)                 |
| `wind_speed_kmh`   | float   | Average wind speed (km/h)                |

> **Note:** Not all airports have weather station matches. Unmatched airports will have NULLs on weather columns after joining.

---

## 4. Fact Table

Built by dbt in `models/facts/`.

### fact_flights

**Grain:** One row per flight.

**Primary Key:** `flight_id`

**Foreign Keys:**

| Foreign Key           | References                                |
| --------------------- | ----------------------------------------- |
| `date_key`            | `dim_date.date_key`                       |
| `carrier_key`         | `dim_carrier.carrier_key`                 |
| `origin_airport_key`  | `dim_airport.airport_key`                 |
| `dest_airport_key`    | `dim_airport.airport_key`                 |
| `distance_bucket_key` | `dim_distance_bucket.distance_bucket_key` |

| Column                    | Type    | Notes                                            |
| ------------------------- | ------- | ------------------------------------------------ |
| `flight_id`               | varchar | Natural key: `flight_date_carriercode_flightnum` |
| `date_key`                | int     | FK → `dim_date.date_key`                         |
| `carrier_key`             | int     | FK → `dim_carrier.carrier_key`                   |
| `origin_airport_key`      | int     | FK → `dim_airport.airport_key`                   |
| `dest_airport_key`        | int     | FK → `dim_airport.airport_key`                   |
| `distance_bucket_key`     | int     | FK → `dim_distance_bucket.distance_bucket_key`   |
| `flight_date`             | date    |                                                  |
| `carrier_code`            | varchar |                                                  |
| `flight_num`              | int     |                                                  |
| `origin_airport_code`     | varchar |                                                  |
| `dest_airport_code`       | varchar |                                                  |
| `distance_miles`          | float   |                                                  |
| `scheduled_dep_time`      | int     | HHMM format                                      |
| `scheduled_arr_time`      | int     | HHMM format                                      |
| `scheduled_elapsed_min`   | float   |                                                  |
| `actual_dep_time`         | float   | Null if cancelled                                |
| `actual_arr_time`         | float   | Null if cancelled                                |
| `actual_elapsed_min`      | float   |                                                  |
| `air_time_min`            | float   |                                                  |
| `taxi_out_min`            | float   |                                                  |
| `taxi_in_min`             | float   |                                                  |
| `dep_delay_min`           | float   | Negative = early departure                       |
| `arr_delay_min`           | float   | Negative = early arrival                         |
| `carrier_delay_min`       | float   | Component delay; null if no delay                |
| `weather_delay_min`       | float   | Component delay; null if no delay                |
| `nas_delay_min`           | float   | Component delay; null if no delay                |
| `security_delay_min`      | float   | Component delay; null if no delay                |
| `late_aircraft_delay_min` | float   | Component delay; null if no delay                |
| `is_cancelled`            | boolean |                                                  |
| `cancellation_code`       | varchar | `A`/`B`/`C`/`D`; null if not cancelled           |
| `is_diverted`             | boolean |                                                  |
| `is_on_time`              | boolean | `arr_delay_min <= 15` → `true`                   |
| `source_year`             | int     | Year of source file (2014–2018)                  |

---

## 5. Mart Tables

Pre-aggregated analytical views. Built by dbt in `models/marts/`.

### mart_airline_performance

**Grain:** One row per carrier per month.

Monthly KPIs per carrier. Enriched with fuel price and economic indicators.

| Column                    | Type    | Description                                |
| ------------------------- | ------- | ------------------------------------------ |
| `airline_name`            | varchar | Full airline name                          |
| `carrier_code`            | varchar | IATA carrier code                          |
| `year`                    | int     |                                            |
| `month`                   | int     |                                            |
| `total_flights`           | int     | Total flight count                         |
| `total_cancelled`         | int     |                                            |
| `total_diverted`          | int     |                                            |
| `total_on_time`           | int     | Flights with `arr_delay_min <= 15`         |
| `avg_dep_delay`           | float   | Average departure delay (minutes)          |
| `avg_arr_delay`           | float   | Average arrival delay (minutes)            |
| `avg_carrier_delay`       | float   | Average carrier-attributed delay (minutes) |
| `avg_weather_delay`       | float   | Average weather delay (minutes)            |
| `avg_nas_delay`           | float   | Average NAS delay (minutes)                |
| `avg_late_aircraft_delay` | float   | Average late aircraft delay (minutes)      |
| `delay_rate_pct`          | float   | % of flights with `arr_delay > 15 min`     |
| `cancellation_rate_pct`   | float   | % of flights cancelled                     |
| `on_time_rate_pct`        | float   | % of flights on time                       |
| `avg_fuel_price`          | float   | Avg jet fuel price that month (USD/gallon) |
| `avg_unemployment_rate`   | float   | Avg US unemployment rate that month (%)    |

### mart_airport_performance

**Grain:** One row per airport per month.

Monthly KPIs per origin airport.

| Column                  | Type    | Description                            |
| ----------------------- | ------- | -------------------------------------- |
| `airport_code`          | varchar | IATA airport code                      |
| `airport_name`          | varchar |                                        |
| `city`                  | varchar |                                        |
| `state_code`            | varchar |                                        |
| `year`                  | int     |                                        |
| `month`                 | int     |                                        |
| `total_flights`         | int     |                                        |
| `total_cancelled`       | int     |                                        |
| `total_on_time`         | int     |                                        |
| `avg_dep_delay`         | float   | Average departure delay (minutes)      |
| `avg_arr_delay`         | float   | Average arrival delay (minutes)        |
| `avg_weather_delay`     | float   |                                        |
| `avg_carrier_delay`     | float   |                                        |
| `avg_nas_delay`         | float   |                                        |
| `delay_rate_pct`        | float   | % of flights with `arr_delay > 15 min` |
| `cancellation_rate_pct` | float   |                                        |
| `on_time_rate_pct`      | float   |                                        |

### mart_monthly_trends

**Grain:** One row per year per month per day-of-week.

Time-series KPIs at month/year/day-of-week level. Enriched with fuel, economy, and holiday data.

| Column                    | Type  | Description                              |
| ------------------------- | ----- | ---------------------------------------- |
| `year`                    | int   |                                          |
| `month`                   | int   |                                          |
| `quarter`                 | int   |                                          |
| `day_of_week`             | int   | 0=Monday, 6=Sunday                       |
| `total_flights`           | int   |                                          |
| `total_cancelled`         | int   |                                          |
| `total_on_time`           | int   |                                          |
| `avg_dep_delay`           | float |                                          |
| `avg_arr_delay`           | float |                                          |
| `avg_weather_delay`       | float |                                          |
| `avg_carrier_delay`       | float |                                          |
| `avg_nas_delay`           | float |                                          |
| `avg_late_aircraft_delay` | float |                                          |
| `delay_rate_pct`          | float |                                          |
| `cancellation_rate_pct`   | float |                                          |
| `avg_fuel_price`          | float |                                          |
| `avg_unemployment_rate`   | float |                                          |
| `avg_cpi`                 | float |                                          |
| `avg_consumer_sentiment`  | float |                                          |
| `holiday_count`           | int   | Number of federal holidays in that month |

### mart_weather_impact

**Grain:** One row per airport per month per weather delay category.

Weather delay category analysis per airport and month.

| Column                   | Type    | Description          |
| ------------------------ | ------- | -------------------- |
| `year`                   | int     |                      |
| `month`                  | int     |                      |
| `origin_airport_code`    | varchar |                      |
| `weather_delay_category` | varchar | See categories below |
| `total_flights`          | int     |                      |
| `total_cancelled`        | int     |                      |
| `avg_arr_delay`          | float   |                      |
| `avg_weather_delay`      | float   |                      |
| `avg_precipitation_mm`   | float   | From `dim_weather`   |
| `avg_wind_speed_kmh`     | float   | From `dim_weather`   |
| `avg_temp_min_c`         | float   | From `dim_weather`   |
| `avg_temp_max_c`         | float   | From `dim_weather`   |

**Weather delay categories (accepted values):**

| Category               | Rule                            |
| ---------------------- | ------------------------------- |
| `Severe (>60 min)`     | `weather_delay_min > 60`        |
| `Moderate (15–60 min)` | `weather_delay_min > 15`        |
| `Minor (1–15 min)`     | `weather_delay_min > 0`         |
| `No Weather Delay`     | `weather_delay_min = 0` or null |

### mart_cancellation_analysis

**Grain:** One row per carrier per airport per month per day-of-week per cancellation reason.

Cancellation breakdown by reason, carrier, airport, and month.

| Column                  | Type    | Description                |
| ----------------------- | ------- | -------------------------- |
| `year`                  | int     |                            |
| `month`                 | int     |                            |
| `quarter`               | int     |                            |
| `day_of_week`           | int     |                            |
| `carrier_code`          | varchar |                            |
| `airline_name`          | varchar |                            |
| `origin_airport_code`   | varchar |                            |
| `origin_airport_name`   | varchar |                            |
| `origin_state`          | varchar |                            |
| `cancellation_reason`   | varchar | See reasons below          |
| `is_holiday`            | varchar | `Holiday` or `Non-Holiday` |
| `total_flights`         | int     |                            |
| `total_cancelled`       | int     |                            |
| `cancellation_rate_pct` | float   |                            |

**Cancellation reasons (accepted values):**

| Value           | Source Code | Meaning                                     |
| --------------- | ----------- | ------------------------------------------- |
| `Carrier`       | `A`         | Airline-caused (maintenance, crew, etc.)    |
| `Weather`       | `B`         | Weather conditions                          |
| `NAS`           | `C`         | National Airspace System (ATC, airport ops) |
| `Security`      | `D`         | Security incident                           |
| `Not Cancelled` | null        | Flight was not cancelled                    |

### mart_distance_analysis

**Grain:** One row per carrier per year per distance bucket.

Delay and cancellation analysis by distance bucket and carrier.

| Column                    | Type    | Description                  |
| ------------------------- | ------- | ---------------------------- |
| `distance_bucket`         | varchar | `SHORT`, `MEDIUM`, or `LONG` |
| `min_distance`            | int     | Bucket lower bound (miles)   |
| `max_distance`            | int     | Bucket upper bound (miles)   |
| `year`                    | int     |                              |
| `carrier_code`            | varchar |                              |
| `airline_name`            | varchar |                              |
| `total_flights`           | int     |                              |
| `total_cancelled`         | int     |                              |
| `total_on_time`           | int     |                              |
| `avg_dep_delay`           | float   |                              |
| `avg_arr_delay`           | float   |                              |
| `avg_carrier_delay`       | float   |                              |
| `avg_weather_delay`       | float   |                              |
| `avg_nas_delay`           | float   |                              |
| `avg_late_aircraft_delay` | float   |                              |
| `delay_rate_pct`          | float   |                              |
| `cancellation_rate_pct`   | float   |                              |
| `on_time_rate_pct`        | float   |                              |

---

## 6. Field Glossary

| Term                          | Definition                                                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `arr_delay_min`               | Arrival delay in minutes. Negative = arrived early. Null = cancelled.                                         |
| `dep_delay_min`               | Departure delay in minutes. Negative = departed early.                                                        |
| `is_on_time`                  | `true` if `arr_delay_min <= 15`. The BTS standard threshold.                                                  |
| `delay_rate_pct`              | Percentage of flights where `arr_delay_min > 15`.                                                             |
| `cancellation_rate_pct`       | Cancelled flights ÷ total flights × 100.                                                                      |
| `on_time_rate_pct`            | On-time flights ÷ total flights × 100.                                                                        |
| `NAS`                         | National Airspace System — delays caused by air traffic control, airport operations, or heavy traffic volume. |
| `CRS`                         | Computer Reservation System — prefix for all scheduled (planned) values.                                      |
| `distance_bucket`             | Categorical grouping of route distance: SHORT (0–499 mi), MEDIUM (500–1,500 mi), LONG (>1,500 mi).            |
| `source_year`                 | The calendar year of the source CSV file. Matches `year(flight_date)` in most cases.                          |
| `carrier_key` / `airport_key` | Surrogate integer keys used for star schema joins. Not stable across re-runs.                                 |
| `IATA code`                   | 3-letter airport or 2-letter carrier code assigned by the International Air Transport Association.            |
| `ICAO code`                   | 4-letter airport code. Derived as `"K" + IATA` for continental US airports (exceptions for AK, HI, PR).       |
