# Medicare Advantage Star Ratings Performance Report

> Analyzing CMS star ratings across 850+ Medicare Advantage plans — benchmarking measure-level quality scores, tracking performance flags, and estimating revenue impact of star rating improvements using enrollment data.

---

## Overview

This project is part of a targeted data analytics portfolio built to demonstrate healthcare analytics skills relevant to Optum and similar health technology organizations.

Star Ratings aren't just a quality badge — every half-star change can mean hundreds of millions of dollars in CMS quality bonus payments for a health plan. This dashboard analyzes the 2024 CMS Medicare Advantage Star Ratings dataset to surface which plans are winning, which are at risk, and what the financial stakes look like at the contract level.

---

## Dashboards

| # | Dashboard | Description |
|---|---|---|
| 1 | National Star Landscape | Distribution of 850+ plans across star tiers with KPI summary tiles |
| 2 | Measure Deep Dive | Heatmap of all 42 quality measures across parent organizations |
| 3 | Plan Performance Tracker | Ranked bar chart of contracts by overall rating with performance flags |
| 4 | Revenue Impact Estimator | Scatter plot of enrollment vs. rating with estimated quality bonus calculations |
| 5 | Competitive Benchmarking | Domain-level head-to-head comparison across major plan sponsors |

---

## Data Sources

All data is publicly available from CMS and CDC.

| Dataset | Source | Purpose |
|---|---|---|
| 2024 Part C & D Star Ratings Data Tables | [CMS](https://www.cms.gov/medicare/health-drug-plans/part-c-d-performance-data) | Core star ratings — overall, summary, and measure-level scores |
| 2024 Star Ratings Cut Points | [CMS](https://www.cms.gov/medicare/health-drug-plans/part-c-d-performance-data) | CMS thresholds for assigning 1–5 stars per measure |
| MA/Part D Monthly Enrollment by Plan (Jan 2024) | [CMS](https://www.cms.gov/data-research/statistics-trends-and-reports/medicare-advantagepart-d-contract-and-enrollment-data/monthly-enrollment-plan) | Plan-level enrollment for revenue bonus estimation |

---

## Repository Structure

```
├── data/
│   └── raw/                        # Original CMS source files (not tracked)
├── cleaned/
│   ├── summary_rating_clean.csv    # Overall & summary star ratings (857 contracts)
│   ├── measure_stars_clean.csv     # Measure-level star scores, long format (35,994 rows)
│   ├── measure_data_clean.csv      # Raw performance scores per measure (35,994 rows)
│   ├── domain_stars_clean.csv      # Domain-level rolled-up stars (7,713 rows)
│   ├── cut_points_clean.csv        # CMS star assignment thresholds (19 measures)
│   ├── performance_flags_clean.csv # High/low performing contract flags (49 contracts)
│   ├── enrollment_contract_clean.csv # Contract-level enrollment rollup (1,024 rows)
│   └── enrollment_plan_clean.csv   # Plan-level enrollment detail (8,293 rows)
├── clean_project8.py               # Python data cleaning pipeline
└── README.md
```

---

## Data Pipeline

All cleaning is done in Python before loading into Tableau. No transformations happen inside Tableau itself.

```
CMS Raw Files → clean_project8.py → /cleaned/*.csv → Tableau Data Model
```

Key cleaning operations:
- Title rows stripped from all CMS files (row 0 = note, row 1 = real headers)
- Wide-format measure files pivoted to long format (one row per contract × measure)
- Measure codes (C01–C30, D01–D12) and part (Part C / Part D) parsed from concatenated column headers
- Null-like strings standardized: "Not enough data available", "N/A", "Plan not required to report measure", `*` → `NaN`
- Enrollment `*` values (HIPAA-suppressed, ≤10 members) → `NaN`
- Contract-level enrollment rollup created by summing across plans

---

## Tableau Data Model

Seven CSVs loaded into a single Tableau workbook using the relationship model (post-2020.2). No physical joins.

```
summary_rating_clean  ←→  measure_stars_clean       (Contract_Number)
summary_rating_clean  ←→  measure_data_clean         (Contract_Number)
summary_rating_clean  ←→  domain_stars_clean         (Contract_Number)
summary_rating_clean  ←→  performance_flags_clean    (Contract_Number)
summary_rating_clean  ←→  enrollment_contract_clean  (Contract_Number)
measure_stars_clean   ←→  cut_points_clean           (Measure_Code)
```

---

## Key Calculated Fields

| Field | Formula | Used In |
|---|---|---|
| Star Tier | IF Overall_Rating >= 4.5 THEN "5 Stars" … | S1, S4 color |
| Performance Flag | ISNULL check on flags table → High / Low / Standard | S3 color |
| Measure Performance vs Avg | Star_Rating - 3 | S2 diverging color |
| Measures Below 3 Stars | IF Star_Rating < 3 THEN 1 ELSE 0 END | S2 tooltip |
| Est. Quality Bonus ($) | IF Overall_Rating >= 4.0 THEN Enrollment × 615 ELSE 0 | D4 BAN tile |
| Bonus Uplift if +0.5 Stars | IF 3.5 ≤ Overall_Rating < 4.0 THEN Enrollment × 615 ELSE 0 | D4 BAN tile |

> The $615/member/year figure reflects the CMS 2024 quality bonus payment rate for 4+ star MA plans.

---

## Tools

| Tool | Purpose |
|---|---|
| Python (pandas) | Data cleaning and reshaping |
| Tableau Desktop | Visualization and dashboard build |
| CMS.gov | Primary data source |

---

## Key Findings

- **311 of 856 rated contracts** are unrated (Not Rated), highlighting significant gaps in reportable quality data
- **263 contracts** achieved 4-star status — the quality bonus threshold
- **120 contracts** reached 5-star — eligible for maximum bonus payments
- Only **4 contracts** sit at 2 stars — CMS termination risk territory
- Plans just below the 4.0 threshold represent the highest-value improvement targets for quality consulting engagements

---

## Portfolio Context

This project is part of a 3-project Tableau portfolio targeting Optum, covering:

- **Project 3** — Provider Network Performance Scorecard
- **Project 7** — Chronic Disease Population Health Dashboard
- **Project 8** — Medicare Advantage Star Ratings Performance Report *(this project)*
