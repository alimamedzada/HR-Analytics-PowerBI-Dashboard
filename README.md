# HR Analytics Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-38%20measures-0078D4)
![Power Query](https://img.shields.io/badge/Power%20Query-M-217346)
![Data](https://img.shields.io/badge/Data-Synthetic-lightgrey)

An end-to-end **HR analytics report** built in Power BI. It turns three Excel source files into a star-style data model and an interactive, multi-page dashboard that answers the questions HR and business leaders ask every month: *How many people do we have? Where are we under-staffed? Which recruitment channels actually work? Are we hiring faster than people leave?*

> **Data disclaimer:** All data in this repository is **synthetic** (randomly generated for demonstration). Names, departments heads, salaries and every other value are fictional and do not describe any real person or organization.

---

## Table of Contents

1. [Dashboard Preview](#dashboard-preview)
2. [Business Questions Answered](#business-questions-answered)
3. [Report Structure](#report-structure)
4. [Data Model](#data-model)
5. [Data Sources & Data Preparation](#data-sources--data-preparation)
6. [DAX Overview](#dax-overview)
7. [Technical Highlights](#technical-highlights)
8. [Snapshot of Key Figures](#snapshot-of-key-figures)
9. [Repository Structure](#repository-structure)
10. [How to Open the Project](#how-to-open-the-project)
11. [Skills Demonstrated](#skills-demonstrated)

---

## Dashboard Preview

> Add your screenshots to the `images/` folder using the file names below.

| Overview | Recruitment Channels | Trends |
|---|---|---|
| ![Overview](images/01_overview.png) | ![Recruitment Channels](images/02_recruitment_channels.png) | ![Trends](images/03_trends.png) |

**Video walkthrough:** _add your LinkedIn post / video link here_

---

## Business Questions Answered

| Area | Question |
|---|---|
| Workforce | How many active employees do we have, by division, department, office, level and generation? |
| Capacity | How does actual headcount compare with the approved headcount? Which departments are most under-staffed? |
| Compensation | What are the average salary and the total payroll of the active workforce? |
| Hiring | How many people were hired in 2026, and how much of the hiring quota has been filled? |
| Recruitment | Which channels (LinkedIn, Boss.az, referrals, …) bring the most hires, and how well do those hires stay? |
| Attrition | How many employees left, why, and how does the exit rate compare with last year? |
| Growth | Is net workforce growth (hires − exits) improving versus the same period last year? |

---

## Report Structure

The report contains **4 visible-to-user pages** (3 main pages + 1 drill-through page) and **3 custom tooltip pages**. All pages share the same layout: a left filter panel, a KPI strip at the top, and analytical visuals below.

### Page 1 — Overview
A snapshot of the current workforce and staffing position.

- **KPI cards:** Active Employees · Approved Headcount · Vacancies · Total Payroll · Avg Salary · Female %
- **Visuals:** Active employees by department (bar), by office (donut), by generation (column) and by job level (bar)
- **Department Table:** Division, Department, Active Employees, Approved Headcount, Vacancies, **Vacancy Status** (Normal / Attention / Critical), Avg Salary, Total Payroll, Female %
- **Filters:** Division, Employment Type, Office
- **Navigation:** page navigator, a *Clear all slicers* button, and drill-through to *Department Detail* (right-click a department)

### Page 2 — Recruitment Channels
Hiring performance, quota fulfilment and channel effectiveness.

- **KPI cards:** Hiring Quota 2026 · Hires 2026 · Quota Fill % · LinkedIn Hires · Hires This Month · Exits This Month
- **Visuals:** Hires by recruitment channel (bar), hires by channel type (donut), hiring vs. quota by division (bar), monthly hires by channel group (stacked column)
- **Channel Table:** Hires 2026, Active Hires 2026, **Active Hire Retention %** and **Retention Status** (Normal / Risk) per recruitment channel
- **Filters:** Division, Department, Channel Type, Office, Level

### Page 3 — Trends
Year-over-year view of hiring, exits and net growth.

- **KPI cards:** Hires 2026 · Exits 2026 · Net Growth 2026 · Exit Rate % — each with a dynamic footer showing the trend arrow (▲ / ▼ / ►), the prior-year figure and the YoY change
- **Visuals:** Monthly hires 2026 vs. 2025 (line), 2026 exits by exit type (clustered column)
- **Performance matrix:** Division → Department with Hires, Exits, Active Employees and YoY % for 2026 vs. 2025
- **Filters:** Division, Department

### Page 4 — Department Detail *(drill-through)*
Right-click a department on any page → **Drill through → Department Detail**.

- **KPI cards:** Department name · Active Employees · Vacancies · Avg Salary · Exit Rate %
- **Visuals:** Active employees by level, 2026 exits by type
- Hidden from the page tabs; opened through a drill-through filter on `Departments[Department]`.

### Tooltip pages *(hidden)*
Three custom report-page tooltips add context when hovering over charts:

| Tooltip page | Shown on | Content |
|---|---|---|
| ToolTip Month | *Monthly Hires: 2026 vs 2025* line chart (Trends) | Hires 2025, Hires 2026, YoY % and hires by division for the hovered month |
| Tooltip Hire | *Hires by Recruitment Channel* and *Hiring and Quota by Division* (Recruitment Channels) | Hires 2026, Hires 2025 YTD, YoY % and hires by division |
| ToolTip Exit | *2026 Exits by Type* (Trends and Department Detail) | Exits 2026, Exits 2025 YTD, YoY % and exits by division |

---

## Data Model

Five tables: three data tables loaded from Excel, one DAX-generated calendar and one dedicated measures table.

```mermaid
erDiagram
    DEPARTMENTS ||--o{ EMPLOYEES : "Department"
    DEPARTMENTS ||--o{ QUOTA : "Department"
    CALENDAR ||--o{ EMPLOYEES : "Date to Hire Date (active)"
    CALENDAR ||..o{ EMPLOYEES : "Date to Termination Date (inactive)"

    DEPARTMENTS {
        text Division
        text Department
        text Department_Head
        text Cost_Center
    }
    EMPLOYEES {
        text Employee_ID
        text Department
        date Hire_Date
        date Termination_Date
        text Employee_Status
        int Salary
    }
    QUOTA {
        int Year
        text Department
        int Approved_Headcount
        int Hiring_Quota
    }
    CALENDAR {
        date Date
        int Year
        text Quarter
        text Month_Name
    }
```

| Table | Type | Rows | Role |
|---|---|---:|---|
| `Employees` | Fact | 620 | One row per employee (hire, exit, salary, demographics, recruitment channel) |
| `Departments` | Dimension | 10 | Division, department, department head, cost center |
| `Quota` | Fact (plan) | 20 | Approved headcount and hiring quota per department and year (2025–2026) |
| `Calendar` | Dimension | 4,018 | DAX-generated date table, 2016-01-01 → 2026-12-31 |
| `Measures_` | Measure table | – | Holds all 38 DAX measures, organized into display folders |

**Relationships**

| From | To | Cardinality | Status |
|---|---|---|---|
| `Employees[Department]` | `Departments[Department]` | Many-to-one | Active |
| `Quota[Department]` | `Departments[Department]` | Many-to-one | Active |
| `Employees[Hire Date]` | `Calendar[Date]` | Many-to-one | Active |
| `Employees[Termination Date]` | `Calendar[Date]` | Many-to-one | **Inactive** (activated with `USERELATIONSHIP` for exit measures) |

Full column-level documentation: [`docs/Data_Model.md`](docs/Data_Model.md)

---

## Data Sources & Data Preparation

Three Excel workbooks in the `data/` folder:

| File | Content |
|---|---|
| `Employees.xlsx` | 620 employee records — 470 active, 150 left (exits recorded 2024–2026) |
| `Departments.xlsx` | 10 departments across 4 divisions (Commercial, Corporate, Operations, Technology) |
| `Quota.xlsx` | Approved headcount and hiring quota per department for 2025 and 2026 |

**Power Query transformations (summary)**

- Promoted headers and enforced strict data types on every column (dates, integers, text)
- Standardized category labels (e.g., localized "Other" label in `Channel Group` replaced with `Other`)
- Corrected implausible birth dates and aligned `Birth Year` and `Generation` accordingly
- Removed redundant helper columns (hire/exit month and YTD flags) — time attributes are handled by the `Calendar` table instead
- Kept a pre-computed `Salary Check` flag (*Within Band / Above Band / Below Band / Invalid / Missing / No Band*) so that invalid salaries (e.g., zero or extreme outliers) are excluded from payroll and average-salary measures

Full M code: [`docs/Data_Model.md`](docs/Data_Model.md#power-query-m-code)

---

## DAX Overview

The model contains **38 measures**, **1 calculated column** and **1 calculated table** (`Calendar`). Measures are organized in display folders inside the `Measures_` table.

| Display folder | Measures | Purpose |
|---|---:|---|
| Workforce & Headcount | 6 | Active employees, approved headcount, vacancies, vacancy % and status, female share |
| Salary | 2 | Average salary and total payroll (invalid salaries excluded) |
| Hires | 5 | Total hires, 2026 / 2025 / 2025 YTD hires, hires this month |
| Hiring Quota | 3 | Quota 2026, quota fill %, quota status |
| Retention | 3 | Active hires, active-hire retention %, retention status |
| Recruitment Channels | 2 | LinkedIn hires and LinkedIn share |
| Exits | 5 | Total exits, 2026 / 2025 YTD exits, exits this month, exit rate % |
| Growth & YoY | 8 | YoY % and trend arrows for hires, exits and net growth |
| Card Footers | 4 | Dynamic text strings for KPI card footers |

**Complete formulas with explanations:** [`docs/DAX_Reference.md`](docs/DAX_Reference.md)

A few representative examples:

```DAX
-- Vacancies: approved positions that are not filled by active employees
Vacancies = [Approved Headcount] - [Active Employees]

-- Rule-based status flag used for conditional formatting
Vacancy Status =
IF ( [Vacancy %] >= 0.1, "Critical",
    IF ( [Vacancy %] >= 0.07, "Attention", "Normal" ) )

-- Exits use the inactive relationship Employees[Termination Date] -> Calendar[Date]
Total Exits =
CALCULATE (
    COUNTROWS ( 'Employees' ),
    USERELATIONSHIP ( 'Calendar'[Date], 'Employees'[Termination Date] )
)
```

---

## Technical Highlights

- **Dedicated measures table** with display folders for a clean, maintainable model
- **Role-playing date dimension:** one `Calendar` table serves both hire dates (active relationship) and termination dates (inactive relationship + `USERELATIONSHIP`)
- **Dynamic calendar:** the date table is generated in DAX from the earliest and latest event dates in the data
- **Time intelligence:** `DATESYTD`, `SAMEPERIODLASTYEAR`, `DATESMTD` for YTD, prior-year and month-to-date comparisons
- **Business-rule status flags:** Vacancy Status, Quota Status and Retention Status with explicit thresholds
- **Dynamic KPI footers:** text measures combine trend arrows (▲ ▼ ►), prior-year values and YoY % with `FORMAT`
- **Data-quality handling:** salary validation flag and defensive `DIVIDE` everywhere to avoid divide-by-zero errors
- **UX features:** drill-through page with a Back button, three custom tooltip pages, page navigator, *Clear all slicers* buttons and a consistent layout across pages

---

## Snapshot of Key Figures

Calculated from the synthetic dataset included in this repository (data runs up to October 2026).

| Metric | Value |
|---|---:|
| Employees in dataset | 620 (470 active · 150 left) |
| Approved headcount 2026 | 515 |
| Vacancies | 45 (8.7 % of approved headcount) |
| Hires 2026 | 95 |
| Hiring quota 2026 | 144 → **66 %** filled |
| Top recruitment channel 2026 | LinkedIn — 23 hires (24 % of hires) |
| Active-hire retention (2026 hires) | 87 of 95 → **91.6 %** |
| Exits 2026 | 50 (36 voluntary · 12 involuntary · 2 contract end) |
| Female share of active workforce | 37.2 % |

---

## Repository Structure

```text
hr-analytics-powerbi-dashboard/
│
├── README.md                     # Project documentation (this file)
├── HR_Dashboard.pbix             # Power BI report (model + measures + visuals)
│
├── data/                         # Synthetic source data
│   ├── Employees.xlsx
│   ├── Departments.xlsx
│   └── Quota.xlsx
│
├── docs/
│   ├── DAX_Reference.md          # All measures, calculated column & calendar table
│   └── Data_Model.md             # Tables, columns, relationships, Power Query M code
│
├── images/                       # Screenshots used in this README
│   ├── 01_overview.png
│   ├── 02_recruitment_channels.png
│   ├── 03_trends.png
│   └── 04_data_model.png         # (optional) model view screenshot
│
└── LICENSE
```

---

## How to Open the Project

1. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows).
2. Clone or download this repository.
3. Open `HR_Dashboard.pbix`.
4. The queries read the Excel files from a local folder. Point them to the `data/` folder of the cloned repository:
   **Home → Transform data → Data source settings → Change Source…** (repeat for each of the three files), then **Close & Apply**.
5. Use the page navigator at the top of the report to explore the pages.

> If you only want to read the logic, you do not need Power BI at all: every measure and every Power Query step is documented in the `docs/` folder.

---

## Skills Demonstrated

- **Data modeling:** star-schema design, role-playing dimensions, active / inactive relationships
- **DAX:** time intelligence, `CALCULATE` with filter modification, `USERELATIONSHIP`, context transition, variables, `SWITCH`, defensive `DIVIDE`, calculated tables and columns
- **Power Query (M):** type enforcement, value cleaning, column removal, rule-based corrections
- **Data quality:** validation flags, handling of invalid / missing values
- **Dashboard design:** KPI storytelling, consistent layout, conditional status indicators, drill-through, custom tooltips, navigation
- **Documentation:** reproducible, reviewer-friendly project write-up

---

*This project is for educational and portfolio purposes. All data is synthetic.*
