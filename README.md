# Cafe Sales Performance Dashboard

An Excel-based sales analytics project that transforms a deliberately messy cafe transaction dataset into a structured analysis workbook with PivotTables, PivotCharts, KPI summaries, and an interactive dashboard.

## Project Overview

This project explores cafe sales activity across 10,000 source transaction records. The analysis focuses on revenue, product performance, payment methods, order patterns, and estimated profitability.

**Main workbook:** [Cafe_Sales_Dashboard_Final.xlsx](Cafe_Sales_Dashboard_Final.xlsx)

## Dataset

- **Source:** [Cafe Sales — Dirty Data for Cleaning Training (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)
- **Original records:** 10,000
- **Working cleaned records:** 9,659
- **Original fields:** Transaction ID, Item, Quantity, Price Per Unit, Total Spent, Payment Method, Location, and Transaction Date.
- **Period represented:** 2023

The source data includes missing values and placeholder entries such as `UNKNOWN` and `ERROR`. Unrecoverable values are not treated as confirmed facts.

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| **Raw Data** | Original source transactions retained for reference. |
| **Cleaned_cafe_sales** | Prepared transaction data with additional analytical fields. |
| **Lookup** | Item-to-category and item-to-cost reference table. |
| **Pivot Sheet** | PivotTable summaries and supporting PivotCharts. |
| **Dashboard** | KPI cards, eight charts, slicers, and a date timeline. |
| **Summary** | Project methodology, calculated fields, findings, and recommendations. |

## Data Preparation and Analysis

The project workflow includes data review and cleaning in Excel/Power Query, followed by analytical calculations and summaries.

Key preparation activities:
- Review missing, unknown, and invalid source values.
- Standardise categorical fields where possible.
- Check data types and date formatting.
- Retain the original source sheet for traceability.
- Prepare the working dataset for PivotTable analysis.

### Calculated Fields

| Field | Method |
|---|---|
| Category | `XLOOKUP` against the Lookup sheet |
| Cost_Price | `VLOOKUP` against the Lookup sheet |
| Profit | `Total_Spent - (Quantity × Cost_Price)` |
| Profit_Margin_% | Profit divided by Total_Spent, with error handling |
| Order_Size | Quantity-based Small, Medium, and Bulk groups |
| Days of Week | Weekday extracted from Transaction Date |

## Dashboard Highlights

The Dashboard sheet contains seven KPI cards:

| KPI | Workbook value |
|---|---:|
| Total Revenue | $84,579 |
| Total Transactions | 9,659 |
| Average Order Value | $8.76 |
| Total Profit | $48,663.40 |
| Best Selling Item | Coffee — 3,425 units |
| Highest Revenue Item | Salad — $15,832 |
| Highest Profit Item | Smoothie — $8,169.70 |

### Visual Analysis

The dashboard includes eight charts covering:
- Revenue by item
- Revenue by payment method
- Revenue by location
- Monthly revenue trend
- Revenue by category
- Profit by item
- Order-size distribution
- Revenue by weekday

### Interactive Controls

The workbook contains four slicers:
- Payment Method
- Location
- Total Spent
- Transaction Date (Month)

It also includes a Transaction Date timeline.

**Important:** The PivotCharts are connected to the PivotTable filters. The KPI cards are not all connected to those filters: some are calculated from the full dataset and some are fixed displayed values. Therefore, the KPI cards should not be assumed to recalculate with every slicer selection.

## Data Quality Notes and Limitations

The following checks were identified during a technical review of the workbook:

- The cleaned worksheet contains **438 blank transaction dates**.
- The current weekday formula applies `TEXT(date,"dddd")` without first checking for a blank date. The cached results classify those blank dates as **Saturday**, so the weekday chart is not reliable until this is corrected.
- **310 records** have a Total_Spent value that differs from Quantity multiplied by Price Per Unit. These records should be investigated against the source data before treating the fields as reconciled.
- The cleaned data still contains unresolved categories such as `Unknown` and `N/A`, as well as zero unit-price values.
- Some calculated profit values are negative. These should be reviewed as potential pricing, cost, or source-data exceptions rather than automatically treated as formula errors.

These limitations are documented to make the analysis transparent and avoid overstating the reliability of the findings.

## Tools and Excel Techniques

- Microsoft Excel
- Power Query
- XLOOKUP and VLOOKUP
- IF and IFERROR
- Excel date and text functions
- Calculated columns
- PivotTables and PivotCharts
- Slicers and Timeline
- Conditional Formatting
- KPI and dashboard design

## How to Explore the Workbook

1. Open `Cafe_Sales_Dashboard_Final.xlsx` in Microsoft Excel desktop for the best compatibility with PivotTables, slicers, and the timeline.
2. Start with the **Dashboard** sheet for the visual overview.
3. Use the slicers and timeline to filter the PivotChart analysis.
4. Open **Pivot Sheet** to inspect the underlying summaries.
5. Review **Cleaned_cafe_sales**, **Lookup**, and **Summary** to understand the calculations and methodology.

## Repository Contents

```
Cafe-Sales-Dashboard/
├── Cafe_Sales_Dashboard_Final.xlsx
└── README.md
```

## Dataset Attribution

The source dataset is available on [Kaggle — Cafe Sales: Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training). Refer to the dataset page for its licensing and usage terms.
