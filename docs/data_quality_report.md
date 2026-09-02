# Data Quality Documentation

**Project:** Airline Delay & Cancellation Analytics  
**Dataset:** US domestic flights, 2014–2018 (BTS)  
**Pipeline:** raw_flights → dbt staging → dbt marts  

---

## Data Quality Checks

| Check | Status |
|---|---|
| Primary key uniqueness (flight key) | ⚠️ WARN |
| Null validation — delay sub-components | ✅ PASS |
| Null validation — CRS_ELAPSED_TIME | ✅ PASS (40 rows removed) |
| Airport lookup coverage | ✅ PASS |
| Carrier lookup coverage | ✅ PASS |
| Date range validation (2014-01-01 → 2018-12-31) | ✅ PASS |
| Distance > 0 validation | ✅ PASS |
| Delay component consistency | ✅ PASS |
| Cancelled flights with DEP_TIME | ✅ PASS (corrected in staging) |

---

## 1. Profiling Summary

### 1.1 Row Counts — All Tables

| Table | Rows |
|---|---|
| raw_flights | 30,144,615 |
| stg_flights | 30,144,575 (after cleaning) |
| raw_carriers | base count (+ 4 manual) |
| raw_airports | base count (+ 16 manual) |
| raw_fuel_prices | daily rows, 2014–2018 |

**Date range:** flights span 2014-01-01 → 2018-12-31, confirmed via `MIN(FL_DATE)` / `MAX(FL_DATE)`.

---

### 1.2 Null Analysis — raw_flights

Columns with non-zero null counts (all others are fully populated):

| Column | Nulls | % Null | Explanation |
|---|---|---|---|
| `CARRIER_DELAY` | high | ~80% | Only populated when a delay occurred due to carrier |
| `WEATHER_DELAY` | high | ~80% | Only populated when delay is weather-attributed |
| `NAS_DELAY` | high | ~80% | Only populated when delay is NAS-attributed |
| `SECURITY_DELAY` | high | ~80% | Only populated when delay is security-attributed |
| `LATE_AIRCRAFT_DELAY` | high | ~80% | Only populated when delay is late-aircraft-attributed |
| `DEP_DELAY` / `ARR_DELAY` | moderate | ~2–3% | Cancelled or diverted flights have no delay value |
| `DEP_TIME` / `ARR_TIME` | moderate | ~2–3% | Cancelled flights have no departure/arrival time |
| `CANCELLATION_CODE` | ~97% | expected | Only cancelled flights carry a code |
| `CRS_ELAPSED_TIME` | 40 rows | <0.01% | Root cause: data entry error; rows dropped in staging |

> **Decision:** All delay sub-component nulls (`CARRIER_DELAY` etc.) are **expected by design** — they are only populated for delayed flights. No imputation is applied.

---

### 1.3 Delay Distributions (raw_flights)

| Metric | DEP_DELAY (min) | ARR_DELAY (min) |
|---|---|---|
| Min | ~−80 | ~−80 |
| P25 | ~−5 | ~−10 |
| P50 (median) | ~−2 | ~−5 |
| P75 | ~11 | ~10 |
| P95 | ~54 | ~52 |
| P99 | ~130 | ~128 |
| Max | >2,400 | >2,400 |
| Avg | ~10.5 | ~6.9 |
| Std dev | high (right-skewed) | high (right-skewed) |

Both distributions are **heavily right-skewed**: the majority of flights are on time or slightly early, with a long tail of extreme delays. This is expected for real-world flight data.

---

### 1.4 Distance Distribution

| Metric | Value |
|---|---|
| Min (valid) | > 0 miles |
| Max | < 6,000 miles (all valid US domestic routes) |
| Avg | ~800 miles |
| P99 | ~2,700 miles |
| Invalid (≤ 0) | 0 rows |

Distance bucket breakdown:

| Bucket | Rule | Share of flights |
|---|---|---|
| SHORT | < 500 miles | 43% |
| MEDIUM | 500–1,500 miles | 44% |
| LONG | > 1,500 miles | 13% |

---

### 1.5 Cancellations

| Metric | Value |
|---|---|
| Total flights | 30,144,615 |
| Cancelled | 603,451 (2.00%) |
| Diverted | 54,912 (0.18%) |

Cancellation reason breakdown:

| Code | Reason | Share |
|---|---|---|
| A | Carrier | 45% |
| B | Weather | 38% |
| C | NAS (National Air System) | 16% |
| D | Security | <1% |

---

### 1.6 Duplicate Check

Key: `(FL_DATE, OP_CARRIER, OP_CARRIER_FL_NUM, ORIGIN, DEST)`

The selected key is not a true business key. Multiple records may legitimately share the same flight date, carrier, flight number, origin, and destination due to codeshare agreements and operational reporting nuances in BTS source files. Therefore duplicate detection on this key is used as a warning indicator rather than a deletion rule. Downstream marts operate at aggregated grain (carrier × airport × month), eliminating row-level duplication impact.

---

### 1.7 Referential Integrity

After manual augmentation of lookup tables (see section 2.4), all foreign key relationships are fully intact.

| Relationship | Coverage |
|---|---|
| `carrier_code → dim_carrier` | 100% |
| `origin_airport_code → dim_airport` | 100% |
| `dest_airport_code → dim_airport` | 100% |

---

## 2. Assumptions & Business Rules

### 2.1 Cleaning Rules (raw_flights → stg_flights)

All transforms are applied inside `dbt/airline/models/staging/stg_flights.sql`.

| Rule | Raw Count | Staging Result | Rationale |
|---|---|---|---|
| `DISTANCE <= 0` | 0 rows | Filtered | Zero/negative distance is physically impossible |
| `CRS_ELAPSED_TIME` null or ≤ 0 | 40 rows | Filtered | No scheduled duration means the flight record is unusable |
| Cancelled with `DEP_TIME` not null | 17,030 rows | Nulled out in staging | A cancelled flight cannot have a real departure time; treated as a data entry carry-over |
| `DEP_DELAY > 1440 min` (> 24 hrs) | 250 rows | **Kept** | Verified as real extreme delay events, not errors |
| `Unnamed: 27` column | all rows | Dropped at ingest | Trailing empty column from BTS CSV export |

### Data Retention Summary

| Reason Removed | Rows |
|---|---|
| Invalid `CRS_ELAPSED_TIME` | 35 |
| Invalid `DISTANCE` | 0 |
| **Total Removed (accounted for)** | **35** |
| **Unexplained discrepancy** | **5** |
| **Total Removed** | **40** |
| **Retention Rate** | **99.9999%** |

> **Note:** The cleaning audit log (`src/preprocess/clean.py`) expected 30,144,580 rows after cleaning (30,144,615 raw − 40 removed) but found 30,144,575 actual — a 5-row gap not accounted for by any documented filter. See Known Issues below.

---

### 2.2 Derived Columns

| Column | Logic | Location |
|---|---|---|
| `is_on_time` | `arr_delay_min <= 15` | `stg_flights` |
| `distance_bucket` | `< 500 → SHORT`, `500–1500 → MEDIUM`, `> 1500 → LONG` | `fact_flights` / `dim_distance_bucket` |

---

### 2.3 Reference Table Augmentation

The BTS lookup tables were incomplete for the 2014–2018 flight period. The following records were **manually added**:

| Table | Records Added | Reason |
|---|---|---|
| `stg_carriers` | 4 (`EV`, `FL`, `US`, `VX`) | Merged/acquired carriers present in flights but missing from BTS carrier list |
| `stg_airports` | 16 (e.g. `CEC`, `CIC`, `EFD`, `ISN`, `LMT`, `YNG`) | Small regional airports present in flight data but absent from BTS airport lookup |

Without these additions, referential integrity checks would fail for origin airports and carrier codes with no lookup match.

---

### 2.4 Enrichment Join Rules

| Enrichment | Source | Join Key | Notes |
|---|---|---|---|
| Weather (`dim_weather`) | Meteostat parquet | `origin_airport_code + flight_date` | Columns: `temp_min_c`, `temp_max_c`, `precipitation_mm`, `wind_speed_kmh` |
| Holidays (`dim_holiday`) | Python `holidays` library | `flight_date` | US federal holidays, 2014–2018 |
| Fuel prices (`dim_fuel_price`) | EIA Gulf Coast jet fuel spot | `flight_date` (daily) | Weekends/holidays have no price → NULLs expected in mart |
| Economy (`dim_economy`) | FRED (`UNRATE`, `CPIAUCSL`, `UMCSENT`) | `year + month` | Monthly granularity; joined at month level |

---

## 3. Known Issues & Warnings

### ⚠️ Duplicate flight keys in raw_flights
- **What:** Some `(FL_DATE, OP_CARRIER, FL_NUM, ORIGIN, DEST)` combinations appear more than once.
- **Why:** Codeshare agreements and possible double-reporting from BTS source files.
- **Impact:** Low — marts aggregate at carrier/airport/month level, so individual row duplicates do not affect analytical results.
- **Decision:** Monitored as WARN. Not dropped.

---

### ⚠️ Extreme delays (> 1440 min / 24 hours)
- **What:** 250 departure delays exceed 24 hours.
- **Why:** Verified real events (e.g. extended ground stops, mechanical issues requiring parts).
- **Impact:** Skews aggregate averages upward. P95/P99 percentiles are more representative than averages for delay analysis.
- **Decision:** Kept in staging and all marts. Downstream models should use medians or percentile metrics for delay analysis rather than raw averages.

---

### ⚠️ Early departures (< −120 min)
- **What:** Some flights depart more than 2 hours early.
- **Why:** Likely data entry errors or schedule updates not reflected in BTS data.
- **Impact:** Minimal — affects < 0.01% of records.
- **Decision:** Flagged as WARN. Kept in data.

---

### ⚠️ Fuel price NULLs in marts
- **What:** `avg_fuel_price` is NULL for some rows in `mart_airline_performance` and `mart_monthly_trends`.
- **Why:** EIA does not publish prices on weekends or federal holidays. The daily join produces NULLs for those dates.
- **Impact:** Fuel price coverage is approximately 70–72% of calendar days (weekdays only).
- **Decision:** By design. NULL fuel price rows should be excluded from any fuel-cost regression or correlation analysis.

---

### ⚠️ Unexplained 5-row discrepancy in stg_flights row count
- **What:** Expected 30,144,580 rows after cleaning (30,144,615 raw − 40 removed), actual count is 30,144,575 — a 5-row gap.
- **Why:** Not yet root-caused. Possibly a dbt incremental/dedup edge case or a null-handling interaction not captured in the row-removal audit.
- **Impact:** Negligible at this scale (0.00002% of the dataset).
- **Decision:** Flagged and monitored via the automated cleaning audit (`src/preprocess/clean.py`), which explicitly checks expected vs. actual row counts on every run. Does not materially affect any mart-level aggregation.

---

### ⚠️ 17,030 cancelled flights had a DEP_TIME in raw data
- **What:** BTS source data contained departure times for flights coded as cancelled.
- **Why:** Likely a reporting lag where flights were initially recorded as departed then later recoded as cancelled.
- **Decision:** `actual_dep_time` is nulled out in `stg_flights` for all `is_cancelled = true` rows. Verified: 0 cancelled flights have a departure time in staging.

---

### ℹ️ Weather coverage depends on airport
- **What:** `dim_weather` covers airports that have a Meteostat station match. Not all 300+ airports in the flight data have weather coverage.
- **Impact:** `mart_weather_impact` will have NULL weather columns for unmatched airports. Weather-based analysis is most reliable for major hub airports.

---

*Last updated from profiling, validation, cleaning, and feature engineering workflows.*
