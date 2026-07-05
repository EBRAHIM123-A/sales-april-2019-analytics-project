# Data Dictionary — `Data/sales_april_2019_clean.csv`

Source: "Clean Data" sheet of `Sales_April_2019_BI_Solution_FINAL.xlsx`.
Grain: one row per order line item — an order with 3 products is 3 rows, all sharing the same
`Order ID`. Keep that in mind before running `COUNT(*)` and calling it "orders."

| Column | Type | Nullable | Description |
|---|---|---|---|
| `Order ID` | Integer | No | Transaction identifier. Not unique per row. |
| `Product` | String | No | Product name (19 distinct values). |
| `Qty Ordered` | Integer | No | Units of this product in this line. |
| `Price Each` | Decimal | No | Unit price at time of sale (USD). |
| `Order Date` | Datetime (MM/DD/YYYY HH:MM) | No | Transaction timestamp. |
| `City` | String | No | Purchase/delivery city (9 distinct values). |
| `State` | String (2-letter) | No | US state abbreviation (8 distinct values). |
| `Sales ($)` | Decimal | No | Line revenue = Qty Ordered × Price Each (USD). |
| `Day` | Integer (1-31) | No | Day of month, derived from Order Date. |
| `Hour` | Integer (0-23) | No | Hour of day, derived from Order Date. |
| `Day of Week` | String | No | Full weekday name, derived from Order Date. |
| `Week` | Integer | No | ISO week number, derived from Order Date. |
| `Category` | String | No | One of 7 business categories: Laptops, Phones, Displays, Audio, Appliances, Cables, Accessories. |

## Known limitations
- No customer identifier, so anything below the order level (repeat purchases, LTV) is off the
  table — see Insight #25 in `Insights/Business_Insights.md`.
- No cost/COGS column. Every KPI in this project is revenue-based, not profit-based — worth
  remembering before drawing conclusions about which products or categories are "worth keeping."
- One month of data. There's no basis here for a trend line or a seasonality claim, however
  tempting the daily chart might look.
- No returns/refunds field, so revenue figures are gross, not net of returns.
