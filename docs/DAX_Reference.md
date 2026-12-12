# DAX Reference

Complete documentation of every DAX object in `HR_Dashboard.pbix`:

- **38 measures** in the `Measures_` table, grouped into 9 display folders
- **1 calculated column** (`Employees[Channel Type (groups)]`)
- **2 calculated tables** (`Calendar` and the empty `Measures_` holder table)

> All data is synthetic. Formulas below are taken directly from the `.pbix` model; only whitespace and line breaks were adjusted for readability, the logic is unchanged.

## Contents

1. [Model conventions](#model-conventions)
2. [Calculated tables](#calculated-tables)
3. [Calculated column](#calculated-column)
4. [Measures by display folder](#measures-by-display-folder)
   - [Workforce & Headcount](#1-workforce--headcount)
   - [Salary](#2-salary)
   - [Hires](#3-hires)
   - [Hiring Quota](#4-hiring-quota)
   - [Retention](#5-retention)
   - [Recruitment Channels](#6-recruitment-channels)
   - [Exits](#7-exits)
   - [Growth & YoY](#8-growth--yoy)
   - [Card Footers](#9-card-footers)
5. [Measure dependency map](#measure-dependency-map)
6. [Status thresholds](#status-thresholds)

---

## Model conventions

| Topic | Convention |
|---|---|
| Measure table | All measures live in `Measures_` and are organized by display folder |
| Active relationship | `Employees[Hire Date]` → `Calendar[Date]` — drives every hire measure |
| Inactive relationship | `Employees[Termination Date]` → `Calendar[Date]` — activated in `[Total Exits]` with `USERELATIONSHIP` |
| Reporting year | 2026 is the current year, 2025 the comparison year (written directly in several measures) |
| Active workforce | `Employees[Employee Status] = "Active"` |
| Valid salary | `Employees[Salary Check] <> "Invalid"` (flag is pre-computed in the source Excel file) |
| Division by zero | Ratios use `DIVIDE()` with an alternate result |

---

## Calculated tables

### `Calendar`

A date table generated from the data itself. It collects every hire date and every termination date, finds the earliest and latest year, and builds a continuous calendar from **1 January of the first year to 31 December of the last year** (currently 2016-01-01 → 2026-12-31, 4,018 rows).

```DAX
Calendar =
VAR _HireDates =
    SELECTCOLUMNS (
        FILTER (
            Employees,
            NOT ISBLANK ( Employees[Hire Date] )
        ),
        "EventDate",
            DATE (
                YEAR ( Employees[Hire Date] ),
                MONTH ( Employees[Hire Date] ),
                DAY ( Employees[Hire Date] )
            )
    )
VAR _TerminationDates =
    SELECTCOLUMNS (
        FILTER (
            Employees,
            NOT ISBLANK ( Employees[Termination Date] )
        ),
        "EventDate",
            DATE (
                YEAR ( Employees[Termination Date] ),
                MONTH ( Employees[Termination Date] ),
                DAY ( Employees[Termination Date] )
            )
    )
VAR _AllDates =
    UNION ( _HireDates, _TerminationDates )
VAR _MinDate =
    MINX ( _AllDates, [EventDate] )
VAR _MaxDate =
    MAXX ( _AllDates, [EventDate] )
RETURN
    ADDCOLUMNS (
        CALENDAR (
            DATE ( YEAR ( _MinDate ), 1, 1 ),
            DATE ( YEAR ( _MaxDate ), 12, 31 )
        ),
        "Year", YEAR ( [Date] ),
        "Quarter", "Q" & QUARTER ( [Date] ),
        "Quarter Number", QUARTER ( [Date] ),
        "Month Number", MONTH ( [Date] ),
        "Month Name", FORMAT ( [Date], "MMMM" ),
        "Month Short", FORMAT ( [Date], "MMM" ),
        "Year-Month", FORMAT ( [Date], "MMM yyyy" ),
        "YearMonth Sort", YEAR ( [Date] ) * 100 + MONTH ( [Date] ),
        "Day", DAY ( [Date] ),
        "Day Name", FORMAT ( [Date], "dddd" ),
        "Day of Week Number", WEEKDAY ( [Date], 2 ),
        "Week Number", WEEKNUM ( [Date], 2 ),
        "Is Weekend", WEEKDAY ( [Date], 2 ) > 5,
        "Start of Month", DATE ( YEAR ( [Date] ), MONTH ( [Date] ), 1 ),
        "End of Month", EOMONTH ( [Date], 0 )
    )
```

**Output columns:** Date, Year, Quarter, Quarter Number, Month Number, Month Name, Month Short, Year-Month, YearMonth Sort, Day, Day Name, Day of Week Number, Week Number, Is Weekend, Start of Month, End of Month.

### `Measures_`

An empty table used only as a container for measures.

```DAX
Measures_ = { BLANK () }
```

---

## Calculated column

### `Employees[Channel Type (groups)]`

Groups the recruitment channel type into five reporting categories. Blank values are labeled `(Blank)`; any value not listed explicitly (Agency, Event, Internal, Unknown) falls into `Other`.

```DAX
Channel Type (groups) =
SWITCH (
    TRUE,
    ISBLANK ( 'Employees'[Channel Type] ), "(Blank)",
    'Employees'[Channel Type] IN { "Direct" }, "Direct",
    'Employees'[Channel Type] IN { "Job Board" }, "Job Board",
    'Employees'[Channel Type] IN { "Referral" }, "Referral",
    'Employees'[Channel Type] IN { "Social Network" }, "Social Network",
    "Other"
)
```

---

## Measures by display folder

### 1. Workforce & Headcount

#### Active Employees
Number of employees whose status is *Active*. This is the headcount used across the whole report.

```DAX
Active Employees =
COUNTX (
    Employees,
    IF ( Employees[Employee Status] = "Active", Employees[Employee ID] )
)
```

#### Approved Headcount
Total approved positions for **2026** from the `Quota` table.

```DAX
Approved Headcount =
SUMX (
    Quota,
    IF ( Quota[Year] = 2026, Quota[Approved Headcount] )
)
```

#### Vacancies
Approved positions that are not filled by an active employee.

```DAX
Vacancies = [Approved Headcount] - [Active Employees]
```

#### Vacancy %
Vacancies as a share of the approved headcount.

```DAX
Vacancy % = DIVIDE ( [Vacancies], [Approved Headcount], 0 )
```

#### Vacancy Status
Rule-based flag used for conditional formatting in the Department Table.

```DAX
Vacancy Status =
IF (
    [Vacancy %] >= 0.1, "Critical",
    IF ( [Vacancy %] >= 0.07, "Attention", "Normal" )
)
```

#### Female %
Share of active employees who are female. For each employee row, `[Active Employees]` is evaluated through context transition, so only active female employees are counted in the numerator.

```DAX
Female % =
DIVIDE (
    COUNTX (
        Employees,
        IF ( Employees[Gender] = "Female", [Active Employees] )
    ),
    [Active Employees],
    0
)
```

---

### 2. Salary

#### Avg Salary
Average salary of active employees, excluding records flagged as `Invalid` (zero values, extreme outliers).

```DAX
Avg Salary =
CALCULATE (
    AVERAGE ( Employees[Salary] ),
    Employees[Salary Check] <> "Invalid",
    Employees[Employee Status] = "Active"
)
```

#### Total Payroll
Sum of salaries of active employees, excluding `Invalid` records.

```DAX
Total Payroll =
CALCULATE (
    SUM ( Employees[Salary] ),
    Employees[Employee Status] = "Active",
    Employees[Salary Check] <> "Invalid"
)
```

---

### 3. Hires

#### Total Hires
Base hire measure. Every row in `Employees` is one hire, so counting rows within the current `Calendar` context (through the active `Hire Date` relationship) gives the number of hires in that period.

```DAX
Total Hires = COUNTROWS ( 'Employees' )
```

#### Hires 2026
Hires made in calendar year 2026.

```DAX
Hires 2026 =
CALCULATE ( [Total Hires], Calendar[Year] = 2026 )
```

#### Hires 2025
Hires made in calendar year 2025. Used for the month-by-month comparison line chart.

```DAX
Hires 2025 =
CALCULATE ( [Total Hires], 'Calendar'[Year] = 2025 )
```

#### Hires 2025 YTD
Hires of the **same period of the previous year** — shifts the year-to-date window of the current context back by one year.

```DAX
Hires 2025 YTD =
CALCULATE (
    [Total Hires],
    SAMEPERIODLASTYEAR ( DATESYTD ( 'Calendar'[Date] ) )
)
```

#### Hires This Month
Hires in the current month, measured up to the latest hire date in the filter context.

```DAX
Hires This Month =
CALCULATE ( [Total Hires], DATESMTD ( Employees[Hire Date] ) )
```

---

### 4. Hiring Quota

#### Hiring Quota 2026
Total number of hires planned for 2026 (from `Quota`).

```DAX
Hiring Quota 2026 =
SUMX (
    Quota,
    IF ( Quota[Year] = 2026, Quota[Hiring Quota] )
)
```

#### Quota Fill %
Share of the 2026 hiring quota that has been fulfilled.

```DAX
Quota Fill % = DIVIDE ( [Hires 2026], [Hiring Quota 2026], 0 )
```

#### Quota Status
Status label for the quota progress.

```DAX
Quota Status =
IF (
    [Quota Fill %] >= 1, "Plan is filled",
    IF ( [Quota Fill %] > 0.7, "Normal", "Behind Target" )
)
```

---

### 5. Retention

#### Active Hires 2026
2026 hires who are still *Active*. The `+ 0` converts a blank result into `0` so cards and tables show a number instead of an empty cell.

```DAX
Active Hires 2026 =
CALCULATE ( [Hires 2026], Employees[Employee Status] = "Active" ) + 0
```

#### Active Hire Retention %
Share of 2026 hires who are still with the company.

```DAX
Active Hire Retention % = DIVIDE ( [Active Hires 2026], [Hires 2026], 0 )
```

#### Retention Status
Flags channels (or any slice) where fewer than 80 % of new hires have stayed.

```DAX
Retention Status =
IF ( [Active Hire Retention %] < 0.8, "Risk", "Normal" )
```

---

### 6. Recruitment Channels

#### LinkedIn Hires
2026 hires that came through LinkedIn.

```DAX
LinkedIn Hires =
CALCULATE ( [Hires 2026], ( Employees[Recruitment Channel] = "LinkedIn" ) )
```

#### LinkedIn Share %
LinkedIn's share of all 2026 hires.

```DAX
LinkedIn Share % = DIVIDE ( [LinkedIn Hires], [Hires 2026], 0 )
```

---

### 7. Exits

#### Total Exits
Base exit measure. Activates the **inactive** relationship `Employees[Termination Date]` → `Calendar[Date]`, so the same calendar that groups hires now groups exits by the date people left.

```DAX
Total Exits =
CALCULATE (
    COUNTROWS ( 'Employees' ),
    USERELATIONSHIP (
        'Calendar'[Date],
        'Employees'[Termination Date]
    )
)
```

#### Exits 2026
Exits in calendar year 2026.

```DAX
Exits 2026 =
CALCULATE ( [Total Exits], 'Calendar'[Year] = 2026 )
```

#### Exits 2025 YTD
Exits of the same period of the previous year.

```DAX
Exits 2025 YTD =
CALCULATE (
    [Total Exits],
    SAMEPERIODLASTYEAR ( DATESYTD ( 'Calendar'[Date] ) )
)
```

#### Exits This Month
Exits in the current month, measured up to the latest termination date in the filter context.

```DAX
Exits This Month =
CALCULATE ( [Total Exits], DATESMTD ( Employees[Termination Date] ) )
```

#### Exits Rate %
2026 exits relative to the current number of active employees.

```DAX
Exits Rate % = DIVIDE ( [Exits 2026], [Active Employees], 0 )
```

---

### 8. Growth & YoY

#### Hires YoY %
Percentage change of 2026 hires versus the previous-year comparison value.

```DAX
Hires YoY % =
DIVIDE (
    [Hires 2026] - [Hires 2025 YTD],
    [Hires 2025 YTD],
    0
)
```

#### Hires Trend
Trend arrow for hires.

```DAX
Hires Trend =
SWITCH (
    TRUE (),
    [Hires 2026] > [Hires 2025 YTD], "▲ increase",
    [Hires 2026] < [Hires 2025 YTD], "▼ decrease",
    "► flat"
)
```

#### Exits YoY %
Percentage change of 2026 exits versus the previous-year comparison value.

```DAX
Exits YoY % =
DIVIDE (
    [Exits 2026] - [Exits 2025 YTD],
    [Exits 2025 YTD]
)
```

#### Exits Trend
Trend arrow for exits.

```DAX
Exits Trend =
SWITCH (
    TRUE (),
    [Exits 2026] > [Exits 2025 YTD], "▲ increase",
    [Exits 2026] < [Exits 2025 YTD], "▼ decrease",
    "► flat"
)
```

#### Net Growth 2026
Net change of the workforce from hiring and attrition in 2026 (hires minus exits).

```DAX
Net Growth 2026 = [Hires 2026] - [Exits 2026]
```

#### Net Growth 2025
Net change for the comparison period.

```DAX
Net Growth 2025 = [Hires 2025 YTD] - [Exits 2025 YTD]
```

#### Net YoY %
Percentage change of net growth versus the comparison period.

```DAX
Net YoY % =
DIVIDE (
    [Net Growth 2026] - [Net Growth 2025],
    [Net Growth 2025],
    0
)
```

#### Net Trend
Trend arrow for net growth, based on the sign of the difference.

```DAX
Net Trend =
SWITCH (
    SIGN ( [Net Growth 2026] - [Net Growth 2025] ),
    1, "▲ increase",
    -1, "▼ decrease",
    "► flat"
)
```

---

### 9. Card Footers

Text measures used as the footer line of KPI cards. Each combines a trend arrow, the prior-year value and the year-over-year change into one dynamic string.

#### Hires Card Footer

```DAX
Hires Card Footer =
[Hires Trend]
    & "  |  2025: " & FORMAT ( [Hires 2025 YTD], "#,0" )
    & "  |  " & FORMAT ( [Hires YoY %], "+0.0%;-0.0%;0.0%" )
```

#### Exits Card Footer

```DAX
Exits Card Footer =
[Exits Trend]
    & "  |  2025: " & [Exits 2025 YTD]
    & "  |  " & FORMAT ( [Exits YoY %], "+0.0%;-0.0%;0.0%" )
```

#### Net Growth Card Footer

```DAX
Net Growth Card Footer =
[Net Trend]
    & "  |  2025: "
    & FORMAT ( [Net Growth 2025], "#,0" )
    & "  |  "
    & FORMAT ( [Net YoY %], "+0.0%;-0.0%;0.0%" )
```

#### Exit Rate Card Footer

```DAX
Exit Rate Card Footer =
[Exits 2026] & " exits  |  " & [Active Employees] & " active"
```

---

## Measure dependency map

Base measures sit at the top; every other measure is built on them.

```mermaid
flowchart TD
    subgraph Base
        AE[Active Employees]
        AH[Approved Headcount]
        TH[Total Hires]
        TE[Total Exits]
        HQ[Hiring Quota 2026]
    end

    AH --> V[Vacancies]
    AE --> V
    V --> VP[Vacancy %]
    AH --> VP
    VP --> VS[Vacancy Status]
    AE --> FP[Female %]

    TH --> H26[Hires 2026]
    TH --> H25[Hires 2025]
    TH --> H25Y[Hires 2025 YTD]
    TH --> HTM[Hires This Month]

    H26 --> QF[Quota Fill %]
    HQ --> QF
    QF --> QS[Quota Status]

    H26 --> AH26[Active Hires 2026]
    AH26 --> RET[Active Hire Retention %]
    H26 --> RET
    RET --> RS[Retention Status]

    H26 --> LH[LinkedIn Hires]
    LH --> LS[LinkedIn Share %]
    H26 --> LS

    TE --> E26[Exits 2026]
    TE --> E25Y[Exits 2025 YTD]
    TE --> ETM[Exits This Month]
    E26 --> ER[Exits Rate %]
    AE --> ER

    H26 --> HY[Hires YoY %]
    H25Y --> HY
    H26 --> HT[Hires Trend]
    H25Y --> HT
    E26 --> EY[Exits YoY %]
    E25Y --> EY
    E26 --> ET[Exits Trend]
    E25Y --> ET

    H26 --> NG26[Net Growth 2026]
    E26 --> NG26
    H25Y --> NG25[Net Growth 2025]
    E25Y --> NG25
    NG26 --> NY[Net YoY %]
    NG25 --> NY
    NG26 --> NT[Net Trend]
    NG25 --> NT

    HT --> HCF[Hires Card Footer]
    HY --> HCF
    ET --> ECF[Exits Card Footer]
    EY --> ECF
    NT --> NCF[Net Growth Card Footer]
    NY --> NCF
```

---

## Status thresholds

| Measure | Condition | Label |
|---|---|---|
| Vacancy Status | Vacancy % ≥ 10 % | **Critical** |
| | 7 % ≤ Vacancy % < 10 % | **Attention** |
| | Vacancy % < 7 % | Normal |
| Quota Status | Quota Fill % ≥ 100 % | **Plan is filled** |
| | 70 % < Quota Fill % < 100 % | Normal |
| | Quota Fill % ≤ 70 % | **Behind Target** |
| Retention Status | Active Hire Retention % < 80 % | **Risk** |
| | Active Hire Retention % ≥ 80 % | Normal |
| Hires / Exits / Net Trend | current > comparison | ▲ increase |
| | current < comparison | ▼ decrease |
| | equal | ► flat |
