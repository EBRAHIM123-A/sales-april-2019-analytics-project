# Sales April 2019 — Analytics Project

![SQL](https://img.shields.io/badge/SQL-PostgreSQL-blue?logo=postgresql)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20Matplotlib%20%7C%20Plotly-yellow?logo=python)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi)
![Excel](https://img.shields.io/badge/Excel-BI%20Workbook-217346?logo=microsoftexcel)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

This is a personal analytics project built around one month of e-commerce transaction data
(April 2019, ~18K order lines). I used it to practice — and document — a full analyst workflow:
modeling the data in SQL, exploring it in Python, and reviewing/documenting an existing Power BI
report and Excel workbook that were already built on top of this dataset.

## The business problem

Say you're handed a month of order-level data from an electronics retailer and asked: "tell us
what's working." That's vague on purpose — a real stakeholder rarely arrives with a clean list of
questions. So before touching any tool, I framed it into things a manager could actually act on:

- Which products and categories are actually driving revenue, versus just moving units?
- Are certain cities or states over- or under-performing, and is that worth acting on?
- Does demand cluster around specific hours or days, in a way that should change staffing or ad
  timing?
- Are customers cross-buying, or is each order just one item and out the door?
- Separately: the business already had Power BI and Excel dashboards in place. Were the numbers
  in those trustworthy, and was the logic behind them documented anywhere?

## Approach

I didn't want to jump straight into charts. The first thing I did was sit with the raw export and
check whether it could be trusted — no nulls, no duplicate rows, and quantity × price actually
matching the reported sales amount. It came back clean, which is unusual enough that I flagged it
as its own finding rather than assuming it and moving on (see Insight #24 in
`Insights/Business_Insights.md`).

From there:

1. **SQL first.** I modeled the data as a small star schema (one fact table, four dimensions) in
   PostgreSQL, rather than just querying the flat CSV directly. With only one month of data this
   wasn't strictly necessary — a single denormalized table would have worked fine for a project
   this size — but I wanted the schema to mirror how this would actually scale once more months
   of data start arriving, and a star schema also matches the structure Power BI already expects.
2. **Python for exploration and storytelling.** SQL is where I trust the numbers; Python is where
   I actually looked at the shape of the data — distributions, correlations, basket sizes — things
   that are painful to eyeball from query output alone.
3. **Power BI and Excel as documentation, not new builds.** Both dashboards already existed. My
   job here was to reverse-engineer and document the measures, Power Query steps, and workbook
   structure, and separately propose new DAX measures that weren't yet in the report, with a
   reason for each one rather than just adding metrics for the sake of it.

## Why these tools

- **PostgreSQL** because window functions (`RANK`, `LAG`, running totals) made several of the
  ranking and trend questions much cleaner than they'd be in plain aggregate SQL, and because a
  real analytics stack would have a warehouse behind the BI layer, not just spreadsheets.
- **Python (pandas/matplotlib/seaborn/plotly)** for anything visual or exploratory — SQL can
  answer "what is the number" but Python is faster for "what does the distribution look like" or
  "how correlated are these two things."
- **Power BI and Excel** because that's what the business was already using. There's no value in
  documenting a report in a tool nobody at the company actually opens.

## Dataset

- Source: the "Clean Data" sheet inside `Sales_April_2019_BI_Solution_FINAL.xlsx`
- Grain: one row per order line item
- 18,267 rows · 17,537 distinct orders · 19 products · 9 cities · 8 states
- Period: April 1 – May 1, 2019 (a handful of orders land in the first hours of May 1 — late-night
  April 30 shopping sessions that roll past midnight)

I didn't have a customer identifier to work with, which limited a few directions I would have
liked to pursue (repeat-purchase rate, lifetime value). I've called that out directly rather than
working around it, since it's a real constraint on what this analysis can and can't say.

## Challenges

- **The "clean" data still needed checking, not just trusting.** Zero nulls and zero duplicates
  looked almost too good, so before building anything on top of it I ran the qty × price =
  sales_amount check row by row rather than assuming the label "Clean Data" meant it was safe.
  It held up, but I'd run that check on any new source regardless of how it's labeled.
- **Reconciling four tools to the same numbers.** SQL, Python, Power BI, and Excel all compute
  the same KPIs (total revenue, AOV, etc.) independently. Getting all four to agree exactly meant
  catching small definitional mismatches early — for example, whether "orders" meant order lines
  or distinct order IDs, which changes several ratios if you get it wrong.
- **Deciding what NOT to build.** With only one month of data, there's no real trend or
  seasonality to report on, even though the temptation with time-series data is to build
  month-over-month charts. I kept the time analysis to intra-month patterns (day of week, hour of
  day) rather than manufacturing a trend line out of 30 data points that doesn't mean anything yet.

## Project structure

```
Sales-April-2019-Analytics-Project/
│
├── Data/
│   └── sales_april_2019_clean.csv          # Source-of-truth clean dataset
│
├── SQL/
│   ├── 01_schema_and_tables.sql            # Star schema: fact + dimensions, PK/FK, indexes
│   ├── 02_data_cleaning_and_load.sql       # Validation checks + load into the schema
│   ├── 03_exploratory_queries.sql          # First-pass EDA queries
│   ├── 04_business_kpis.sql                # KPI set matching the Power BI / Excel dashboards
│   ├── 05_time_analysis.sql                # Day/hour/week patterns, window functions
│   ├── 06_product_and_category_analysis.sql# Product ranking, Pareto/contribution analysis
│   ├── 07_geographic_analysis.sql          # City/state performance
│   ├── 08_advanced_basket_and_segmentation.sql # Basket-size and product-pairing analysis
│   ├── 09_views.sql                        # Reusable views for BI tools to connect to
│   └── 10_stored_procedures.sql            # Parameterized functions for common lookups
│
├── Python/
│   ├── sales_april_2019_analysis.ipynb     # EDA notebook, executed with output charts
│   └── requirements.txt
│
├── PowerBI/
│   ├── Sales_April_2019fnl.pbix
│   ├── interactive_dashboard.html
│   └── PowerBI_Documentation.md            # Data model, measures, Power Query, proposed DAX
│
├── Excel/
│   ├── Sales_April_2019_BI_Solution_FINAL.xlsx
│   └── Excel_Documentation.md              # Sheet-by-sheet documentation
│
├── Insights/
│   └── Business_Insights.md                # Findings, written as observation → recommendation
│
├── Documentation/
│   ├── Executive_Summary.md
│   ├── Data_Dictionary.md
│   └── screenshots/
│
├── README.md
├── LICENSE                                 # MIT
└── .gitignore
```

> Note on the folder name: this is `PowerBI/` with no space, on purpose — a space in a folder
> name is a small but recurring annoyance on the command line (`cd "Power BI"` vs. `cd PowerBI`)
> and in some CI/tooling paths, so I dropped it here even though "Power BI" is the product's
> official name.

## How to run this

**SQL:**
```bash
psql -U your_user -d postgres -c "CREATE DATABASE sales_april_2019;"
psql -U your_user -d sales_april_2019 -f SQL/01_schema_and_tables.sql
psql -U your_user -d sales_april_2019 -f SQL/02_data_cleaning_and_load.sql
# then run 03–10 in any order, depending on which analysis you're after
```

**Python:**
```bash
cd Python
pip install -r requirements.txt
jupyter notebook sales_april_2019_analysis.ipynb
```

**Power BI:** open `PowerBI/Sales_April_2019fnl.pbix` in Power BI Desktop.

**Excel:** open `Excel/Sales_April_2019_BI_Solution_FINAL.xlsx` in Microsoft Excel.

## What I found (short version)

The full write-up is in `Insights/Business_Insights.md`, but the headline is: revenue is heavily
concentrated — three product categories drive most of it, one city drives about a quarter of
total revenue, and cross-selling is barely happening (under 4% of orders have more than one item,
even though products that clearly go together, like phones and their charging cables, are already
being bought in pairs by some customers). None of that requires new customer acquisition to act
on — it's about getting more out of the demand that's already there.

## What I'd do differently with more data

- Add a persistent customer ID at checkout. Right now there's no way to tell whether the same
  person shopped twice, which rules out any repeat-purchase or LTV analysis.
- Extend this past one month. A single month can't tell you whether April is typical, seasonal, or
  an outlier — I'd want at least a full year before trusting any of this as a long-term pattern.
- Add a cost/COGS field. Everything here is revenue-based; without cost data I can't say anything
  about margin, which matters more than revenue for a lot of the recommendations (e.g. whether the
  Appliances category is actually worth keeping).
- If this became a recurring monthly deliverable, I'd automate the SQL → Python → Power BI refresh
  instead of re-running each step by hand.

## Author

Built as a personal data analytics portfolio project to practice SQL, Python, Power BI, and Excel
on a single end-to-end business problem.

## License

MIT — see `LICENSE`. Use the code and structure freely; the dataset is a public sample dataset,
not proprietary business data.
