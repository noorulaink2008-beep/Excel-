# Cafe Sales Performance Dashboard

An Excel-based sales analytics project that transforms a messy cafe transaction dataset into a structured analysis workbook with data preparation, PivotTables, PivotCharts, KPI summaries, and a dashboard.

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
| **Dashboard** | Seven KPI cards, eight charts, slicers, and a date timeline. |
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
| Days of Week | Weekday extracted from Transaction Date; blank dates are explicitly labelled `Unknown`. |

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

### Interactive Controls and KPI Behaviour

The workbook contains four slicers:
- Payment Method
- Location
- Total Spent
- Transaction Date (Month)

It also includes a Transaction Date timeline.

The slicers and timeline are intended to filter the connected PivotTable/PivotChart analysis. During final review, worksheet protection was found to be enabled and was removed to allow dashboard objects to be selected during troubleshooting.

**KPI limitation:** The seven KPI cards are not all driven by slicer-responsive PivotTable calculations. Some values are based on full-dataset calculations and some are manually displayed. Therefore, KPI values should be interpreted as overall workbook summaries and should not be assumed to change with every slicer selection.

## Validation and Final Review Updates

The following checks and corrections were made during the final review:

- **Blank-date weekday handling:** The weekday formula was updated to check for a blank Transaction Date first and return `Unknown`, rather than assigning a weekday to a blank date. The formula used is:
  ```excel
  =IF([@[Transaction Date]]="","Unknown",TEXT([@[Transaction Date]],"dddd"))
  ```
- **Amount validation check:** A temporary `Amount_Check` helper column was used to compare `Total_Spent` with `Quantity × Price Per Unit`, while flagging rows with missing values in the checked fields.
- **Validation results:** 8,436 rows were marked `Match`, 954 were marked `Check Missing`, and 269 were marked `Review` (9,659 rows in total).
- These labels are validation flags, not proof that every flagged row is erroneous. The 269 `Review` rows were not automatically overwritten because differences may require source-level investigation or business context.
- The original source data and main cleaned transaction values were not changed solely to force the validation check to match.

### Remaining Data Considerations

- Some cleaned records contain unresolved values such as `Unknown` or `N/A`, and zero unit-price values may require interpretation.
- Some calculated profit values are negative. These should be reviewed as potential pricing, cost, or source-data exceptions rather than automatically treated as formula errors.
- The amount validation flags should be investigated before any values are changed. The workbook does not assume that every difference is an error.

These limitations are documented to make the analysis transparent and avoid overstating the reliability of the findings.

## Tools and Excel Techniques

- Microsoft Excel
- Power Query
- XLOOKUP and VLOOKUP
- IF and IFERROR
- Excel date and text functions
- Calculated columns and data validation checks
- PivotTables and PivotCharts
- Slicers and Timeline
- Conditional Formatting
- KPI and dashboard design
- Worksheet protection and object-selection review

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
