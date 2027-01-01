# Global Superstore Interactive Sales Dashboard

An Excel-based sales analysis project built to explore retail performance across product, customer, order and geographic dimensions.

## Project objective

Turn a detailed order-level dataset into an interactive reporting workbook that helps a user explore sales and profitability patterns, compare business segments and regions, and review trends without manually filtering the raw records.

## Tools and techniques

- **Microsoft Excel** — workbook, analysis and dashboard presentation
- **PivotTables** — summarising and grouping order data
- **PivotCharts** — visualising aggregated results
- **Slicers** — interactive filtering of dashboard views
- **Power Query** — data preparation (describe only the transformation steps you can demonstrate in the workbook)

## Workbook structure

The inspected workbook contains these worksheets:

| Worksheet | Purpose |
|---|---|
| `Sales_DashBoard` | Main sales dashboard |
| `Pivot_Dashboard` | Pivot-based dashboard view |
| `KPI CARDS` | KPI card calculations / presentation |
| `PATTERNS & TRENDS` | Trend and pattern analysis |
| `ORDERS` | Order-level source data |
| `Sheet4` | Supporting worksheet |

The `ORDERS` sheet contains approximately 51,290 data rows plus a header. The workbook package includes PivotTables, charts and slicer components.

## How to explore

Once the Excel workbook has been added to the **Dashboard** folder:

1. Download and open it in Microsoft Excel.
2. Start with `Sales_DashBoard` and review the KPI cards and charts.
3. Use the available slicers to filter the dashboard.
4. Review the supporting PivotTables and `PATTERNS & TRENDS` worksheet to understand the summaries behind the visuals.

## Repository contents

- `Documentation/` — project notes and interview walkthrough
- `Dashboard/` — intended location for the Excel workbook
- `Screenshots/` — intended location for dashboard preview images

**Workbook upload status:** The original workbook has been inspected, but its binary file has not yet been committed. The current GitHub connection supports text-file commits but does not expose a direct binary-file upload action. Add `Superstore Dashboard Excel.xlsx` to the `Dashboard/` folder to complete the repository.

## Key learning outcomes

- Structuring a multi-sheet Excel analysis workbook
- Summarising transactional data with PivotTables
- Presenting KPIs and trends visually
- Building an interactive dashboard experience with slicers
- Communicating analytical information through a dashboard

## Notes

The exact business conclusions and numerical insights should be read directly from the workbook rather than assumed from the project title. Use the workbook as the source of truth for values and interpretations.

## Author

**Aalam Khan**
