# Excel Workbook Documentation — `Sales_April_2019_BI_Solution_FINAL.xlsx`

This workbook already existed when I started this project — my job here was to document how it's
built, not to build it from scratch. I went sheet by sheet, traced where each number comes from,
and re-ran the validation checks myself rather than trusting the labels.

## 1. Workbook structure

Nine sheets, laid out roughly in the order you'd want to read them if you were seeing this for
the first time:

| Sheet | Purpose |
|---|---|
| Cover | Title page: "April 2019 Sales Intelligence Dashboard" |
| Instructions | How to use the slicers and navigate the workbook |
| Raw Data | Unmodified source export, before any cleaning |
| Clean Data | De-duplicated, validated, feature-engineered dataset — the source of truth for the SQL, Python, and Power BI work in this project |
| Data Model | Pre-aggregated reference tables (revenue by category, by day, etc.) feeding the dashboard charts |
| Calculations | Named KPI metrics and the formulas behind them |
| Pivot Tables | The PivotTables (by day, by weekday, by product, etc.) driving the dashboard visuals |
| Filter Engine | A slicer/parameter panel that drives dynamic KPI cells through formulas |
| Dashboard | The final KPI cards and charts, sourced entirely from the sheets above |

## 2. Data source

Raw Data and Clean Data cover the same underlying transactions — April 1 to May 1, 2019 (a few
orders land in the first hours of May 1, carried over from late April 30 shopping). 18,267 order
lines across 17,537 distinct orders.

## 3. What the cleaning step actually did

Comparing Raw Data to Clean Data shows the pipeline:
- Dropped exact duplicate rows
- Dropped rows missing Order ID, Product, or Order Date
- Standardized Order Date to a consistent datetime format
- Added a Category column, mapping each of the 19 products into one of 7 business categories
- Added Day, Hour, Day of Week, and Week columns derived from Order Date

I re-ran the validation myself instead of taking "Clean Data" at face value: zero nulls, zero
duplicate rows, zero rows where Qty × Price doesn't match Sales ($). It checks out.

## 4. Data dictionary — Clean Data

| Column | Type | Description |
|---|---|---|
| Order ID | Integer | Transaction identifier. Not unique per row — an order with multiple products spans multiple rows. |
| Product | Text | Product name (19 distinct values). |
| Qty Ordered | Integer | Units of this product on this line. |
| Price Each | Currency | Unit price at time of sale. |
| Order Date | Datetime | Transaction timestamp. |
| City | Text | Delivery/purchase city (9 distinct values). |
| State | Text (2-letter) | US state abbreviation (8 distinct values). |
| Sales ($) | Currency | Line revenue = Qty Ordered × Price Each. |
| Day | Integer | Day of month (1–31), calculated. |
| Hour | Integer | Hour of day (0–23), calculated. |
| Day of Week | Text | Full weekday name, calculated. |
| Week | Integer | ISO week number, calculated. |
| Category | Text | Business category (7 values), mapped from Product. |

## 5. KPI formulas (Calculations sheet)

Same headline KPIs as the SQL and Python layers — I checked all three tools reconcile before
relying on any of them:

- Total Revenue — `SUM('Clean Data'!Sales ($))`
- Total Orders — count of distinct Order IDs
- Units Sold — `SUM('Clean Data'!Qty Ordered)` → 20,546
- Avg Order Value — Total Revenue ÷ Total Orders → $193.57
- Top Product / Top City — MAX-based lookups against the pivot tables
- Data Quality % — `=18267/18376` → 99.4%. I traced this formula directly in the
  Calculations sheet rather than guessing at it: it's the row-retention rate from
  cleaning (18,267 rows kept ÷ 18,376 rows in the original raw extract before
  cleaning), **not** a residual quality issue inside the Clean Data tab itself.
  The two numbers aren't in conflict — Section 3 confirms the *final* Clean Data
  tab is 100% clean (0 nulls, 0 duplicates, 0 calculation mismatches); this metric
  separately answers "how much of the raw extract survived cleaning," which is a
  useful health check in its own right (a sudden drop from ~99.4% in a future
  monthly refresh would be worth investigating, even though the surviving rows
  would still be clean).
- Peak Hour / Peak Day — the hour/weekday with the highest aggregated revenue

## 6. Assumptions I made

- This is one business selling consumer electronics across 9 US cities in April 2019. There's no
  multi-currency, tax, or returns/refunds field, so every KPI here is gross revenue, not net.
- There's no persistent customer identifier — Order ID is the finest grain available, so anything
  described as "customer analysis" in this project is really order/basket-level analysis, not
  repeat-customer analysis (also flagged in `SQL/08_advanced_basket_and_segmentation.sql`).

## 7. What I'd improve if I were maintaining this

1. Add a Profit Margin column once a cost/COGS field exists — right now every KPI in this
   workbook is revenue-only, with no visibility into what's actually profitable.
2. Add a Basket Size helper column (a COUNTIFS on Order ID) directly in Clean Data, so PivotTables
   can reference it without a separate step — right now the basket/cross-sell analysis only
   exists in SQL and Python, not in the workbook itself.
3. Convert the Clean Data range to a proper Excel Table (Ctrl+T) if it isn't already, so
   PivotTables and formulas extend automatically as new months get appended.
4. ~~Add a "Refresh Date" cell on the Cover sheet~~ — done. There's now a small line just above
   the "Prepared by" credit on the Cover sheet: *"Data as of: May 1, 2019 (source extract) |
   Workbook last refreshed: N/A"*. The "last refreshed" half is intentionally left as a manual
   field — it should be updated by hand each time Clean Data is replaced with a new month's
   extract, so anyone opening the file later knows whether they're looking at April's numbers or
   a stale copy.
