# Data Model & Data Preparation

Technical documentation of the tables, columns, relationships and Power Query steps behind `HR_Dashboard.pbix`.

> All data is synthetic. Names, salaries and every other value are fictional.

## Contents

1. [Model overview](#model-overview)
2. [Relationships](#relationships)
3. [Table and column dictionary](#table-and-column-dictionary)
4. [Power Query (M) code](#power-query-m-code)
5. [Data quality rules](#data-quality-rules)

---

## Model overview

```mermaid
erDiagram
    DEPARTMENTS ||--o{ EMPLOYEES : "Department"
    DEPARTMENTS ||--o{ QUOTA : "Department"
    CALENDAR ||--o{ EMPLOYEES : "Date to Hire Date (active)"
    CALENDAR ||..o{ EMPLOYEES : "Date to Termination Date (inactive)"
```

| Table | Source | Rows | Columns |
|---|---|---:|---:|
| `Employees` | `Employees.xlsx` (Power Query) | 620 | 28 |
| `Departments` | `Departments.xlsx` (Power Query) | 10 | 4 |
| `Quota` | `Quota.xlsx` (Power Query) | 20 | 4 |
| `Calendar` | DAX calculated table | 4,018 | 16 |
| `Measures_` | DAX calculated table (container) | 1 | 1 |

The three Excel-based tables are loaded in Import mode. `Calendar` is derived from the hire and termination dates in `Employees` (see [DAX_Reference.md](DAX_Reference.md#calendar)).

---

## Relationships

| # | From (many side) | To (one side) | Cardinality | Filter direction | Active |
|---|---|---|---|---|---|
| 1 | `Employees[Department]` | `Departments[Department]` | Many-to-one | Single | Yes |
| 2 | `Quota[Department]` | `Departments[Department]` | Many-to-one | Single | Yes |
| 3 | `Employees[Hire Date]` | `Calendar[Date]` | Many-to-one | Single | Yes |
| 4 | `Employees[Termination Date]` | `Calendar[Date]` | Many-to-one | Single | **No** (used via `USERELATIONSHIP`) |

**Design notes**

- `Departments` is the shared dimension: slicers on Division / Department filter both employee counts and quota figures.
- `Calendar` acts as a **role-playing dimension**: the active relationship answers "when was someone hired?", and the inactive one answers "when did someone leave?".
- `Employees[Division]` also exists in the source file; reports use `Departments[Division]` so that employee and quota data are always filtered consistently.

---

## Table and column dictionary

### Employees

One row per employee (620 rows: 470 active, 150 left).

| Column | Type | Description |
|---|---|---|
| Employee ID | Text | Unique identifier (`EMP-0001` format) |
| Full Name | Text | Synthetic employee name |
| Gender | Text | Female / Male / Unknown |
| Birth Date | Date | Date of birth |
| Birth Year | Whole number | Year of birth |
| Generation | Text | Gen X / Millennial / Gen Z |
| Hire Date | Date | Start date (2016-01-01 → 2026-10-19) |
| Hire Cohort | Text | Cohort label: New / Recent / Established / Veteran |
| Department | Text | Department name (key to `Departments`) |
| Division | Text | Division as stored in the source file |
| Position | Text | Job title (40 distinct positions) |
| Level | Text | Junior / Specialist / Senior / Manager / Lead / Director / Unknown |
| Office | Text | Baku / Ganja / Sumqayit / Mingachevir |
| Employment Type | Text | Full-Time / Contract / Part-Time / Intern |
| Recruitment Channel | Text | Detailed channel: LinkedIn, Boss.az, Employee Referral, HelloJob, Company Website, Recruitment Agency, Walk-in, Social Media, Internal Transfer, Job Fair, Unknown |
| Channel Type | Text | Channel family: Job Board / Social Network / Referral / Direct / Agency / Internal / Event / Unknown |
| Channel Group | Text | Reporting group: Job Board / Social Network / Referral / Direct / Other |
| Channel Type (groups) | Text | Calculated column — see [DAX_Reference.md](DAX_Reference.md#calculated-column) |
| Salary | Whole number | Salary as stored in the source file |
| Min Salary / Max Salary | Whole number | Lower and upper limit of the salary band for the position |
| Salary Check | Text | Validation flag: Within Band / Above Band / Below Band / No Band / Missing / Invalid |
| Updated On | Date | Date the record was last updated in the source |
| Employee Status | Text | Active / Left |
| Termination Date | Date | Exit date (blank for active employees) |
| Exit Year | Whole number | Year of exit (blank for active employees) |
| Exit Type | Text | Voluntary / Involuntary / Contract End / Retirement |
| Exit Reason | Text | 12 reasons, e.g. Better Offer, Performance, Personal Reasons, Career Change, Work-Life Balance |

### Departments

| Column | Type | Description |
|---|---|---|
| Division | Text | Commercial / Corporate / Operations / Technology |
| Department | Text | Department name — primary key (10 departments) |
| Department Head | Text | Synthetic name of the head of department |
| Cost Center | Text | Cost center code (e.g. `CC-100`) |

### Quota

One row per department and year (10 departments × 2 years).

| Column | Type | Description |
|---|---|---|
| Year | Whole number | 2025 or 2026 |
| Department | Text | Department name (key to `Departments`) |
| Approved Headcount | Whole number | Number of approved positions |
| Hiring Quota | Whole number | Number of hires planned for the year |

### Calendar

Generated by DAX, one row per day from 2016-01-01 to 2026-12-31.

| Column | Type | Example |
|---|---|---|
| Date | Date | 2026-03-15 |
| Year | Whole number | 2026 |
| Quarter / Quarter Number | Text / Whole number | Q1 / 1 |
| Month Number | Whole number | 3 |
| Month Name / Month Short | Text | March / Mar |
| Year-Month / YearMonth Sort | Text / Whole number | Mar 2026 / 202603 |
| Day / Day Name | Whole number / Text | 15 / Sunday |
| Day of Week Number | Whole number | 7 (Monday = 1) |
| Week Number | Whole number | 11 (weeks start on Monday) |
| Is Weekend | True/False | True |
| Start of Month / End of Month | Date | 2026-03-01 / 2026-03-31 |

### Measures_

Container table for the 38 measures. See [DAX_Reference.md](DAX_Reference.md).

---

## Power Query (M) code

The local file path used during development was replaced with the placeholder `<DataFolder>`. Replace it with the folder that contains the Excel files (for example the `data` folder of this repository), or turn it into a Power Query parameter.

### Departments

```powerquery
let
    Source = Excel.Workbook(File.Contents("<DataFolder>\Departments.xlsx"), null, true),
    Departments_Sheet = Source{[Item="Departments",Kind="Sheet"]}[Data],
    #"Changed Type" = Table.TransformColumnTypes(Departments_Sheet,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}}),
    #"Promoted Headers" = Table.PromoteHeaders(#"Changed Type", [PromoteAllScalars=true]),
    #"Changed Type1" = Table.TransformColumnTypes(#"Promoted Headers",{{"Division", type text}, {"Department", type text}, {"Department Head", type text}, {"Cost Center", type text}})
in
    #"Changed Type1"
```

### Employees

```powerquery
let
    Source = Excel.Workbook(File.Contents("<DataFolder>\Employees.xlsx"), null, true),
    Employees_Sheet = Source{[Item="Employees",Kind="Sheet"]}[Data],
    #"Promoted Headers" = Table.PromoteHeaders(Employees_Sheet, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Employee ID", type text}, {"Full Name", type text}, {"Gender", type text}, {"Birth Date", type date}, {"Hire Date", type date}, {"Department", type text}, {"Position", type text}, {"Office", type text}, {"Recruitment Channel", type text}, {"Employment Type", type text}, {"Salary", Int64.Type}, {"Updated On", type date}, {"Division", type text}, {"Level", type text}, {"Min Salary", Int64.Type}, {"Max Salary", Int64.Type}, {"Channel Type", type text}, {"Termination Date", type date}, {"Exit Type", type text}, {"Exit Reason", type text}, {"Employee Status", type text}, {"Channel Group", type text}, {"Birth Year", Int64.Type}, {"Generation", type text}, {"Hire Year", Int64.Type}, {"Hire Cohort", type text}, {"Salary Check", type text}, {"Hire YTD", type text}, {"Exit Year", Int64.Type}, {"Exit YTD", type text}}),
    #"Replaced Value" = Table.ReplaceValue(#"Changed Type","Digər","Other",Replacer.ReplaceText,{"Channel Group"}),
    #"Removed Old Months" = Table.RemoveColumns(#"Replaced Value", {"Hire Month", "Exit Month"}),
    #"Added Hire Month Start" = Table.AddColumn(#"Removed Old Months", "Hire Month Start", each Date.StartOfMonth([Hire Date]), type date),
    #"Added Exit Month Start" = Table.AddColumn(#"Added Hire Month Start", "Exit Month Start", each Date.StartOfMonth([Termination Date]), type date),
    #"Added Hire Month Name" = Table.AddColumn(#"Added Exit Month Start", "Hire Month Name", each Date.ToText([Hire Month Start], [Format="MMM yyyy", Culture="en-US"]), type text),
    #"Removed Columns" = Table.RemoveColumns(#"Added Hire Month Name",{"Hire Month Name", "Hire Month Start", "Exit Month Start", "Hire Year", "Hire YTD", "Exit YTD"}),
    #"Replaced Value1" = Table.ReplaceValue(#"Removed Columns","Invalid Date","Unknown",Replacer.ReplaceText,{"Generation"}),
    #"Sorted Rows" = Table.Sort(#"Replaced Value1",{{"Birth Date", Order.Descending}}),
    #"Replaced Value2" = Table.ReplaceValue(#"Sorted Rows",#date(2012, 7, 17),#date(2002, 7, 17),Replacer.ReplaceValue,{"Birth Date"}),
    #"Replaced Value3" = Table.ReplaceValue(#"Replaced Value2",#date(2011, 11, 28),#date(2001, 11, 28),Replacer.ReplaceValue,{"Birth Date"}),
    #"Replaced Value4" = Table.ReplaceValue(#"Replaced Value3",#date(2011, 10, 10),#date(2001, 10, 10),Replacer.ReplaceValue,{"Birth Date"}),
    #"Replaced Value5" = Table.ReplaceValue(#"Replaced Value4",#date(2011, 8, 22),#date(2001, 8, 22),Replacer.ReplaceValue,{"Birth Date"}),
    #"Replaced Value6" = Table.ReplaceValue(#"Replaced Value5",2012,2002,Replacer.ReplaceValue,{"Birth Year"}),
    #"Replaced Value7" = Table.ReplaceValue(#"Replaced Value6",2011,2001,Replacer.ReplaceValue,{"Birth Year"}),
    #"Replaced Value8" = Table.ReplaceValue(#"Replaced Value7","Unknown","Gen Z",Replacer.ReplaceText,{"Generation"})
in
    #"Replaced Value8"
```

**What the Employees query does**

| Step | Purpose |
|---|---|
| Promoted Headers / Changed Type | Use the first row as headers and enforce a data type on every column |
| Replaced Value (`Channel Group`) | Standardize the localized label for "Other" to the English `Other` |
| Removed Old Months → Added … → Removed Columns | Drop helper columns (hire/exit month, hire/exit YTD flags, hire year); date logic is handled by `Calendar` |
| Replaced Value (`Generation`) | Replace `Invalid Date` with `Unknown`, then assign those records to `Gen Z` after the birth-date correction |
| Sorted Rows | Sort by `Birth Date` (descending) |
| Replaced Value (`Birth Date`, `Birth Year`) | Correct four implausible birth dates (2011/2012 → 2001/2002) and the matching birth years |

### Quota

```powerquery
let
    Source = Excel.Workbook(File.Contents("<DataFolder>\Quota.xlsx"), null, true),
    Quota_Sheet = Source{[Item="Quota",Kind="Sheet"]}[Data],
    #"Promoted Headers" = Table.PromoteHeaders(Quota_Sheet, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Year", Int64.Type}, {"Department", type text}, {"Approved Headcount", Int64.Type}, {"Hiring Quota", Int64.Type}})
in
    #"Changed Type"
```

---

## Data quality rules

| Rule | Where it is applied | Effect |
|---|---|---|
| Strict data types on all columns | Power Query | Prevents silent text-to-number and date errors |
| Implausible birth dates corrected | Power Query (Employees) | Keeps age, generation and birth year consistent |
| `Salary Check` flag (Within / Above / Below Band, No Band, Missing, Invalid) | Source file → used in DAX | `Invalid` salaries (zero values and extreme outliers) are excluded from `[Avg Salary]` and `[Total Payroll]` |
| Defensive division | DAX (`DIVIDE`) | No divide-by-zero errors in ratios |
| Single source of truth for departments | Relationships | Employees and Quota are filtered by the same `Departments` table |
