# Business Questions & Analytical Findings

**Project:** Airline Delay & Cancellation Analytics  
**Dataset:** US domestic flights, 2014–2018  
**Notebooks:** 03 Delay Analysis · 04 Airport Analysis · 05 Carrier Analysis · 06 Time Analysis · 07 Statistical Analysis

---

## Core Insights

Before diving into individual questions, three findings recur throughout this analysis and are stated here once:

- **Delay distribution is heavily right-skewed.** The median flight is slightly early; the average is pulled up by a long tail of extreme delays. Median and percentile metrics are more meaningful than raw averages throughout this project.
- **Seasonality dominates temporal variation.** Year-over-year shifts are modest compared to within-year seasonal swings. June/July (summer storms, peak demand) and December/January (winter weather) are consistently the worst periods; September/October consistently the best.
- **Departure delay is the strongest observed predictor of arrival delay, indicating that delay propagation is the dominant mechanism behind late arrivals.** This reflects the delay propagation mechanism — a late departure almost always produces a late arrival. Correlation at the flight level is extremely high, as expected given this causal structure.

---

## Executive Summary

Analysis of ~30.1 million US domestic flights (2014–2018) shows that:

- Approximately 79% of flights arrived within the BTS on-time threshold (≤15 minutes).
- Delay propagation is the primary driver of arrival delays; departure delay is the strongest predictor of arrival performance.
- Seasonal effects dominate long-term trends, with June–July and December–January exhibiting the highest delay and cancellation risk.
- Late-aircraft and carrier delays account for the largest share of delayed minutes, exceeding weather-related delays on average.
- Random Forest modelling achieved MAE = 8.9 minutes and R² = 0.84, significantly outperforming linear regression.

---

## Data Limitations

> These limitations should be considered when interpreting any finding in this report.

- BTS operational data reflects carrier self-reporting, not real-time telemetry; there may be classification noise in delay attribution assigned post-flight.
- Weather data is airport-level, not flight-path-level — en-route weather effects are not captured.
- Fuel price and macroeconomic indicators are aggregated at the monthly level, which limits their predictive resolution.
- Some extreme delay values may reflect reporting artifacts rather than actual operational events.
- Cancellation reason codes are assigned by the carrier and may not be independently verified.

---

## Analysis Scope

- **Flights analyzed:** ~30.1 million
- **Period:** January 2014 – December 2018
- **Geographic coverage:** US domestic flights only
- **Excluded records:**
  - Cancelled flights removed from delay calculations
  - Diverted flights handled separately
- **On-time definition:** Arrival delay ≤ 15 minutes (BTS standard)

---

## Key Metrics

| Metric              | Value      |
| ------------------- | ---------- |
| Flights Analyzed    | 30,144,615 |
| On-Time Rate        | ~79%       |
| Avg Departure Delay | ~10–11 min |
| Avg Arrival Delay   | ~7 min     |
| Cancellation Rate   | ~2%        |
| Diversion Rate      | ~0.18%     |
| Random Forest MAE   | 8.9 min    |
| Random Forest R²    | 0.84       |

---

## Methodology

- Data cleaning performed in dbt staging models.
- Dimensional modelling implemented using star schema design.
- Analytical marts created for delay, cancellation, airport, carrier, and temporal analysis.
- Statistical testing performed using SciPy and Statsmodels.
- Predictive modelling implemented using Scikit-learn.
- Visualizations created in Jupyter Notebook using Matplotlib and Seaborn.

---

## 1. Overall On-Time Performance

_(Notebook 03 — § 1)_

**Question:** What is the overall on-time performance across 2014–2018?

**Finding:** On-time is defined per BTS convention as arrival delay ≤ 15 minutes. The overall on-time rate across the five-year period is approximately 79% (exact figures vary by year; see notebook 03 output for per-year values). Average departure delay is approximately 10–11 minutes; average arrival delay is approximately 7 minutes. The cancellation rate is approximately 2% of all flights; the diversion rate is approximately 0.18%.

**Interpretation:** Roughly 1 in 5 domestic flights does not meet the on-time threshold. Because the delay distribution is right-skewed (see Core Insights), the average overstates the typical passenger experience — most flights are close to schedule, but a small number of severely delayed flights shift the mean upward.

---

## 2. Year-over-Year On-Time Performance

_(Notebook 03 — § 2)_

**Question:** How does on-time performance, average delay, and cancellation rate compare year by year from 2014 to 2018?

**Finding:** Annual aggregates were computed for total flights, on-time percentage, average departure delay, average arrival delay, and cancellation percentage. Year-over-year variation exists but is modest relative to within-year seasonal swings (see Core Insights).

**Interpretation:** No single year stands out as dramatically better or worse. Seasonal patterns within each year are the dominant signal, not year-to-year shifts. This finding motivates the seasonal decomposition in Notebook 07.

---

## 3. What Does the Delay Distribution Look Like?

_(Notebook 03 — § 5)_

**Question:** What does the departure delay distribution look like, and where does the 15-minute on-time threshold sit?

**Finding:** The departure delay distribution peaks just below 0 (slightly early departures are common) with a long right tail extending past 180 minutes. Reference lines at 0 minutes and 15 minutes mark the two analysis thresholds. A sample of 100,000 flights was used for the histogram; the shape is representative of the full dataset.

**Interpretation:** Because the distribution is right-skewed, median and percentile metrics are more informative than mean delay for characterising typical passenger experience. This also has consequences for modelling — ordinary least squares regression assumptions are violated, and residual non-normality is confirmed by Shapiro-Wilk (see Section 21).

---

## 4. Are Delays Correlated with Economic Conditions?

_(Notebook 03 — § 6)_

**Question:** Do macro-economic conditions (fuel price, unemployment) drive delays?

**Finding:** Monthly aggregate data was used to test the relationship between economic indicators and average arrival delay. Scatter plots of unemployment rate vs. average arrival delay and jet fuel price vs. average arrival delay were produced. Pearson correlation results (Notebook 07) show weak correlation for both variables at the monthly aggregate level.

**Interpretation:** Economic conditions are not meaningful short-term predictors of flight delays. Delays are primarily driven by operational factors — weather, air traffic control, late-aircraft cascades — that are largely independent of macroeconomic conditions in the short term. Fuel price may influence long-run network decisions (route reductions, frequency cuts) but does not directly cause individual flight delays. Both variables ranked near the bottom of Random Forest feature importance (see Section 21).

---

## 5. How Have Delays Trended Year Over Year?

_(Notebook 03 — § 3 · Notebook 07 — § 3.3–3.4)_

**Question:** Are delays getting better or worse over time?

**Finding:** A linear trend was estimated on the monthly average arrival delay series across 60 months (2014–2018):

- **Linear trend slope:** +0.012 min/month (slight upward drift, not practically significant)
- **ADF statistic:** −3.45 · **p-value:** 0.01 → series is stationary; differencing is not required before time-series modelling

**Interpretation:** Seasonality is the dominant pattern in the series. There is no dramatic multi-year deterioration or improvement across this period — year-over-year trend is modest relative to seasonal amplitude.

---

## 6. Which Delay Type Dominates?

_(Notebook 03 — § 4)_

**Question:** Which delay type — carrier, weather, NAS, late aircraft — is the biggest driver?

**Finding:** Average delay minutes per type, for delayed flights only:

| Delay Type                | Relative Contribution    |
| ------------------------- | ------------------------ |
| Late Aircraft             | Highest                  |
| Carrier                   | Second                   |
| NAS (National Air System) | Third                    |
| Weather                   | Fourth                   |
| Security                  | Minimal (<1 min average) |

Late aircraft delay and carrier delay together account for the majority of delayed minutes in aggregate.

**Interpretation:** Weather contributes fewer average delay minutes but is responsible for extreme outlier delays during specific periods. Security delay is negligible at system scale. The largest opportunities for operational improvement lie in reducing carrier-caused delays and the propagation cascades that late-aircraft delay represents — not solely in weather mitigation.

---

## 7. Seasonal Pattern — Which Months Are Worst?

_(Notebook 06 — § 1 · Notebook 07 — § 2.5, 3.2)_

**Question:** Which months have the worst delays and cancellations?

**Finding:** June and July consistently show the highest average arrival delays; December and January show elevated delays and the highest cancellation rates. September and October show the lowest average delays and cancellation rates. A one-way ANOVA across the 12 monthly groups confirms seasonal differences are statistically significant (p < 0.05, α = 0.05). Seasonal decomposition of the monthly time series extracts a clear repeating annual pattern.

---

## 8. Which Day of the Week Is Worst?

_(Notebook 06 — § 2–3)_

**Question:** Does the day of the week affect delays?

**Finding:** Friday shows the highest average arrival delay; Saturday and Tuesday show the lowest. Cancellation rates are slightly elevated on Monday and Friday. The month × day-of-week interaction heatmap shows Friday in June/July as the worst combination, and Tuesday in October among the lowest-delay combinations.

**Interpretation:** The Friday effect is consistent with accumulated schedule pressure building across the week — delays compound as the day progresses and as the week progresses.

---

## 9. Do Holidays Affect Flight Performance?

_(Notebook 06 — § 4)_

**Question:** How do holidays affect delays and cancellations?

**Finding:** A Welch t-test and Mann-Whitney U test were both applied to compare holiday versus non-holiday arrival delays on a sample of 50,000 flights. Both tests return p < 0.05, confirming that holiday delays differ statistically significantly from non-holiday delays.

**Interpretation:** The Mann-Whitney U result is the preferred test here because delay data is heavily right-skewed and violates the normality assumption of the t-test. Flying on or around a federal holiday is associated with measurably higher delay risk. Holiday cancellation patterns are further analysed in `mart_cancellation_analysis`.

---

## 10. What Time of Day Has the Most Delays?

_(Notebook 06 — § 6)_

**Question:** Does scheduled departure hour affect delays?

**Finding:** Flights scheduled to depart 06:00–08:00 show the lowest average departure delays. Average delays increase progressively through the day; flights in the 18:00–21:00 window show the highest average departure delays.

**Interpretation:** This pattern reflects delay propagation — a delay at any point in the day ripples forward through the aircraft's subsequent schedule legs. Morning flights depart before substantial propagation has accumulated; evening flights operate at the end of the propagation chain. This is a systemic network effect, not a characteristic of any individual flight.

---

## 11. Does Flight Distance Affect Delays?

_(Notebook 06 — § 5)_

**Question:** Do longer flights delay more?

**Finding:**

| Distance Bucket | Rule            | Avg Arrival Delay | On-Time % |
| --------------- | --------------- | ----------------- | --------- |
| SHORT           | < 500 miles     | Lower             | Higher    |
| MEDIUM          | 500–1,500 miles | Moderate          | Moderate  |
| LONG            | > 1,500 miles   | Higher            | Lower     |

**Interpretation:** Longer flights accumulate more delay in absolute minutes but have more opportunity to recover airborne time. Short-haul flights carry less buffer to absorb a delayed departure. The relationship between distance and delay is non-linear — the distance bucket is a meaningful feature for prediction (see Section 21), but the mechanism differs by bucket.

---

## 12. Which Airports Have the Worst Departure Delays?

_(Notebook 04 — § 1, 4)_

**Question:** Which origin airports have the worst departure delays?

**Finding:** Analysis was filtered to airports with more than 10,000 departures to exclude low-volume outliers. The airports with the highest average departure delays were:

1. **ORD** — Chicago O'Hare International
2. **EWR** — Newark Liberty International
3. **LGA** — LaGuardia Airport (New York)
4. **JFK** — John F. Kennedy International
5. **MDW** — Chicago Midway International

These airports cluster around the Northeast corridor (high airspace congestion) and Chicago (combined weather exposure and traffic volume). State-level aggregation confirms that states with major hub airports (IL, NY, NJ) show higher average delays than states dominated by smaller regional airports.

---

## 13. Which Airports Have the Best On-Time Performance?

_(Notebook 04 — § 2)_

**Question:** Which airports lead on on-time arrival?

**Finding:** The top airports by on-time arrival percentage (filtered to more than 10,000 flights) include:

1. **SAN** — San Diego International
2. **SEA** — Seattle-Tacoma International
3. **PDX** — Portland International
4. **HNL** — Daniel K. Inouye International (Honolulu)
5. **SLC** — Salt Lake City International

High-performing airports tend to be mid-sized facilities with lower congestion and limited exposure to winter weather corridors.

---

## 14. Which Airports Have the Highest Cancellation Rates?

_(Notebook 04 — § 3)_

**Question:** Which airports cancel the most flights?

**Finding:** Airports in the Midwest and Northeast show the highest cancellation rates, consistent with winter weather exposure. The top airports by cancellation rate (filtered to more than 10,000 flights) include:

1. **ORD** — Chicago O'Hare International
2. **EWR** — Newark Liberty International
3. **MDW** — Chicago Midway International
4. **BOS** — Boston Logan International
5. **LGA** — LaGuardia Airport

Some smaller regional airports also show elevated cancellation rates due to limited aircraft and crew redundancy.

---

## 15. Which Routes Are Most Delay-Prone?

_(Notebook 04 — § 5)_

**Question:** Which city-pair routes suffer the most delays?

**Finding:** Routes were filtered to more than 1,000 flights to ensure statistical stability. The most delay-prone routes include:

1. **ORD → EWR** (Chicago O'Hare → Newark)
2. **LGA → ORD** (LaGuardia → Chicago O'Hare)
3. **EWR → SFO** (Newark → San Francisco)
4. **JFK → SFO** (JFK → San Francisco)
5. **ORD → LGA** (Chicago O'Hare → LaGuardia)

On-time percentage on the worst routes can be 15–20 percentage points below the system average. These routes concentrate around congested hub-to-hub pairs and routes passing through weather-exposed airspace.

---

## 16. Which Airlines Have the Best and Worst On-Time Performance?

_(Notebook 05 — § 1–2)_

**Question:** Which carriers perform best and worst?

**Finding:** Carrier on-time performance ranked across all flights, 2014–2018:

**Top performers:**

1. Alaska Airlines (AS)
2. Hawaiian Airlines (HA)
3. Delta Air Lines (DL)

**Lowest performers:**

1. Frontier Airlines (F9)
2. Spirit Airlines (NK)
3. American Eagle / Envoy Air (MQ)

A one-way ANOVA confirms carrier delay differences are statistically significant (p < 0.05). Tukey HSD post-hoc testing identifies which specific carrier pairs differ significantly from each other. These differences may reflect variations in network structure, hub concentration, fleet utilization, and operational practices.

---

## 17. How Does Delay Type Differ by Carrier?

_(Notebook 05 — § 3)_

**Question:** Do some airlines have more weather delay vs. carrier delay?

**Finding:** The stacked bar chart in Notebook 05 shows delay type composition per airline. Carriers with larger hub operations show a higher proportion of late-aircraft delay. Higher carrier-delay proportions may indicate operational factors such as scheduling, maintenance events, crew availability, or network structure. Weather delay is more uniform across carriers because it is determined by route geography rather than airline decisions.

---

## 18. Is Cancellation Rate Independent of Carrier?

_(Notebook 05 — § 4)_

**Question:** Are cancellation rates driven by the airline, or are they uniform?

**Finding:** A chi-square test on the cancellation contingency table (carrier × cancelled / not-cancelled) returns p < 0.05. Cancellation rates differ significantly by carrier — this is not attributable to random variation.

**Interpretation:** The analysis confirms that cancellation behaviour differs by carrier, although the dataset does not identify the operational policies responsible for those differences.

---

## 19. How Does Carrier Performance Shift Year over Year?

_(Notebook 05 — § 5)_

**Question:** Do individual carriers improve or worsen relative to each other across 2014–2018?

**Finding:** Annual average arrival delay was computed per carrier and tracked across all five years. The top 6 carriers by volume were highlighted to ensure sufficient data in every year. Some carriers show a consistent improvement trajectory; others remain volatile across years.

**Interpretation:** Relative carrier rankings are fairly stable year over year, but individual trajectories diverge — relative position in the ranking is more stable than absolute delay minutes, which co-vary with system-wide seasonal effects.

---

## 20. Do Bigger Airlines Have Better On-Time Performance?

_(Notebook 05 — § 6)_

**Question:** Is there a relationship between an airline's total flight volume and its average arrival delay?

**Finding:** A scatter plot of total flights (2014–2018) versus average arrival delay was produced with each carrier labelled. A reference line at 0 minutes distinguishes carriers that run ahead of schedule on average from those that run behind.

**Interpretation:** Larger flight volume does not consistently predict better on-time performance. The relationship between scale and delay is non-linear. Operational choices — hub density, fleet age, scheduling buffer policy — appear to be stronger determinants of performance than volume alone.

---

## 21. What Predicts Arrival Delay?

_(Notebook 07 — § 4)_

**Question:** Can we predict how late a flight will arrive?

Two models were trained on a sample of 100,000 flights:

| Model                                  | MAE      | R²   |
| -------------------------------------- | -------- | ---- |
| Linear Regression                      | 11.8 min | 0.67 |
| Random Forest (100 trees, max depth 8) | 8.9 min  | 0.84 |

Random Forest outperforms linear regression on both metrics, as expected given the non-linear relationships in the data.

### Predictive Feature Importance (Random Forest)

| Rank | Feature               | Notes                           |
| ---- | --------------------- | ------------------------------- |
| 1    | `dep_delay_min`       | By far the strongest predictor  |
| 2    | `month`               | Seasonal effect                 |
| 3    | `carrier_code`        | Airline operational differences |
| 4    | `day_of_week`         | Schedule pressure accumulation  |
| 5    | `distance_bucket_key` | Route length effect             |
| 6    | `origin_state`        | Geographic and weather exposure |
| 7    | `fuel_price`          | Macro signal — weak             |
| 8    | `unemployment`        | Macro signal — weak             |

### Correlation Analysis (Linear Relationships)

Pearson correlation was computed between departure delay and arrival delay at the flight level. The correlation is extremely high, as expected given that departure delay propagates directly into arrival delay under normal operating conditions. **Note:** Reporting this correlation at the monthly aggregate level would be misleading — aggregation inflates correlation coefficients by averaging out within-group variance (aggregation bias). All correlation values cited in this project refer to flight-level measurements.

Macro variables (fuel price, unemployment) show weak correlation with arrival delay, consistent with their low feature importance in the Random Forest.

### Modelling Limitations

Shapiro-Wilk test on linear regression residuals confirms they are **not normally distributed** (delay data is right-skewed). Residual non-normality primarily affects statistical inference and confidence intervals. Predictive performance can still remain acceptable, although Random Forest provides better accuracy for this dataset.

---

## Statistical Test Summary

| Test                       | Hypothesis Tested                                      | Sample / Variables                 | Result                                        | Interpretation                                                                  |
| -------------------------- | ------------------------------------------------------ | ---------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------- |
| Pearson correlation        | Linear relationship between features and arrival delay | Flight-level data                  | dep_delay r ≈ very high; macro variables weak | Departure delay dominates; economic variables negligible                        |
| One-way ANOVA — carriers   | Do carrier delay means differ significantly?           | All carriers, 2014–2018            | ✅ p < 0.05                                   | Carrier means are not equal — carrier identity is a meaningful predictor        |
| Tukey HSD post-hoc         | Which specific carrier pairs differ?                   | Pairs from ANOVA above             | Multiple significant pairs identified         | Enables carrier-level comparison beyond omnibus test                            |
| Chi-square — cancellations | Is cancellation rate independent of carrier?           | Carrier × cancel contingency table | ✅ p < 0.05                                   | Cancellation rate varies significantly by carrier                               |
| Welch t-test — holidays    | Do holiday flights differ in delay from non-holiday?   | 50,000 flight sample               | ✅ p < 0.05                                   | Holiday delays differ significantly (normality not assumed)                     |
| Mann-Whitney U — holidays  | Non-parametric holiday delay test (preferred)          | 50,000 flight sample               | ✅ p < 0.05                                   | Confirms Welch result without normality assumption; preferred given skewed data |
| One-way ANOVA — months     | Do monthly delay means differ significantly?           | Monthly groups, all years          | ✅ p < 0.05                                   | Seasonal differences are statistically real, not sampling noise                 |
| Augmented Dickey-Fuller    | Is the monthly delay series stationary?                | 60-month series                    | ADF = −3.45, p = 0.01 → stationary            | Differencing not required before time-series modelling                          |
| Linear trend (OLS)         | Are delays improving or worsening over 2014–2018?      | 60-month series                    | Slope = +0.012 min/month                      | Modest upward drift; seasonality dominates                                      |
| Shapiro-Wilk               | Are linear regression residuals normally distributed?  | Residuals from LR model            | ❌ Not normal                                 | Residuals violate normality assumption; Random Forest preferred for prediction  |

All tests used α = 0.05 significance level.

> Due to the large sample size (~30.1 million flights), even small differences may
> achieve statistical significance. Findings should be interpreted alongside
> practical effect size and business relevance.

---

## Business Recommendations

1. Prioritize early-morning departures where possible to reduce delay risk.
2. Allocate additional operational buffers during June–July and December–January.
3. Focus operational improvements on late-aircraft and carrier delays, which account for most delayed minutes.
4. Use airport-specific staffing plans at major hub airports (ORD, EWR, LGA) during peak seasons.
5. Incorporate departure delay as the primary feature in any real-time delay prediction system.

---

## Final Synthesis

US domestic flight delays across 2014–2018 are primarily driven by operational and network factors rather than economic conditions. The dominant mechanism is delay propagation: a late departure cascades forward through an aircraft's remaining schedule, and this propagation effect accounts for the overwhelming majority of arrival delay variance. Seasonality — driven by summer thunderstorms and winter weather — explains most of the temporal variation in system performance, with year-over-year trends playing a secondary role.

Carrier-level differences in on-time performance are statistically significant, but system-wide patterns (time of day, day of week, month of year, origin geography) are more influential than carrier identity alone for any given flight. The macroeconomic variables tested (fuel price, unemployment) show weak correlation with delay outcomes and low predictive importance, confirming that delays are operationally rather than economically driven in the short term.

The Random Forest model (MAE = 8.9 min, R² = 0.84) outperforms linear regression (MAE = 11.8 min, R² = 0.67), as expected given the non-linear relationships and non-normal residuals in the data. The most actionable levers for reducing delays at a system level are reducing carrier-caused cascades and late-aircraft propagation — factors within airline operational control — rather than weather, which is exogenous.

---

_Generated from: `03_delay_analysis.ipynb`, `04_airport_analysis.ipynb`, `05_carrier_analysis.ipynb`, `06_time_analysis.ipynb`, `07_statistical_analysis.ipynb`_
