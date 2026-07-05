# Business Insights — Sales April 2019

Everything below comes straight out of `Data/sales_april_2019_clean.csv` (18,267 order lines,
17,537 orders, April 1 – May 1, 2019). I've kept each insight to four parts — what I saw, why it
matters, what I'd do about it, and what that's likely worth — because a number on its own doesn't
tell a stakeholder anything actionable.

A couple of notes before diving in: this is one month of data, so anything that sounds like a
"trend" here is really just a snapshot — I'm not claiming April is representative of the year.
And revenue impact estimates below are back-of-envelope, based on this month's numbers; they're
meant to size the opportunity roughly, not to be treated as a forecast.

---

### 1. Laptops, Phones, and Displays account for 84% of revenue

**Observation:** Laptops ($1.165M, 34.3%), Phones ($923.1K, 27.2%), and Displays ($759.4K, 22.4%)
together make up 83.9% of total revenue. Audio, Appliances, Cables, and Accessories combined make
up the remaining 16%.

**Why this matters:** This isn't a balanced multi-category store — it's effectively a high-ticket
electronics retailer with a long tail of low-value accessories attached to it. Treating all seven
categories as equally important would be a mistake.

**Recommendation:** Put marketing spend and inventory investment behind these three categories.
The rest can be managed as attach-rate/margin-fill products rather than growth drivers in their
own right.

**Business impact:** No new budget needed here — just reallocating existing spend toward the
categories that already carry the business should improve marketing ROI.

---

### 2. Three SKUs generate almost half of all revenue

**Observation:** MacBook Pro Laptop, iPhone, and ThinkPad Laptop bring in $1.65M combined —
48.7% of the $3.39M total, from just 3 of 19 products.

**Why this matters:** That's a lot of revenue riding on very few SKUs. A stockout on any one of
these three would hurt a lot more than a stockout on, say, batteries.

**Recommendation:** Tighten safety-stock policy specifically for these three products, and look
into a backup supplier arrangement so a single supply issue can't take one of them offline.

**Business impact:** The MacBook Pro alone runs at roughly $773.5K/month. Even one week of
stockout on it could cost somewhere in the neighborhood of $180K.

---

### 3. The bottom six products bring in just 4.2% of revenue combined

**Observation:** AA/AAA batteries, wired headphones, USB-C/Lightning cables, and the LG washing
machine together generate about $143K — 4.2% of total revenue.

**Why this matters:** These probably aren't products people search for and buy on their own —
they're more likely basket-completion items people add once they're already checking out with
something else.

**Recommendation:** Stop running standalone ads for these. Instead, surface them as
"frequently bought together" suggestions at checkout (see Insight #7 for the specific pairing
that's already working organically).

**Business impact:** Whatever's currently being spent advertising these SKUs directly could be
redirected to categories that actually convert on their own.

---

### 4. California brings in 40% of revenue — that's a concentration risk, not just a strength

**Observation:** California generates $1.368M. The next state, New York, is at $446K (13.2%).

**Why this matters:** Over four in ten dollars depend on one state's economy and regulatory
environment. If anything disrupts that market specifically, the business feels it disproportionately.

**Recommendation:** Put incremental marketing dollars into the next-largest non-CA markets — New
York, Texas, Massachusetts — to spread that exposure out over time.

**Business impact:** Bringing CA's share down toward something closer to 30% wouldn't cost
revenue if the growth comes from elsewhere — it would just make the business less fragile to a
single-state event.

---

### 5. San Francisco alone drives roughly a quarter of company revenue

**Observation:** San Francisco: $817K. Los Angeles: $551K. New York City: $446K.

**Why this matters:** SF isn't just the top city — it's beating the #2 city by nearly 50%. That's
either a genuinely strong local market or a sign that marketing/logistics are unusually
concentrated there.

**Recommendation:** Worth digging into what's actually driving SF's performance — local ad spend,
delivery speed, demographics — before assuming it can be replicated elsewhere. If it's
replicable, LA is the obvious next target.

**Business impact:** Hard to size precisely without knowing the cause, but closing even half the
per-market gap between LA and SF could plausibly add six figures a month from LA alone.

---

### 6. Only 4% of orders include more than one product

**Observation:** Of 17,537 orders, 697 (3.97%) contain two or more product lines.

**Why this matters:** Almost everyone is buying one thing and leaving. There's no real
basket-building happening at checkout right now — which is unusual for an electronics retailer
where accessories are a natural add-on.

**Recommendation:** Add "frequently bought together" prompts at checkout, starting with the
pairing that's already showing up organically in the data (see #7).

**Business impact:** Even a modest move from ~4% to ~8% multi-item orders, at the current AOV,
would add meaningful monthly revenue without spending anything on new customer acquisition.

---

### 7. Phones and their matching charging cables are the clearest natural pairing in the data

**Observation:** "Google Phone + USB-C Charging Cable" and "iPhone + Lightning Charging Cable"
are the two most common two-item combinations, each showing up 105 times.

**Why this matters:** Customers are already figuring out the right cable for their phone on their
own — the retailer just isn't prompting it for the roughly 96% of phone buyers who don't add one.

**Recommendation:** Auto-suggest the matching cable the moment a phone is added to cart. A small
bundle discount would probably help the attach rate further, though I don't have the data to say
by how much.

**Business impact:** If even a quarter of the ~1,274 phone-only orders added a $15–20 cable,
that's roughly $4,800–6,400 in incremental revenue — not huge, but close to free to implement.

---

### 8. Demand has two peaks in a day — late morning, and a stronger one in the early evening

**Observation:** Revenue peaks around 11 AM–12 PM (~$223K–$238K) and again, more strongly, at
7 PM — the single highest-revenue hour of the day at $249K.

**Why this matters:** That's a lunch-break-plus-after-work pattern — consistent with a customer
base that's mostly shopping around a 9-to-5 schedule rather than browsing at random times.

**Recommendation:** Time paid social/search ads and flash promotions to go live just before 11 AM
and just before 6 PM, so they're active heading into each peak rather than during it.

**Business impact:** These two windows already account for about a third of daily revenue.
Concentrating spend there instead of spreading it evenly across 24 hours should lower cost per
acquisition, though the exact size of the improvement would need an A/B test to confirm.

---

### 9. Overnight hours barely register — under 6% of revenue between midnight and 5 AM

**Observation:** Hours 0–5 combined generate $203.3K — 6.0% of total revenue.

**Why this matters:** Any live customer support or promotional spend during this window is mostly
going to waste. There's just not much happening.

**Recommendation:** Scale live support down to a skeleton crew between 1–5 AM and lean on
automated/FAQ support instead.

**Business impact:** Direct payroll savings during the lowest-traffic five hours of the day, with
minimal effect on customer experience given how little volume is actually there.

---

### 10. Tuesday is the strongest day; Saturday is the weakest

**Observation:** Tuesday: $566.9K. Saturday: $434.6K — a 23% gap between the best and worst day.

**Why this matters:** This customer base shops more during the week than on weekends, which is
the opposite of what you'd expect from typical consumer retail.

**Recommendation:** Shift promotional emails and paid campaigns to launch Monday evening or
Tuesday morning, rather than defaulting to the conventional weekend push.

**Business impact:** Aligning campaign timing with actual demand instead of assumed demand
usually improves ROI without spending more — though I'd want to confirm this holds across more
than one month before betting the whole calendar on it.

---

### 11. Weekdays outperform weekends by almost 3x in total, and per-day too

**Observation:** Weekdays: $2.52M across 5 days (~$504K/day). Weekends: $872K across 2 days
(~$436K/day). Average order value is also higher on weekdays ($188.74 vs. $177.91).

**Why this matters:** It's not just that there are more weekdays — both order frequency and order
size drop on weekends specifically.

**Recommendation:** Before assuming weekend demand is simply lower and moving on, test
weekend-specific incentives — free shipping thresholds, weekend-only bundles — to see if the gap
closes.

**Business impact:** Closing the weekend AOV gap to match weekday levels would add roughly $54K a
month, though that assumes order volume stays flat, which a real test would need to confirm.

---

### 12. Average order value is $193.57, but that number hides a skewed distribution

**Observation:** The median order value sits below the $193.57 mean — a smaller number of
high-value laptop/phone orders are pulling the average up.

**Why this matters:** Reporting AOV alone overstates what a "typical" order actually looks like.
Most orders are smaller than $193.57.

**Recommendation:** Track median order value alongside AOV going forward, especially in any
dashboard meant to describe "typical" customer behavior.

**Business impact:** More honest customer-value reporting, which matters when it feeds into
pricing or promotion decisions.

---

### 13. Portland has the highest average order value of any city

**Observation:** Portland's AOV is $203.66 across 1,184 orders — higher than San Francisco
($191.03, 4,277 orders) or Austin ($184.89, 934 orders), despite far less volume than SF.

**Why this matters:** Portland is a smaller market by order count but a higher-value one per
transaction — worth treating differently from a low-priority market just because its total
revenue is smaller.

**Recommendation:** Test increased marketing spend in Portland specifically to grow order volume,
on the assumption that its AOV holds as volume grows (which isn't guaranteed, but is a reasonable
starting bet).

**Business impact:** Growing Portland's order count by 20% at its current AOV would add roughly
$48K in monthly revenue.

---

### 14. Austin is underperforming on both volume and value

**Observation:** Austin generates $172.7K — the lowest of all nine cities — and also has the
lowest AOV of the three cities compared in Insight #13 ($184.89).

**Why this matters:** This isn't just an awareness problem where more ads would fix it. Weak on
both dimensions usually points to something structural — competition, delivery times, local
pricing.

**Recommendation:** Run a local competitive audit or customer survey in Austin before putting more
ad spend behind it.

**Business impact:** Diagnosing the actual cause first avoids spending marketing budget against a
problem that ads can't fix.

---

### 15. The 34in Ultrawide Monitor outperforms the 27in 4K Gaming Monitor on both units and revenue

**Observation:** The 34in Ultrawide sells 652 units for $247.8K. The 27in 4K Gaming Monitor sells
565 units for $220.3K.

**Why this matters:** Within the Displays category, the general-purpose ultrawide format is
beating the gaming-branded monitor on both volume and revenue — which suggests demand here leans
more toward productivity/work-from-home use than gaming specifically.

**Recommendation:** Give the 34in Ultrawide more prominent placement in monitor merchandising,
and reconsider how much shelf space the gaming angle deserves for this customer base.

**Business impact:** Better-targeted merchandising within the Displays category, without needing
to add new SKUs.

---

### 16. AirPods sell the most units of any product, but rank 6th in revenue

**Observation:** AirPods move 1,523 units — more than any other product — but only generate
$228.5K, behind five lower-volume, higher-priced products.

**Why this matters:** Unit popularity and revenue contribution aren't the same thing. It's easy to
over-index on "best-selling" if you're only looking at units.

**Recommendation:** Use AirPods as a high-traffic entry point for cross-selling higher-margin
accessories (cases, chargers), rather than judging it purely on its own revenue line.

**Business impact:** Better separation between "traffic driver" and "revenue driver" products
when making merchandising calls.

---

### 17. Cable purchases skew slightly multi-unit

**Observation:** Lightning Charging Cable: 2,365 units across 2,195 orders. USB-C Charging Cable:
2,266 units across 2,075 orders — both a bit above one unit per order on average.

**Why this matters:** A meaningful slice of customers are already buying two or more cables in one
order — for multiple devices, or as spares. That's an upsell pattern happening on its own.

**Recommendation:** Test a "buy 2, save 10%" prompt on cables to see if it grows this
already-occurring behavior further.

**Business impact:** Likely a small revenue lift given the low price point, but low-effort to test.

---

### 18. Revenue between the top and bottom product is 88x

**Observation:** MacBook Pro Laptop ($773.5K) generates 88 times more revenue than AAA Batteries
4-pack ($8.8K), the lowest-revenue product in the catalog.

**Why this matters:** This is a genuinely top-heavy catalog. Judging all 19 products against the
same bar doesn't make sense when the range is this wide.

**Recommendation:** Split the catalog into rough tiers — hero, core, long-tail — and set different
expectations and reporting cadence for each rather than a single flat scorecard.

**Business impact:** More realistic performance reviews at the SKU level, and less time spent
"explaining" why a battery pack doesn't perform like a laptop.

---

### 19. Four hours of the day (6–9 PM) account for roughly a quarter of daily revenue

**Observation:** Hours 18–21 combined generate $865.9K — 25.8% of total monthly revenue, in 4 of
24 hours.

**Why this matters:** Any downtime — site outage, delivery delay, support unavailability — during
this specific window would hit revenue disproportionately hard.

**Recommendation:** Prioritize uptime monitoring, load testing, and full support staffing for the
6–9 PM window specifically, rather than treating all hours as equal risk.

**Business impact:** Protects roughly a quarter of daily revenue from operational risk during the
hours it's most exposed.

---

### 20. Appliances are a small, high-ticket, low-volume niche

**Observation:** Two appliance SKUs (LG Dryer, LG Washing Machine) generate $82.8K combined
($46.2K / $36.6K) from just 138 total units.

**Why this matters:** This looks more like an opportunistic category extension than a core focus,
and appliances likely carry different logistics needs — delivery, installation — than the rest of
the catalog.

**Recommendation:** Worth checking whether the category's 2.4% revenue contribution actually
covers whatever dedicated logistics overhead it requires, or whether it makes more sense to
outsource fulfillment for these two SKUs specifically.

**Business impact:** Possible cost savings if appliance-specific logistics currently cost more
than the category brings in — though that requires cost data this project doesn't have.

---

### 21. Average revenue per product hides a lot of variance

**Observation:** Average revenue per product is about $178.7K, but individual products range from
$773.5K (MacBook Pro) down to $8.8K (AAA Batteries).

**Why this matters:** A single "average revenue per SKU" figure isn't useful on its own for
product-level decisions — the spread around that average is too wide to treat it as typical.

**Recommendation:** Always pair this KPI with the full product ranking table
(`SQL/09_views.sql`, `vw_product_performance`) rather than reporting the average by itself.

**Business impact:** Avoids misleading executive reporting built on an average that doesn't
represent any real product.

---

### 22. No single order looks like an outsized share of total revenue

**Observation:** Across 17,537 distinct orders, the largest order observed doesn't represent a
material share of the $3.39M total. There's no customer identifier in this data, so this is at
the order level, not the customer level.

**Why this matters:** Revenue risk here is spread across many small transactions rather than
concentrated in a few large ones — a healthier structure, even though the business is still
concentrated geographically and by product (see #1–5).

**Recommendation:** Keep an eye on order-value distribution as volume grows, in case a future
"whale" order shows up that needs different handling — fraud checks, account management, etc.

**Business impact:** Establishes a baseline to compare against later, rather than a specific
number to act on now.

---

### 23. Laptops and Phones anchor higher-value baskets than other categories

**Observation:** Categories built around laptops and phones show meaningfully higher average
order values than Cables, Accessories, or Audio (see `SQL/06_product_and_category_analysis.sql`,
Q7).

**Why this matters:** A marketing campaign that successfully drives someone toward a laptop or
phone purchase is worth more per acquisition than one driving accessory-only traffic.

**Recommendation:** Set different customer acquisition cost (CAC) targets by category — a higher
CAC is justifiable for laptop/phone-intent traffic than for accessory-only traffic.

**Business impact:** More efficient use of paid acquisition budget, weighted toward where the
order value actually is.

---

### 24. The data came in with zero quality issues, which is worth flagging on its own

**Observation:** Zero nulls, zero duplicate rows, and zero qty × price mismatches across all
18,267 rows in the "Clean Data" tab.

**Why this matters:** That's unusually clean for a real-world extract. It either means the source
system enforces strong validation at checkout, or this specific extract already went through a
rigorous cleaning process (it did — the workbook's own "Raw Data" tab is not de-duplicated, which
confirms the "Clean Data" tab is a downstream, cleaned version).

**Recommendation:** Document and preserve whatever cleaning logic produced this extract so future
monthly refreshes hold to the same bar — see `SQL/02_data_cleaning_and_load.sql` and the
notebook's data-quality section, which both do this.

**Business impact:** Prevents data quality from quietly regressing as this project extends into
future months.

---

### 25. This dataset can't support customer-level analysis yet

**Observation:** There's no persistent customer ID — only an `Order ID`, which identifies a
transaction, not a person.

**Why this matters:** Questions like "what share of revenue comes from repeat customers?" or
"what's customer lifetime value?" can't be answered with the current schema, no matter how the
SQL or Python is written.

**Recommendation:** Add a customer identifier (email hash, loyalty account ID, or similar) to the
checkout data capture. This is the single biggest structural limitation on how far this analysis
can go.

**Business impact:** Would unlock retention, cohort, and lifetime-value analysis — typically some
of the highest-leverage work in e-commerce analytics, but currently out of reach here.

---

### 26. The peak sales hour generates over 13x the revenue of the slowest hour

**Observation:** Hour 19 (7 PM) generates $249.0K. Hour 4 (4 AM) generates $18.6K — a 13.4x
spread.

**Why this matters:** Demand within a day is extremely uneven. Treating every hour the same for
staffing, ad scheduling, or server capacity wastes resources during the slow hours and risks
under-provisioning during the busy ones.

**Recommendation:** Build hour-of-day explicitly into staffing and ad-scheduling plans instead of
assuming a flat 24-hour operation.

**Business impact:** Better cost efficiency across marketing, staffing, and infrastructure —
though the exact savings would depend on what the current (flat) allocation actually costs, which
this dataset doesn't include.

---

## A note on relative confidence

Not all 26 insights above carry the same weight, and I'd rather say that directly than let them
all read as equally actionable. I'm keeping the original numbering intact — several are
cross-referenced from the SQL comments, the README, and the Power BI documentation — but grouping
them here by how much I'd actually bet on them:

**High confidence, clear business impact:** #1, #2, #3, #4, #5, #6, #7, #9, #12, #18, #25 — these
are backed by large, unambiguous gaps in the data (revenue concentration, the near-total absence
of cross-selling, the customer-ID gap) and the recommended action is low-risk regardless of
whether next month looks exactly like April.

**Solid, but more useful as context than as a standalone action item:** #8, #10, #11, #13, #14,
#15, #16, #19, #20, #21, #23, #24, #26 — real patterns, but they either depend on one month of
data holding up over time, or they're more useful for how they inform the high-confidence items
above than as something to act on in isolation.

**Lower confidence / smaller sized impact — included for completeness, not as priorities:** #17
(cable multi-unit purchases) and #22 (no single outsized order) both hold up as observations, but
I don't have a clean way to size their business impact with what's in this dataset — #17's
potential lift is small given the price point, and #22 doesn't have an action attached to it yet
so much as a baseline worth tracking. I kept both in rather than deleting them, since an honest
finding with a vague payoff is still more useful than pretending every insight is equally
actionable — but if I were presenting only the "top 10," neither of these two would make the cut.
