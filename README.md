# IT Project Financials: Budget vs. Forecast Analysis

A Power BI report that compares approved budgets against updated cost forecasts for a portfolio of 30 fictional IT projects, built to flag which projects are trending over budget for leadership review.

Note: All project, budget, and personnel data is fictional and was created for portfolio purposes only.

## Business Scenario

As a data analyst supporting an IT department, I built a financial report for leadership that tracks how IT projects are performing against their approved budgets. The report answers three questions:

1. How much are we spending overall, and is it on plan?
2. Which projects are trending over budget?
3. Is the overrun coming from internal labor or external/contractor costs?

## Data Sources

Three source workbooks, joined on Project ID and Project Name:

- **Project_Budget.xlsx** - Project ID, Project Name, Internal Budget, External Budget, Total Budget
- **Project_Forecast.xlsx** - Project ID, Project Name, Internal Forecast, External Forecast, Total Forecast
- **Project_Managers.xlsx** - Project ID, Project Name, Project Manager

## Tools Used

- Excel for source data
- Power Query for import and cleanup
- Power BI Desktop for data modeling and the report
- DAX for the variance calculations

## Data Model

A star schema with one dimension table (Projects) and two fact tables (Project Budget, Project Forecast), joined on Project ID.

## Key Measures

```DAX
Total_Budget = SUM('Project Budget'[Total Budget])
Total_Internal_Budget = SUM('Project Budget'[Internal Budget])
Total_External_Budget = SUM('Project Budget'[External Budget])

Total_Forecast = SUM('Project Forecast'[Total Forecast])
Total_Internal_Forecast = SUM('Project Forecast'[Internal Forecast])
Total_External_Forecast = SUM('Project Forecast'[External Forecast])

Forecast_Variance $ = [Total_Budget] - [Total_Forecast]
Forecast_Variance_% = ([Total_Budget] - [Total_Forecast]) / [Total_Budget]

Internal_Forecast_Variance_$ = [Total_Internal_Budget] - [Total_Internal_Forecast]
External_Forecast_Variance_$ = [Total_External_Budget] - [Total_External_Forecast]
```

Variance is Budget minus Forecast, so a positive number means the project is under budget and a negative number means it's trending over budget.

## Report Pages

**Portfolio Overview**
KPI cards for total budget, total forecast, and overall variance, plus a pivot table breaking each project down by internal/external budget vs. forecast. Slicers filter by Project Manager or Project Name.

**Project Performance**
A bar chart ranking projects by Forecast Variance %, sorted so the most over-budget projects show up first, with a variance-dollar table alongside it.

**Internal v External**
Two pivot tables comparing internal labor budget vs. forecast against external/contractor budget vs. forecast, to isolate where an overrun is coming from.

## Key Insight

Most projects in the portfolio land on or under budget. Two stand out: Network Infrastructure Upgrade is consistently over budget, and Data Center Relocation shows a one-time overrun. This mirrors a real leadership conversation, where most of the portfolio is healthy but a few projects need a closer look.

## Data Quality Note

Both fact tables load a couple of extra rows beyond the expected count. A leftover note row from the source Excel files is getting pulled in with a blank Project ID. Fix: add a filter step in Power Query to drop rows where Project ID is null.

## Next Steps

- Apply the Power Query null filter fix above
- Add conditional formatting on the variance table based on Forecast_Variance_%
- Publish to Power BI Service once a work email is available (current workaround is PDF export and uploading the .pbix directly to GitHub)

## Repo Structure

```
project-3-it-financials/
├── data/
│   ├── Project_Budget.xlsx
│   ├── Project_Forecast.xlsx
│   └── Project_Managers.xlsx
├── dashboard/
│   └── Project_Budget_to_Forecast.pbix
├── screenshots/
│   └── (dashboard page exports)
└── README.md
```
