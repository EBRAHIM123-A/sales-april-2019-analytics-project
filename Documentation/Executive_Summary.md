# Executive Summary — April 2019 Sales Performance

## What this covers
One month of transactional sales data, analyzed to figure out where revenue is actually coming
from — by product, by geography, by time of day — and where there's room to grow it without
spending more on new customer acquisition.

## The data
- Period: April 1 – May 1, 2019
- 18,267 order lines across 17,537 distinct orders
- 19 products across 7 categories, sold into 9 cities across 8 states
- Total revenue: $3,394,606.85
- No nulls, no duplicate rows, no quantity × price mismatches found in the source extract

## What stood out

**Revenue is concentrated, not spread evenly — across products, categories, and geography.**
Laptops, Phones, and Displays alone account for 83.9% of revenue. The top 3 SKUs bring in 48.7%
of revenue; the bottom 6 combined bring in 4.2%. California accounts for 40.3% of revenue, and
San Francisco alone accounts for 24.1%. None of this is necessarily a problem — but it does mean
a handful of products and one metro area carry a disproportionate share of the business, which is
worth knowing before making inventory or expansion decisions.

**Cross-selling is basically not happening.** Only 3.97% of orders contain more than one product.
That's despite clear signs that customers already know what goes together — phones and their
matching charging cables show up as the top natural pairing in the basket analysis, just not
often enough.

**Demand within a day is very uneven.** There's a bimodal pattern — a smaller peak around
11 AM–12 PM and a larger one at 7 PM (the single highest-revenue hour of the month) — while
overnight hours (midnight–5 AM) contribute under 6% of revenue combined.

**Average order value is $193.57, but that's an average, not a typical order.** The distribution
is right-skewed by a smaller number of high-value laptop/phone purchases, so median order value
would tell a more honest story about what most customers actually spend.

## Where I see the opportunity

- **Cross-sell / basket-building** is the biggest, lowest-cost lever here. Moving the multi-item
  order rate up from ~4% doesn't require acquiring a single new customer — just better prompts at
  checkout.
- **Geographic diversification** — growing higher-AOV but lower-volume markets like Portland, and
  understanding why Austin underperforms on both volume and value, would reduce how much the
  business leans on California.
- **Time-aligned marketing** — concentrating ad spend and promotions around the two daily demand
  peaks instead of spreading it evenly across 24 hours should be more efficient, though the exact
  gain would need testing to confirm.

## What I'd recommend, in rough priority order

1. Launch a "frequently bought together" prompt at checkout, starting with the phone +
   charging-cable pairing that's already showing up organically in the data.
2. Shift marketing budget toward Laptops, Phones, and Displays, and treat the remaining
   categories as attach-rate plays rather than growth targets.
3. Test increased marketing investment in Portland before assuming smaller markets are lower
   priority — its AOV is the highest of any city in this dataset.
4. Add a persistent customer identifier to the checkout pipeline. This is the single biggest gap
   limiting how far this kind of analysis can go — right now there's no way to measure repeat
   purchases or lifetime value at all.
5. Build hour-of-day and day-of-week patterns into staffing, ad scheduling, and infrastructure
   planning, rather than treating every hour of the day the same.

## One honest caveat

This is one month of data. I'm confident in the patterns described above *for April* — I'm not
claiming they hold year-round, and I'd want at least a few more months before treating any of
this as a seasonal or long-term trend rather than a snapshot.

*Full supporting detail is in `Insights/Business_Insights.md` (26 insights), and the underlying
analysis is in `Python/sales_april_2019_analysis.ipynb`.*
