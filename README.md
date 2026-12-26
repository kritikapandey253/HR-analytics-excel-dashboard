# HR Analytics Dashboard (Microsoft Excel)

[![GitHub stars](https://img.shields.io/github/stars/kritikapandey253/HR-analytics-excel-dashboard?style=social)](https://github.com/kritikapandey253/HR-analytics-excel-dashboard/stargazers)

**[▶ Open the live dashboard](https://kritikapandey253.github.io/HR-analytics-excel-dashboard/)**

[![Live dashboard preview](assets/live-dashboard.png)](https://kritikapandey253.github.io/HR-analytics-excel-dashboard/)

An interactive **HR Analytics Dashboard** built entirely in Microsoft Excel that turns a raw employee master-data sheet (171 employee records) into a single-screen, filterable view of headcount, attrition, diversity, job levels, tenure stability and manager-wise span of control.

> Built for HR / People Analytics use cases: monitoring workforce health, attrition trends and organisational structure without any BI licence — pure Excel.

---

## Table of Contents

- [Preview](#preview)
- [Key KPIs](#key-kpis)
- [Dashboard Views](#dashboard-views)
- [Interactivity](#interactivity)
- [Dataset](#dataset)
- [Excel Techniques Used](#excel-techniques-used)
- [How to Use](#how-to-use)
- [Insights](#insights)
- [What This Project Demonstrates](#what-this-project-demonstrates)
- [Limitations](#limitations)

---

## Preview

![HR Analytics Dashboard](assets/HR_Analytics.png)

---

## Key KPIs

| KPI | Value |
|---|---|
| Overall Headcount | 171 |
| Active Headcount | 118 |
| Attrition (count) | 47 |
| Attrition % | 27% |
| Transfers | 6 |

---

## Dashboard Views

1. **Head Count Growth (2020–2025)** – combo chart of yearly joiners, exits, transfers and cumulative active HC (23 → 35 → 54 → 84 → 109 → 118).
2. **Diversity %** – gender split (Male 62% / Female 38%).
3. **Job Level %** – Professional 36%, Trainees 35%, Management 18%, Contract 11%.
4. **Department by HC %** – Operations 23%, HR 21%, Sales 18%, Marketing 13%, Legal 9%, Finance 8.5%, Accounting 7.6%.
5. **HC Reporting (Span of Control)** – manager-wise headcount (Ryan Simmons 36%, Janelle Wiley 22%, Roberta Moyer 15%, and others).
6. **Employment Type** – Permanent 89% vs Contract 11%.
7. **Stability / Tenure %** – 2+ yrs 37%, 5+ yrs 24%, 3+ yrs 16%, 4+ yrs 14%, 1+ yr 8%, <1 yr 2%.
8. **Experience Trend** – month-wise sum of total experience by movement type (IJP / OnRoll), total 1,098 years.

---

## Interactivity

Four **slicers** connected across multiple pivot tables let the user re-cut every chart at once:

- `Department`
- `Emp Status` (On-Board / Attrition / Transfer)
- `Category`
- `Reporting Manager`

---

## Dataset

Source sheet: employee master with 171 rows and the following fields:

`Emp Status`, `Movement`, `Emp Id`, `Name`, `Date of Joining`, `Date of Relieving`,
`Reporting Manager`, `Emp Type`, `Category`, `Date of Birth`, `Marital Status`,
`Grade`, `Department`, `Total Experience`, `Year`, `Stability`

Derived / engineered fields: `Year` (from Date of Joining), `Stability` buckets
(`<1 year` … `5+ years`), Attrition %, HC %, and cumulative HC growth.

---

## Excel Techniques Used

- Pivot Tables (8) on a shared **pivot cache** for a single, consistent data model
- Pivot Charts: combo (bar + line), doughnut, bar and **funnel** charts
- Slicers with **report connections** across multiple pivots
- Date grouping (Months / Quarters / Years) on Date of Joining
- Calculated / derived columns for tenure bucketing and attrition flags
- Formulas: `IF`, `IFERROR`, `DATEDIF`/`YEARFRAC`-style tenure logic, `COUNTIFS`, `SUMIFS`, `TEXT`
- Data cleaning: duplicate removal, blank/NA handling, date standardisation, `TRIM`/`PROPER`
- KPI cards, custom number formats, conditional formatting and a dark-themed dashboard layout
- Structured tables + named ranges so the model refreshes cleanly with new data

---

## How to Use

1. Download / clone the repo and open `hr analytics DASHBOARD (2).xlsx` in Excel (2016+ or Microsoft 365).
2. Go to the **Main Dashboard** sheet.
3. Use the slicers (Department, Emp Status, Category, Reporting Manager) to filter every visual.
4. To use your own data: paste it into the raw data sheet with the same headers → `Data ➜ Refresh All`.

---

## Insights

- Attrition of **27%** is concentrated in the early years (2020–2022 = 42 of 47 exits); post-2023 attrition drops sharply, indicating improved retention.
- Headcount grew **5x** from 2020 (23) to 2025 (118) with the strongest hiring year in 2023 (+30).
- **73% of employees have under 4 years' tenure**, so retention programs should target the 1–3 year band.
- Span of control is skewed — two managers own **58%** of the active headcount, a possible re-balancing opportunity.
- Gender mix is **62:38**, giving a concrete baseline for D&I targets.

---

## What This Project Demonstrates

Excel · Pivot Tables · Pivot Charts · Slicers · Data Cleaning · Data Modelling
Dashboard Design · HR / People Analytics · Attrition Analysis · KPI Reporting · Data Storytelling

---

## Limitations

- A learning and portfolio project on 171 employee records
- The workbook needs Excel 2016 or later, or Microsoft 365
- Figures change only when the data is refreshed

---

**⭐ If you find this project useful, please give it a star.**

---

## Contact & Profile

**Kritika Pandey**  
Email: [kritika.pandey253@gmail.com](mailto:kritika.pandey253@gmail.com)  
LinkedIn: https://www.linkedin.com/in/kritika-pandey-25b387420  
Portfolio: https://kritikapandey253.github.io/portfolio-hr-analytic/
