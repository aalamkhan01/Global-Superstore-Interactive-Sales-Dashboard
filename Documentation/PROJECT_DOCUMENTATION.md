# Project Documentation — Global Superstore Dashboard

## 1. Business context

Retail order data can be difficult to interpret when it is viewed only as a long transaction table. A dashboard makes the information easier to scan by grouping the data into meaningful summaries and visual views.

## 2. Objective

The objective of this project is to provide an interactive Excel report for exploring sales and profitability performance across the available dimensions in the Global Superstore dataset.

## 3. Workbook inventory

The supplied workbook contains these worksheets:

- `Sales_DashBoard`
- `Pivot_Dashboard`
- `KPI CARDS`
- `PATTERNS & TRENDS`
- `ORDERS`
- `Sheet4`

The `ORDERS` sheet contains approximately 51,290 data rows plus a header. The workbook package contains 11 PivotTable definitions, 9 chart definitions and slicer components.

## 4. Analysis workflow

1. **Source data:** review the order-level records in the `ORDERS` sheet.
2. **Preparation:** inspect the Power Query steps in Excel and confirm the transformations applied to the source.
3. **Summarisation:** use the existing PivotTables to aggregate the data for reporting.
4. **Visualisation:** review the charts and KPI presentation on the dashboard sheets.
5. **Interaction:** use the available slicers to filter the dashboard and compare views.

> Interview note: describe only the cleaning and transformation steps that you can demonstrate in the actual Power Query Editor. Do not claim that a particular issue was fixed unless you can show the applied step.

## 5. Suggested live demonstration

1. Open `Sales_DashBoard` and give a 20–30 second overview.
2. Explain the business question the dashboard is intended to answer.
3. Select one slicer value and show the connected visuals responding.
4. Open a supporting PivotTable and explain how it summarises the source data.
5. Briefly show the source-data sheet and Power Query Editor if asked how the data was prepared.

## 6. Interview explanation

“I created an interactive sales dashboard in Microsoft Excel using the Global Superstore order dataset. The purpose was to make sales and profitability information easier to explore. I organised the workbook into dashboard, KPI, trend and source-data sheets. I used PivotTables to summarise the order data, charts to present the summaries visually, and slicers to let users filter the report interactively. This project helped me practise data organisation, summarisation and communicating information through a dashboard.”

Adjust this explanation to match the exact fields, KPIs, transformations and insights visible in your workbook.

## 7. Questions to prepare

- What business question does the dashboard answer?
- Which KPIs are displayed, and how are they calculated?
- What fields are available in the source dataset?
- Which Power Query transformations did you apply, and why?
- Why did you use PivotTables rather than only formulas?
- Which charts did you choose, and what does each communicate?
- Which slicers are available, and which visuals do they control?
- What insight did you find from the data? Support it with a value from the workbook.
- What would you improve if you developed the dashboard again?

## 8. Limitations and next improvements

Potential improvements include adding a concise data dictionary, documenting verified business findings with values, adding a clean dashboard screenshot, and recording the exact Power Query transformation steps.
