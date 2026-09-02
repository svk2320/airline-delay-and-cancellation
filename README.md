# ✈️ US Airline Delay & Cancellation Analytics

### Separating real delay drivers from noise across 30M+ flights

---

## The Business Problem

US airlines lose billions of dollars a year to flight delays — and roughly **1 in 5 domestic flights doesn't arrive on time.**

Everyone inside an airline has a theory about why: it's the weather, it's air traffic control, it's a particular hub, it's a particular carrier's operations. The problem is that most of these theories are anecdotal — built from memorable bad days, not measured evidence.

Operations planning needed a clear answer:

> _"We know delays are a problem, but we don't have a clear picture of what's actually driving them — is it weather, is it us, is it the airports we fly into? We need to know where to focus our operational investment, and whether the patterns we think we see are real or just noise."_

This project was built to separate the real drivers from the noise — using five years of actual flight data, not intuition.

---

## Project at a Glance

| Area              | Details                                                                           |
| ----------------- | --------------------------------------------------------------------------------- |
| Role              | Business / Data Analyst                                                           |
| Dataset           | US domestic flights — BTS, 2014–2018                                              |
| Scale             | 30.1 million flights · 25 carriers (21 + 4 added) · 395 airports (379 + 16 added) |
| Business Question | What actually drives delays, and where should operations focus?                   |
| Analysis Focus    | Delay causes, carrier/airport benchmarking, seasonality, predictive modeling      |
| Tools             | Python, DuckDB, dbt, Airflow, Tableau, scikit-learn                               |
| Output            | Statistically validated findings + predictive model + interactive dashboard       |

---

## The Objective

Analyze five years of US domestic flight data to determine:

- Which delay causes — carrier, weather, air traffic, late-aircraft cascades — actually account for the most delayed time
- Which carriers and airports perform differently for real, statistically provable reasons, not chance
- What time-based patterns are reliable enough to plan around
- Whether delay can be predicted with useful accuracy from operational data
- Whether economic conditions (fuel prices, unemployment) meaningfully affect delay risk

Explicitly out of scope: international flights, individual customer compensation policy, fleet maintenance analysis, and ticket pricing.

_(Full scoping document: [`docs/requirements.md`](docs/requirements.md))_

---

## The Approach

The investigation started with the stakeholder's actual uncertainty — not "build a dashboard," but "tell us what's real."

Before drawing any conclusions, the underlying data had to be trustworthy. Five years of BTS flight records, weather observations, fuel prices, and economic indicators were combined, profiled, and validated — including manually patching gaps in official airport and carrier reference data that would otherwise have broken the analysis.

From there, the data was organized to answer specific operational questions: delay causes by carrier and airport, seasonal and time-of-day patterns, and holiday effects. Every major claim was checked with statistical testing — not just charted and assumed — so operations could trust the difference between "this looks true" and "this is true."

Finally, a predictive model was built to test whether the identified drivers could actually forecast delay, not just explain it after the fact.

_(Full technical detail: [`docs/technical_overview.md`](docs/technical_overview.md))_

---

## What the Data Actually Said

**1. A late departure is almost always a late arrival.**
Departure delay is by far the strongest predictor of arrival delay. Delay doesn't get randomly created mid-flight — it starts on the ground and propagates forward through an aircraft's schedule.

**2. It's mostly us, not the weather.**
Late-aircraft and carrier-caused delays account for more delayed minutes overall than weather does. Weather causes dramatic single-day disruptions, but day-to-day, operational cascades matter more.

**3. Friday evenings in summer are the worst possible time to fly.**
Delay risk builds across the week and across the day — Friday is consistently the worst day, evening the worst time, and June/July the worst season. Tuesday in October is close to the best combination.

**4. Airport geography matters more than airline choice.**
Northeast corridor and Chicago-area hubs (ORD, EWR, LGA, JFK, MDW) consistently show the worst delays and highest cancellation rates — largely due to congestion and weather exposure, not which airline you fly.

**5. Holidays measurably increase delay risk.**
Flying on or near a federal holiday is statistically associated with more delay — confirmed, not just assumed.

**6. Economic conditions barely matter, day to day.**
Fuel prices and unemployment showed only weak correlation with delays and ranked near the bottom of every predictive model. Delays are driven by operations, not the economy.

**7. Delay can be predicted — with real accuracy.**
A model built from operational features (departure delay, month, carrier, day of week) predicted arrival delay within about 9 minutes on average, explaining 84% of the variation — a meaningfully useful result, not just a research exercise.

---

## So What Should Operations Actually Do?

1. **Fix the propagation problem, not just the weather problem.** Since a late departure almost guarantees a late arrival, interrupting the late-aircraft cascade early in the day has more system-wide impact than any single weather response.
2. **Add scheduling buffer and crew redundancy at the worst hub airports** — ORD, EWR, LGA — especially heading into summer storm season and winter weather months.
3. **Staff up in June–July and December–January.** These aren't surprises anymore — they're statistically confirmed, recurring seasonal risk windows.
4. **Prioritize on-time performance for the first flight of the day.** Morning flights haven't inherited any cascade delay yet — protecting them protects the rest of the day's schedule.
5. **Use departure delay as the trigger for proactive passenger rebooking**, since it's the single strongest signal that a flight will arrive late.
6. **Don't budget operational response around fuel prices or the economy** — they aren't meaningful delay drivers at the scale this data shows.

---

## See It for Yourself

📊 **[Interactive Tableau Dashboard](dashboard/airline-delay-and-cancellation.twb)**

![Executive Overview](dashboard/images/01_executive_overview.png)

The dashboard is organized into five pages:

- **Executive Overview** — system-wide KPIs, monthly delay trend, top delayed carriers
- **Carrier Analysis** — carrier ranking, delay type breakdown, year-over-year trends
- **Airport Analysis** — worst-performing airports, state-level delay map
- **Time Analysis** — month × day heatmap, seasonal trends, fuel price overlay
- **Delay Deep Dive** — distance analysis, weather impact, cancellation reasons

---

## Project Documentation

This README tells the business story. The complete analytical process and supporting evidence are documented below.

| Document                                                     | What's Inside                                                |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Requirements & Scope](docs/requirements.md)                 | Stakeholder problem, business questions, and project scope   |
| [Technical Overview](docs/technical_overview.md)             | Architecture, pipeline, dbt models, and tech stack           |
| [Business Insights Report](docs/business_insights_report.md) | 21 findings with supporting statistical analysis             |
| [Data Quality Report](docs/data_quality_report.md)           | Data issues identified and cleaning decisions                |
| [Data Dictionary](docs/data_dictionary_report.md)            | Column definitions, tables, and field descriptions           |
| [Architecture Report](docs/architecture_report.md)           | Detailed data flow, star schema design, and design decisions |

---

## Business Value

This project demonstrates an end-to-end analytics workflow:

**Business Problem → Requirements → Data Validation → Analysis → Statistical Validation → Predictive Modeling → Operational Recommendations**

Rather than treating this as a dashboard exercise, the analysis focuses on answering a practical operational question:

> _What actually drives flight delays, and where should an airline invest to reduce them?_

---

_Built as a portfolio project simulating a real airline operations analytics engagement — from stakeholder problem definition through data validation, statistical analysis, predictive modeling, and data-backed recommendations._
