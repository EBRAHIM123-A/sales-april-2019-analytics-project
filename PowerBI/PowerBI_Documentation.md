# Power BI Report Documentation — `Sales_April_2019fnl.pbix`

Like the Excel workbook, this report already existed. I reverse-engineered its structure from the
`.pbix` file rather than rebuilding it, and I've been explicit below about which parts I could
confirm directly versus which parts I had to reconstruct.

## 1. Report overview

Five pages, all built on a single table (Clean Data — the same 18,267-row dataset used everywhere
else in this project):

| Page | Visual count | Purpose |
|---|---|---|
| Sales Performance Dashboard | 14 | Overview page — KPI cards + top-level charts |
| Executive Dashboard | 20 | Full KPI suite with slicers (Date, City, Product, Category) |
| Products Analysis | 15 | Product-level detail — top/bottom sellers, category mix |
| Time Analysis | 14 | Hourly, daily, weekly, weekday revenue patterns |
| Geographic Analysis | 11 | City/state revenue with a map visual |

I pulled the page names and visual counts directly from the report's `Report/Layout` definition,
so those numbers aren't estimates.

## 2. Data model

This is a single-table model — the report connects to one flat table (Clean Data) rather than a
normalized star schema. For a one-month, single-grain dataset that's a reasonable choice, but it
comes with a real limitation: there's no dedicated date table, and slicers (Date, City, Product,
Category, Day of Week) all filter directly against columns on the same flat table.

If this ever extends to multiple months, I'd move it to a proper star schema — `fact_sales` plus
`dim_product`, `dim_location`, `dim_date`, exactly as built in `SQL/01_schema_and_tables.sql`.
Beyond keeping the file smaller, this matters because time-intelligence functions like
`SAMEPERIODLASTYEAR` and `DATESMTD` don't work reliably without a table explicitly marked as a
date table — and right now, none exists here.

## 3. Fields used across the report

Pulled from the visuals' query definitions: `Order ID`, `Order Date`, `Product`, `City`, `State`,
`Category`, `Day of Week`, `Hour`, `Week`, `Qty Ordered`, `Price Each`, `Sales ($)`.

## 4. Measures already in the report

A quick caveat on how I got these: the `.pbix` file's internal data model is stored in Microsoft's
compressed VertiPaq binary format, which isn't human-readable outside Power BI Desktop. So the
measure *names* below are confirmed directly from the layout definition, but the DAX formula text
is reconstructed — I matched each formula to its measure name, its behavior, and the value it
displays on the dashboard, then cross-checked that value against the dashboard screenshots. These
should be pasted into Power BI Desktop and verified against the live model before relying on them.

| Measure | Reconstructed DAX | What it's for |
|---|---|---|
| Total Revenue | `Total Revenue = SUM('Clean Data'[Sales ($)])` | Headline revenue KPI card |
| Total Orders | `Total Orders = DISTINCTCOUNT('Clean Data'[Order ID])` | Counts actual transactions, not order lines |
| Total Quantity | `Total Quantity = SUM('Clean Data'[Qty Ordered])` | Units sold KPI card |
| Total Products | `Total Products = DISTINCTCOUNT('Clean Data'[Product])` | Catalog size (19), shown on Products Analysis |
| Total Cities | `Total Cities = DISTINCTCOUNT('Clean Data'[City])` | Geographic footprint (9) |
| Total States | `Total States = DISTINCTCOUNT('Clean Data'[State])` | Geographic footprint (8) |
| Average Revenue | `Average Revenue = DIVIDE([Total Revenue], [Total Products])` | Avg revenue per product ($178.66K, matches the Products Analysis card) |
| Average Selling Price | `Average Selling Price = DIVIDE(SUM('Clean Data'[Sales ($)]), SUM('Clean Data'[Qty Ordered]))` | Unit-weighted avg price ($165.22, matches Time Analysis card) |
| Peak Sales Hour | `Peak Sales Hour = CALCULATE(SELECTEDVALUE('Clean Data'[Hour]), TOPN(1, VALUES('Clean Data'[Hour]), CALCULATE([Total Revenue]), DESC))` | The single highest-revenue hour (19 = 7 PM) |

## 5. Power Query steps — inferred

The report loads a single, already-cleaned table matching the workbook's Clean Data tab, not the
raw one. Comparing the raw and clean tabs in the source workbook, here's the sequence a Power
Query load would need to produce that result — and given the raw tab is still sitting there
un-cleaned, this is very likely close to what was actually applied:

1. Source — import from Raw Data.
2. Changed Type — `Order Date` to Date/Time; `Qty Ordered`, `Price Each`, `Sales ($)` to numeric;
   everything else to Text.
3. Removed Duplicates — on the Order ID + Product combination.
4. Removed Rows with Errors/Nulls — dropped anything missing a required field.
5. Added Custom Column: Category — mapped each Product to one of 7 categories via a
   conditional/lookup column.
6. Added Custom Columns: Day / Hour / Day of Week / Week — extracted from Order Date using
   `Date.Day`, `Time.Hour`, `Date.DayOfWeekName`, `Date.WeekOfYear`.
7. Renamed the query to Clean Data and disabled load on the raw staging query.

## 6. DAX measures I'd add

The current report has no measure for cross-sell or Pareto-style analysis, even though that's one
of the strongest findings in this data (see `Insights/Business_Insights.md`, Insight #6). Here's
what I'd add, with the reasoning inline as comments rather than just dropping formulas in:

```DAX
Profit Margin % =
-- There's no cost column in the source data, so this uses a placeholder COGS
-- rate. Swap AssumedCOGSRate for a real cost figure before using this for
-- anything beyond illustration.
VAR AssumedCOGSRate = 0.65
RETURN DIVIDE([Total Revenue] * (1 - AssumedCOGSRate), [Total Revenue])

Running Total Revenue =
-- Cumulative revenue through the selected date. Useful for a pacing-vs-target
-- chart once there's a target to pace against.
CALCULATE(
    [Total Revenue],
    FILTER(ALLSELECTED('Clean Data'[Order Date]), 'Clean Data'[Order Date] <= MAX('Clean Data'[Order Date]))
)

Previous Day Sales =
-- Day-over-day comparison, for the Time Analysis page.
CALCULATE([Total Revenue], DATEADD('Clean Data'[Order Date], -1, DAY))

Day over Day Growth % =
DIVIDE([Total Revenue] - [Previous Day Sales], [Previous Day Sales])

Revenue Contribution % =
-- Each product/city/category's share of total revenue — the base measure
-- for any Pareto-style visual.
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL('Clean Data')))

Dynamic Product Rank =
-- Ranks the currently filtered product by revenue, re-evaluating as slicers change.
RANKX(ALLSELECTED('Clean Data'[Product]), [Total Revenue], , DESC)

Average Basket Size =
-- Product lines per order. This is the one measure the report is missing
-- that directly speaks to the ~4% multi-item order rate (Insight #6).
DIVIDE(COUNTROWS('Clean Data'), [Total Orders])

City Revenue Contribution % =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL('Clean Data'[City])))
```

## 7. What I'd change about the report itself

1. Move to a star schema (Section 2) once this needs to cover more than one month — the flat
   table works fine for now but won't scale cleanly.
2. Add `Average Basket Size` and `Revenue Contribution %` — there's currently no
   cross-sell or Pareto measure at all, despite it being one of the clearest findings in the data.
3. Mark the date column as an official Date Table (Model view → Mark as Date Table) so
   time-intelligence functions like `DATEADD` and `SAMEPERIODLASTYEAR` actually work.
4. Add a tooltip page for product-level detail on hover, instead of forcing users to navigate to
   the Products Analysis page for that.
