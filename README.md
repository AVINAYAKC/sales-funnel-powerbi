# Sales Funnel Dashboard in Power BI

A three-page Power BI report for an insurance sales team. It answers three questions: are we on target, where do leads drop off, and which teams need help?

All data is **synthetic**. It covers 12,000 leads, 72 advisors and 12 teams from January to June 2025, and it is the same data used in [SQL for Sales Analytics](https://github.com/AVINAYAKC/sql-sales-analytics).

**[Download the report (.pbix)](https://github.com/AVINAYAKC/sales-funnel-powerbi/raw/main/Sales%20Funnel.pbix)** and open it in Power BI Desktop. The data is included, so nothing needs to be set up.

## Sales Overview

![Sales Overview page: KPI cards, premium against target by month, and target achievement by team](images/sales-overview.png)

A slow January is almost recovered by May, and the half year closes at 99.8% of target. The average hides a wide spread, from 124.6% for West Team 2 to 76.1% for West Team 3.

## Funnel and Conversion

![Funnel and Conversion page: lead funnel, conversion by source and product, and booking cohorts](images/funnel-and-conversion.png)

The biggest loss comes after the visit, where only 31.6% go on to book. Referrals convert best at 18.7%. Leads that need a third appointment complete a visit 63.2% of the time, against about 80% for one or two.

## Team Performance

![Team Performance page: team scorecard, top 10 advisors and the 10 furthest below target](images/team-performance.png)

One row per team, with the best and the weakest advisors below it.

## Data model

A star schema with three fact tables (`Lead`, `Booking`, `Sales Target`) that share the same dimensions.

```mermaid
erDiagram
    Date ||--o{ Lead : "created on"
    Advisor ||--o{ Lead : owns
    Product ||--o{ Lead : "is for"
    Source ||--o{ Lead : "came from"
    Date ||--o{ Booking : "booked on"
    Advisor ||--o{ Booking : closes
    Product ||--o{ Booking : "is for"
    Source ||--o{ Booking : "came from"
    Date ||--o{ Sales_Target : "set for month"
    Advisor ||--o{ Sales_Target : "is given"
```

The model has 36 measures, grouped in folders: Funnel, Premium, Target, Advisors, and Text and colour.

## Details that keep the numbers right

- **Reschedules:** a lead can have up to three appointments. Power Query reduces them to one row per lead, so a rescheduled lead is counted once.
- **Recent months:** June leads have not had time to book yet. The cohort measure stays blank until every lead in the month has had the full window.

  ```dax
  IF ( CohortEnd + WindowDays <= LastDataDate, DIVIDE ( BookedInWindow, [Leads] ) )
  ```

- **Targets:** targets are set per advisor and month, not per product. When a product is selected, the target is left blank and a note explains why, instead of showing a wrong percentage.
- **Two dates:** the funnel page follows the month a lead was created. Premium follows the month it was booked.

## Row-level security

The `Region Access` role shows each person only their own regions. It matches the signed-in user to a table of emails and regions, so one role covers everyone.

To try it in Power BI Desktop, choose **Modeling > View as**, tick `Region Access` and **Other user**, and enter one of these:

| User | Sees | Advisors | Premium |
|---|---|---:|---:|
| `north.head@example.com` | North | 24 | 11,707,300 |
| `south.head@example.com` | South | 18 | 9,394,300 |
| `zonal.manager@example.com` | East, West | 30 | 14,551,600 |
| anyone else | nothing | | |

## Files

| Path | What it is |
|---|---|
| `Sales Funnel.pbix` | The full report with data |
| `Sales Funnel.pbip` | The same report as a Power BI project, so the model and pages can be read as text |
| `Sales Funnel.SemanticModel/definition/` | Tables, relationships, measures and the security role (TMDL) |
| `Sales Funnel.Report/definition/` | Pages and visuals (PBIR) |
| `data/` | The seven CSV files behind the report |

To refresh the data or open the `.pbip`, change the `DataFolder` parameter to the full path of your `data` folder, ending with a backslash (**Transform data > Edit parameters**), and then refresh.
