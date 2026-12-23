# 🫁 Lung Cancer Access & Burden Dashboard — Power BI

An interactive multi-page Power BI dashboard exploring **lung cancer burden, mortality rates, late-stage diagnosis, and clinical trial access** across US states — designed to highlight where **need is highest and access is lowest**.

> **Note:** This is a practice/learning project built by following a tutorial. Data is used for educational and portfolio demonstration purposes only.

---

## Project Objective

To answer a critical healthcare access question:

- How many **new cancer cases** and **cancer deaths** are occurring, and what is the month-over-month / year-over-year trend?
- In which state is **mortality high but clinical trial access low** — i.e., which are the priority states?
- What is the **stage-wise diagnosis** distribution (Localized / Regional / Distant / Unknown)?
- How many **on-going and recruiting trials** are there, and what is **active sites per 1K cancer cases**?
- What does **quarter-wise cancer burden** and **state-wise death distribution** look like?

---

## Dashboard Pages & Previews

### 0. Landing / Navigation Page
![Landing Page](screenshots/Landing%20Page.png)
- Hero section: *"Turning Data into Action for Better Outcomes"*
- Coverage summary: **51 States/UTs Covered**, **3 Key KPIs**, **Real-time Latest Month Insights**, **Better Decisions**
- Navigation buttons: **Page 1 — Cancer Burden Overview** | **Page 2 — Burden vs Trial Access Deep Dive**

### 1. Cancer Burden Overview
![Cancer Burden Overview](screenshots/Cancer%20Overview.png)
- Left KPI cards: **New Cancer Cases (173,647)** with MoM/YoY variance, **Mortality Rate/100 (1.93)**, **Last Stage Diagnosis (70.0%)**
- **Lung Cancer Burden** donut — stage distribution (Distant 47.48%, Localized 25.53%, Regional 22.51%, Unknown 4.5%)
- **Quarter-wise bar chart** — Cancer Death vs New Cancer Cases (Q1–Q4)
- **US Filled Map** — Mortality Rate/100 and Cancer Death by Canonical State
- **Cancer Death Distribution** — decomposition tree (Smoking % → Region → State)

### 2. Burden vs Trial Access Deep Dive
![Burden vs Trial Access](screenshots/Deep%20Drive.png)
- Same KPI cards on left
- **Quadrant scatter plot** — X: Selected Month Mortality/100k, Y: Active Site Count/1K Cases (colored by priority quadrant)
- **State-wise mortality bar chart** — sorted from **West Virginia (0.5)** to **South Carolina (2.3)**

---

## Data Model

**Fact tables:**
- `Fact_cancer` — New_Cases, Cancer_Deaths, Population_Estimate, Localized/Regional/Distant/Unknown_Stage_Cases, Report_Month_Raw
- `Fact_Trail` — Trial_ID, Snapshot_Month, Recruitment_Status, Active_Site_Count

**Dimension tables:**
- `Dim_Calendar` — Date, Month_year
- `Dim_State` — Canonical_State, Region
- `Dim_Stage` — Stage (Localized / Regional / Distant / Unknown)
- `Dim_Trail` — Trial_ID

**Key relationship logic:** The latest visible snapshot month (`MAX(Fact_Trail[Snapshot_Month])`) drives the analysis — `REMOVEFILTERS(Dim_Calendar)` is used to align cancer burden and clinical trial access.

---

## DAX Highlights (19 Key Measures)

Full DAX reference is in [`Dax_s.xlsx`](Dax_s.xlsx).

| Pattern | Measure | Technique |
|---|---|---|
| **Core KPIs** | `New Cancer Cases`, `Cancer_Death` | `SUM(Fact_cancer[...])` |
| **Mortality rate** | `Mortality Rate/100` | `AVERAGEX(VALUES(Month_year), DIVIDE(deaths, population) * 100000)` |
| **Late-stage diagnosis** | `Last Stage diagnoist` | `DIVIDE(Regional + Distant, New_Cases)` |
| **MoM / YoY** | `Cancer cases PM`, `Cancer cases MOM %`, `Cancer cases PY`, `Cancer cases YOY %` | `DATEADD(Dim_Calendar[Date], -1, MONTH/YEAR)` + `DIVIDE` |
| **Arrow formatting** | `cancer cases Var`, `cancer cases Var YOY` | `SWITCH(TRUE(), ...)` + `UNICHAR(9650/9660)` + `FORMAT()` |
| **Stage switching** | `Stage_cases` | `SWITCH(SELECTEDVALUE(Dim Stage[Stage]), ...)` over 4 stage columns |
| **Latest-month trial count** | `On going Trail`, `Recruiting Trails` | `MAX(Snapshot_Month)` + `CALCULATE(DISTINCTCOUNT(Trial_ID), Recruitment_Status IN {...})` |
| **Access metric** | `Active site Count/1k cases` | `REMOVEFILTERS(Dim_Calendar)` + latest snapshot + `DIVIDE(ActiveSite, cases) * 1000` |
| **Latest-month mortality** | `Selectedmonth Mortality/100k`, `Selected month cancer cases` | `REMOVEFILTERS(Dim_Calendar)` + filter on `Report_Month_Raw = latestmonth` |
| **Quadrant coloring** | `Buble Chart Color` | `SWITCH(TRUE(), mortality >= avg && access < avg, "E68F96", ...)` — 4 colors for 4 quadrants |
| **Priority flag** | `Priority state flag` | `IF(mortality >= avg && access < avg, 1, 0)` — highest need + lowest access states |

**Key takeaway:** `REMOVEFILTERS(Dim_Calendar)` with latest snapshot month logic ensures trial access and cancer burden are compared for the same reporting month.

---

## Visuals Used

- **KPI Cards (3)** — New Cancer Cases, Mortality Rate/100, Last Stage Diagnosis — with sparklines + variance
- **Donut Chart** — Stage-wise cancer burden
- **Clustered Column Chart** — Quarter-wise Cancer Death vs New Cancer Cases
- **Filled Map** — US state-wise mortality & death
- **Decomposition Tree** — Cancer Death by Smoking %, Region, State
- **Scatter / Bubble Chart** — Mortality vs Trial Access quadrant analysis
- **Bar Chart** — State-wise mortality ranking
- **Slicers** — Year, Month Name, Region
- **Navigation Buttons** — Landing → Page 1 → Page 2

---

## Tools Used

- **Power BI Desktop** — data modeling, DAX, report design
- **Power Query** — data cleaning, calendar & state dimension prep
- **DAX** — 19 custom measures (time intelligence, snapshot logic, dynamic coloring, quadrant analysis)

---

## Repository Contents

