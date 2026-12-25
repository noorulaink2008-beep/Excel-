# ☕ Cafe Sales Performance Dashboard

An end-to-end Excel analytics project that cleans a messy, real-world cafe transactions dataset and turns it into an interactive sales & profitability dashboard — built entirely with Microsoft Excel (Power Query, PivotTables, PivotCharts, Slicers, and a Timeline).

![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-blue)
![Status](https://img.shields.io/badge/status-complete-success)

---

## 📌 Project Overview

This project analyzes 10,000 cafe sales transactions to identify sales trends, evaluate product performance, understand customer payment preferences, and monitor business profitability. The final deliverable is a single workbook with an interactive dashboard and KPI summary that supports data-driven business decisions.

**File:** `Cafe_Sales_Dashboard_Final.xlsx`

## 📂 Dataset

- **Source:** [Cafe Sales — Dirty Data for Cleaning Training (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)
- **Size:** 10,000 transaction records
- **Fields:** Transaction ID, Item, Quantity, Price Per Unit, Total Spent, Payment Method, Location, Transaction Date
- **Nature:** The dataset is *intentionally dirty* — it contains missing values, `"UNKNOWN"` and `"ERROR"` placeholder strings, and inconsistent entries, making it a realistic case study for data cleaning practice.

## 🗂️ Workbook Structure

| Sheet | Purpose |
|---|---|
| **Raw Data** | The original, unmodified 10,000-row dataset as downloaded from Kaggle. |
| **Cleaned_cafe_sales** | The cleaned dataset (9,659 rows) with calculated columns added for analysis. |
| **Lookup** | A small reference table mapping each `Item` to its `Category` and `Cost_Price`, used by XLOOKUP/VLOOKUP. |
| **Pivot Sheet** | PivotTables (and their matching PivotCharts) breaking revenue, profit, and transaction counts down by item, payment method, location, category, order size, day of week, and month. |
| **Dashboard** | The single-page interactive dashboard: KPI cards, 8 charts, 3 slicers, and a timeline, all driven by the pivot data. |
| **Summary** | A written project summary — overview, cleaning steps, calculated fields, tools used, key insights, and business recommendations. |

## 🧹 Data Cleaning Process

Cleaning was performed in **Power Query**. Across the raw 10,000 rows, a significant share of fields were missing or invalid before cleaning, for example:

| Column | Blank / missing | `"UNKNOWN"` / `"ERROR"` flags |
|---|---|---|
| Item | 333 | 636 |
| Quantity | 138 | 341 |
| Price Per Unit | 179 | 354 |
| Total Spent | 173 | 329 |
| Payment Method | 2,579 | 599 |
| Location | 3,265 | 696 |
| Transaction Date | 159 | 301 |

The cleaning workflow:
- Identified and handled missing, unknown, and invalid values.
- Reviewed inconsistent entries in categorical columns (`Item`, `Payment Method`, `Location`).
- Checked and corrected data types and date formatting.
- Prepared the cleaned dataset for PivotTable/PivotChart analysis.
- Validated row counts and totals before building the dashboard.

> **Note:** Some missing/unknown values intentionally remain in `Cleaned_cafe_sales` (e.g., `Category = "Unknown"`, blank `Location`) where the original information could not be recovered. These should not be treated as confirmed values — they are preserved transparently rather than guessed at.

After cleaning, the working dataset (`Cleaned_cafe_sales`) contains **9,659 transactions** spanning **January 1, 2023 – December 31, 2023**.

## 🧮 Calculated Fields

The following columns were engineered on top of the cleaned data to enrich it for analysis:

- **Category** — product category looked up via `XLOOKUP` against the `Lookup` table.
- **Cost_Price** — unit cost looked up via `VLOOKUP` against the `Lookup` table.
- **Profit** — `Total_Spent − (Cost_Price × Quantity)`.
- **Profit_Margin_%** — profit expressed as a percentage of revenue.
- **Order_Size** — orders bucketed into *Small*, *Medium*, and *Bulk* based on quantity.
- **Days of Week** — weekday extracted from `Transaction Date`.

## 📊 Dashboard Features

The **Dashboard** sheet brings everything together on one page:

**KPI cards:**
- Total Revenue: **$84,579**
- Total Transactions: **9,659**
- Average Order Value: **$8.76**
- Total Profit: **$48,663.40**
- Best Selling Item: **Coffee (3,425 units)**
- Highest Revenue Item: **Salad ($15,832)**
- Highest Profit Item: **Smoothie ($8,169.70)**

**Charts (8):**
- Revenue by Item (bar)
- Revenue by Payment Method (pie)
- Revenue by Location (pie)
- Revenue trend by month (line)
- Revenue by Category (doughnut)
- Profit by Item (bar)
- Order Size Distribution (bar)
- Revenue by Day of Week (bar)

**Interactivity:**
- **Slicers** for Payment Method, Location, and Total Spent
- A **Timeline** slicer on Transaction Date (filter by month)
- All charts and KPIs update live as filters are applied

## 🔍 Key Business Insights

- Coffee recorded the highest sales quantity, with 3,425 units sold.
- Salad generated the highest revenue among the analyzed items, at approximately $15,832.
- Smoothie generated the highest profit among the analyzed items, at approximately $8,169.70.
- Cookie recorded the lowest profit among items with available cost information, at approximately $1,647.50.
- Saturday is the strongest day for revenue, while weekday revenue is fairly evenly distributed.
- The dashboard allows users to explore revenue, profit, payment methods, locations, and sales trends through interactive filters.

## 💡 Business Recommendations

- Promote high-performing products such as Coffee to maintain strong sales volume.
- Explore opportunities to increase revenue from products with strong customer demand.
- Review the pricing and cost structure of lower-profit products such as Cookies.
- Use monthly and weekly sales trends to improve inventory and staff planning.
- Monitor incomplete transaction records to improve future data quality and reporting accuracy.
- Use the interactive dashboard regularly to track KPIs and support business decisions.

## 🛠️ Tools & Techniques Used

- **Microsoft Excel** — data analysis and dashboard development
- **Power Query** — data cleaning and transformation
- **XLOOKUP & VLOOKUP** — retrieving product category and cost data
- **Excel formulas** — profit, profit margin, and order-size calculations
- **PivotTables** — summarizing sales and profitability data
- **PivotCharts** — visualizing business performance
- **Slicers & Timeline** — interactive dashboard filtering
- **Conditional Formatting** — highlighting key values and patterns

## 🚀 How to Use

1. Download `Cafe_Sales_Dashboard_Final.xlsx` and open it in Microsoft Excel (desktop version recommended for full slicer/timeline support).
2. Go to the **Dashboard** sheet.
3. Use the slicers (Payment Method, Location, Total Spent) and the Transaction Date timeline to filter the data.
4. Watch the KPI cards and charts update automatically.
5. Refer to the **Summary** sheet for the full write-up of methodology and findings, and to **Pivot Sheet** / **Cleaned_cafe_sales** to inspect the underlying calculations.

## 📁 Repository Contents

```
├── Cafe_Sales_Dashboard_Final.xlsx   # Full workbook (raw data, cleaning, pivots, dashboard, summary)
└── README.md                         # Project documentation (this file)
```

## 📜 Data Source & License

Original dataset: [Cafe Sales — Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training), used here for data cleaning and analysis practice. Please refer to the Kaggle page for the dataset's license terms.
