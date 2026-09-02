# Requirements Document — US Airline Delay & Cancellation Analytics

**Project:** US Airline Delay & Cancellation Analytics
**Prepared for:** Airline Operations Planning Lead
**Prepared by:** [Your Name] — Business/Data Analyst
**Date:** [scoping date, before analysis began]
**Status:** Finalized — used to scope the analysis in this repository

---

## 1. Background

US domestic airlines lose significant revenue and customer goodwill to flight delays and cancellations. Roughly 1 in 5 domestic flights fails to meet the on-time threshold, and the operational causes — weather, carrier operations, air traffic congestion, late-aircraft cascades — are often discussed anecdotally rather than measured.

Operations planning requested a multi-year analysis to separate real, actionable delay drivers from noise, and to identify where operational investment (staffing, scheduling buffers, crew redundancy) would have the most impact.

## 2. Stakeholder & Original Ask

**Stakeholder:** Operations Planning Lead

**Ask (paraphrased from intake conversation):**

> "We know delays are a problem, but we don't have a clear picture of what's actually driving them — is it weather, is it us, is it the airports we fly into? We need to know where to focus our operational investment, and whether the patterns we think we see are real or just noise."

**Clarifying questions asked during scoping:**

- _Which time period should the analysis cover?_ → 2014–2018 BTS data, the most complete multi-year dataset available, to capture year-over-year and seasonal patterns rather than a single snapshot.
- _Should this focus on one carrier or the industry as a whole?_ → Industry-wide, across all 21 major US carriers, to allow relative benchmarking.
- _Is a predictive model in scope, or is this purely diagnostic?_ → Both: diagnostic analysis to identify drivers, plus a predictive model to test whether those drivers can forecast arrival delay with useful accuracy.
- _Should this include international flights?_ → No — domestic flights only, to keep BTS data scope and regulatory reporting consistent.

## 3. Scope

### In scope

- Delay driver analysis by cause (carrier, weather, NAS, late-aircraft, security)
- Carrier-level and airport-level performance benchmarking
- Seasonal and time-of-day delay patterns
- Statistical validation of observed differences (not just visual trends)
- A predictive model for arrival delay, to test whether operational features can forecast delay with practical accuracy
- Data quality assessment of the source data before any conclusions are drawn

### Out of scope

- International flights
- Individual flight-level customer service or compensation policy
- Real-time/live delay prediction systems (noted as a future extension)
- Fleet-level maintenance or aircraft-specific analysis
- Ticket pricing or revenue management

## 4. Success Criteria

This analysis is considered complete when it can answer, with data-backed evidence:

1. Which delay causes (carrier, weather, NAS, late-aircraft, security) contribute the most delayed minutes system-wide?
2. Which carriers and airports are statistically distinguishable from the rest, not just different by chance?
3. What time-based patterns (month, day of week, hour) are strong enough to inform staffing and scheduling decisions?
4. Can departure delay and other available features predict arrival delay with practical accuracy?
5. Are macroeconomic conditions (fuel price, unemployment) meaningful delay drivers, or is delay primarily operational?

Each answer must be traceable to a specific, reproducible query or statistical test — not a one-off chart — so operations can trust and act on the findings.

## 5. Deliverables Agreed With Stakeholder

- A written findings report answering the questions above ([`business_insights_report.md`](business_insights_report.md))
- A set of concrete, actionable recommendations for operational planning ([README — Recommendations](../README.md))
- A dashboard operations can refer back to without needing to re-run the analysis (Tableau, 5 pages)
- A documented data quality assessment, so operations understands the limitations of any number they're given ([`data_quality_report.md`](data_quality_report.md))
- A predictive model with documented accuracy and feature importance, so operations understands what actually drives predictions

## 6. Constraints & Assumptions

- Five-year historical window (2014–2018) — findings may not reflect post-2018 operational or regulatory changes
- BTS data is self-reported by carriers, not real-time telemetry — some classification noise in delay-cause attribution is expected
- Weather data is airport-level, not flight-path-level — en-route weather effects are not captured
- No real-time or live operational system integration — this is a one-time analytical deliverable, not a live dashboard feed

---

_This document defines the scope agreed before analysis began. See [`business_insights_report.md`](business_insights_report.md) for the findings delivered against this scope, and [`architecture_report.md`](architecture_report.md) for technical implementation detail._
