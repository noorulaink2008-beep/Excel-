# Montgomery County Fleet & Equipment Inventory

A two-part Microsoft Excel project focused on preparing fleet inventory data, performing spreadsheet calculations, analysing department and equipment-category distributions, and presenting findings through PivotTables, charts, and dashboards.

## Project Overview

This project is organised into two complementary workbooks:
1. **Part 1 — Data Cleaning, Preparation & Inventory Insights**
2. **Part 2 — Calculations, PivotTables & Dashboard**

The two workbooks demonstrate different stages of an Excel analytics workflow, from source-data preparation to summary analysis and dashboard reporting.

## Part 1 — Data Cleaning, Preparation & Inventory Insights

**Workbook:** `Montgomery_County_Fleet_Inventory_Part_1_Data_Cleaning.xlsx`

### Data Preparation
- Reviewing duplicate records and data-quality issues.
- Checking and removing blank rows.
- Consolidating department information that was split across two columns.
- Standardising equipment-class text where required.
- Reviewing spelling and text consistency.
- Formatting source and cleaned worksheets for readability.

### Workbook Structure

| Worksheet | Purpose |
|---|---|
| **Raw Data** | Original source data retained separately. |
| **Montgomery_Fleet_Equipment_Inve** | Cleaned and consolidated inventory data, formatted as the Excel Table `tbl_CleanedInventory`. |
| **Cleaning_Summary** | Cleaning activity log, summary metrics, department analysis, equipment-category analysis, KPI cards, and charts. |

### Reported Inventory Summary
- **531** total fleet units.
- **13** departments represented.
- **15** equipment categories represented.
- **General Services** is the largest department, with **202** units.

Visual analysis includes department-wise fleet distribution, fleet distribution by equipment category, and the top five departments by fleet size.

## Part 2 — Calculations, PivotTables & Dashboard

**Workbook:** `Montgomery_County_Fleet_Inventory_Part_2_Analysis_Dashboard.xlsx`

The second workbook extends the analysis through Excel functions, PivotTables, charts, and a consolidated dashboard.

### Calculation Practice

| Function | Reported result |
|---|---:|
| SUM | 1,582 |
| AVERAGE | 32.28571429 |
| COUNT | 49 |
| MAX | 379 |
| MIN | 1 |

### PivotTable Analysis
Three PivotTables examine:
- Department-level equipment totals.
- Department and equipment-class breakdown.
- Equipment-class totals.

### Dashboard Components
- KPI cards for **1,582 total equipment units**, **12 departments**, and **14 equipment classes**.
- Department distribution chart.
- Equipment-class distribution chart.
- Key analytical insights.

### Workbook Structure

| Worksheet | Purpose |
|---|---|
| **Raw Data** | Source dataset for the analysis. |
| **Montgomery_Fleet_Equipment_Inve** | Working dataset and calculation examples. |
| **Pivot Table 1** | First PivotTable analysis. |
| **Pivot Table 2** | Second PivotTable analysis. |
| **Pivot Table 3** | Third PivotTable analysis. |
| **Dashboard** | KPI cards, charts, and key findings. |

*The figures are reported separately for each workbook. Part 1 and Part 2 have different summary scopes and should not be combined as if they were one common KPI set.*

## Skills Demonstrated
- Data cleaning and preparation
- Duplicate and blank-row review
- Spell checking and text standardisation
- Consolidating and structuring columns
- Excel Tables and structured data
- Worksheet formatting
- SUM, AVERAGE, COUNT, MAX, and MIN
- Department and equipment-category analysis
- PivotTable creation and summarisation
- Chart creation and formatting
- KPI cards and dashboard layout
- Communicating findings through concise analytical summaries

## Tools and Techniques
- Microsoft Excel
- Excel Tables
- Excel formulas and functions
- PivotTables
- Excel charts
- Dashboard design

## How to Explore the Workbooks
1. Download the two Excel workbooks from this branch.
2. Open them in Microsoft Excel desktop.
3. In Part 1, review **Raw Data**, the cleaned inventory worksheet, and **Cleaning_Summary**.
4. In Part 2, review the calculation examples, three PivotTables, and **Dashboard**.
5. Compare the two workbooks as separate stages of the inventory analysis workflow.

## Repository Contents
```
Montgomery-Fleet-Inventory/
├── Montgomery_County_Fleet_Inventory_Part_1_Data_Cleaning.xlsx
├── Montgomery_County_Fleet_Inventory_Part_2_Analysis_Dashboard.xlsx
└── README.md
```

## Learning Context
This project forms part of an ongoing Excel learning and data analytics portfolio, demonstrating practical application of spreadsheet preparation, calculations, analysis, and reporting.
