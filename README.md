# Monthly Sales Analysis & Dashboard (2017–2019)

An Excel-based sales analysis project that turns 36 months of order data into a summary dashboard, pivot tables, and charts.

**Author:** Md. Alfaz Nawaz Khan Shrabon
**File:** `Project_2.xlsx`
**Tools:** Microsoft Excel (Tables, structured references, named ranges, PivotTables, PivotCharts, dashboard layout)

---

## 1. Project Overview

The goal is to understand how the business performed month by month and year by year: how many orders came in, how much was sold, how much was lost to discounts and returns, and how much revenue was finally earned.

| Item | Detail |
|---|---|
| Period covered | January 2017 – December 2019 (36 months) |
| Granularity | One row per month |
| Total orders | 3,497 |
| Gross sales | 354,417.35 |
| Discounts | 11,213.78 (3.16% of gross) |
| Returns | 17,098.49 (4.82% of gross) |
| Net sales | 326,105.08 |
| Shipping | 56,858.10 |
| **Total revenue** | **382,965.88** |

> Currency is not stated in the source data, so values are shown without a symbol.

---

## 2. Workbook Structure

| Sheet | Purpose | Status |
|---|---|---|
| `Sheet3` | Cleaned monthly data (Excel Table `Table1`) with totals row | Done |
| `Dashboard` | KPI cards + revenue chart | Partly done |
| `Sheet1` | Two PivotTables and one PivotChart | Done, needs tidying |

### Data columns (`Sheet3`)

| Column | Meaning |
|---|---|
| Month, Year | Period |
| Total Orders | Number of orders in the month |
| Gross Sales | Sales before deductions |
| Discounts | Discounts given (stored as negative) |
| Returns | Refunds for returned orders (stored as negative) |
| Net Sales | Gross Sales + Discounts + Returns |
| Shipping | Shipping charged |
| Revenue | Net Sales + Shipping |
| Discount_Cleaned | Discounts converted to positive values (`=-[Discounts]`) |
| Retutn_cleaned | Returns converted to positive values (`=-[Returns]`) |

---

## 3. Completed Work

- [x] **Data entry and structuring:** 36 months of data organised into an Excel Table (`Table1`).
- [x] **Calculated columns:** `Discount_Cleaned` and `Retutn_cleaned` are built with structured-reference formulas so negative values can be reported as positive amounts.
- [x] **Totals row:** sums for orders, gross sales, discounts, returns, net sales, shipping and revenue.
- [x] **Named ranges:** `total_orders`, `gross_sales`, `discounts`, `returns`, `net_sales`, `shipping`, `total_sales` all point to the Table's totals row.
- [x] **Dashboard KPI cards:** Total Orders, Total Gross Sales, Total Returns, Total Revenue, each driven by a named range.
- [x] **Dashboard chart:** bar chart "Revenue across the year" showing revenue per year.
- [x] **PivotTable 1:** Sum of Revenue by Year.
- [x] **PivotTable 2:** Sum of Net Sales by Month (rows) × Year (columns), with grand totals.
- [x] **PivotChart:** clustered bar chart of monthly Net Sales for 2017, 2018 and 2019.
- [x] **Consistency check:** Net Sales matches Gross + Discounts + Returns in all 36 rows.

---

## 4. Key Findings (from the data)

- **Steady growth:** revenue rose from 103,497 (2017) to 123,568 (2018), up 19.4%, then to 155,900 (2019), up 26.2%.
- **Orders grew faster than revenue:** orders went from 836 to 1,141 to 1,520, so revenue per order fell from about 123.8 to 108.3 to 102.6.
- **Strong Q4 seasonality:** November and December made up 24.4% of revenue in 2017, 23.2% in 2018 and 39.1% in 2019.
- **Best month:** December 2019 (revenue 33,306.46, 342 orders). **Weakest month:** March 2017 (5,296.53).
- **Returns are the larger leak:** returns (4.82% of gross) cost more than discounts (3.16%). The worst month was October 2019 (1,572.55 returned).
- **Discounts are rising:** discounts grew from 1,849 in 2017 to 6,252 in 2019.

---

## 5. Incomplete Parts and Known Issues

### Needs fixing

| # | Issue | Where | Suggested fix |
|---|---|---|---|
| 1 | Revenue does not equal Net Sales + Shipping in **January 2019** (off by 2.70: 7,615.91 vs 7,618.61 expected). All other 35 rows match. | `Sheet3`, row for Jan 2019 | Verify the source figure, then correct it or add a note |
| 2 | Column header typo: `Retutn_cleaned` | `Sheet3`, column K | Rename to `Return_cleaned` |
| 3 | Broken named range `Month` (`#REF!`) | Name Manager | Delete it |
| 4 | Default sheet names (`Sheet3`, `Sheet1`) in a confusing order | Workbook | Rename to `Data`, `Dashboard`, `Pivots` and reorder |
| 5 | Dashboard chart title "Revenue across the year" is misleading, since it shows revenue per *year* | `Dashboard` | Retitle "Revenue by Year" |
| 6 | The Net Sales by Month chart has no title or axis labels | `Sheet1` | Add title, axis titles, legend check |
| 7 | "Total Revenue" includes shipping, which is not explained anywhere | `Dashboard` | Add a short note, or label it "Revenue (incl. shipping)" |

### Not yet done

- [ ] **Dashboard is incomplete:** only 4 KPI cards and 1 chart. Discounts, Net Sales and Shipping have named ranges but no KPI card.
- [ ] **Monthly trend is missing from the dashboard:** the monthly Net Sales chart sits on `Sheet1`, not on `Dashboard`.
- [ ] **No interactivity:** no slicers (Year, Month) or timeline.
- [ ] **Missing metrics:** average order value, discount rate %, return rate %, growth % (MoM / YoY).
- [ ] **Missing visuals:** order-volume trend, discounts vs returns comparison, and a Q4 seasonality view.
- [ ] **No written insights on the dashboard:** the findings above exist only in this README.
- [ ] **No data documentation:** source, currency and the definition of each column are not recorded in the workbook.
- [ ] **No forecasting:** no trend line or projection for 2020.
- [ ] **No deeper breakdowns:** the data has no product, category, customer or region columns, so the analysis stops at monthly totals.
- [ ] **No exported deliverable:** no PDF or screenshot of the final dashboard.

---

## 6. How to Use

1. Open `Project_2.xlsx` in Microsoft Excel (PivotTables and structured references work best in desktop Excel).
2. Go to `Dashboard` for the summary view.
3. Go to `Sheet1` for the pivots. After changing data in `Sheet3`, use **Data → Refresh All**.
4. To add a month, type directly below the last row of `Table1`, so formulas and named ranges extend automatically.

---

## 7. Suggested Next Steps (priority order)

1. Fix the Jan 2019 mismatch, the typo, and the broken `Month` name.
2. Rename sheets and retitle charts.
3. Add the missing KPI cards (Net Sales, Discounts, Shipping, AOV).
4. Move the monthly trend chart onto the dashboard and add Year slicers.
5. Add a short "Insights" box and a data-notes section.
6. Export the dashboard as PDF and add a screenshot to this README.

---

## 8. Skills Demonstrated

Excel Tables and structured references · named ranges · calculated columns · PivotTables and PivotCharts · KPI dashboard design · data validation checks · business metric analysis (net sales, returns, discounts, revenue)
