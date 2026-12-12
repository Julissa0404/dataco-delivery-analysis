# DataCo Delivery Performance Analysis

**Business question:** Why are over half of our orders late, and what is it costing us?

**Tools:** Python (pandas), SQL (SQLite), Excel (pivot tables, VBA macro), Tableau Public

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/julissa.santizo/viz/dataco_dashboard/DataCoDeliveryPerformance)

![Dashboard](Dashboard.png)

---

## The situation

I played the role of a supply chain analyst supporting a COO. The COO had a simple concern: over half of orders seemed to be arriving late. They wanted to know where it was happening, what it was costing, and what to do about it.

## The data

Public [DataCo Smart Supply Chain dataset](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) from Kaggle: 180,519 orders and 53 columns, including order and ship dates, scheduled vs. actual shipping days, shipping mode, region, category, sales, and profit.

Some patterns in this dataset look built in (for example, one shipping mode is late 100% of the time), so I treat the results as a demonstration of method, not a verdict on a real company.

## My approach

1. **Clean and trim (Python).** Cut 53 columns to the 19 I needed and checked for missing values (none). Kept the raw file untouched.
2. **Add KPIs (Excel).** Built delay days, profit margin, a canceled-order flag, a loss flag, and an order month.
3. **Explore (Excel pivots).** Compared late % and profit by shipping mode, region, category, and month.
4. **Verify (SQL).** Reloaded the data into SQLite and re-ran the numbers. SQL and Excel matched, including total profit.
5. **Test explanations (SQL).** Checked whether discounts, categories, segments, or markets explain the losses.
6. **Automate (Excel VBA).** Added an "Update Report" button that refreshes every pivot and exports a PDF.
7. **Present (Tableau + slides).** Published a dashboard and wrote a one-page memo and 3-slide COO briefing.

## Key decisions

- **Excluded canceled orders** from late-delivery rates. They never shipped, so counting them as on-time lowers the late rate (54.8% with them, 57.3% without).
- **Checked every claim against a ceiling.** Total profit is about $3.8M, so no savings estimate can exceed that, and mine stays far below it.
- **Flagged a suspiciously perfect result** (First Class late 100% of the time) instead of blaming a carrier.

## Findings

**1. Shipping mode drives lateness.** The late rate is 57% overall and flat across regions, markets, categories, and months, but varies sharply by shipping mode:

| Shipping mode | Scheduled days | Actual days | Late % |
|---|---|---|---|
| First Class | 1.0 | 2.0 | 100% |
| Second Class | 2.0 | 4.0 | 80% |
| Same Day | 0.0 | 0.5 | 48% |
| Standard Class | 4.0 | 4.0 | 40% |

The problem is the promise, not slow shipping. First and Second Class promise 1 and 2 days but take 2 and 4. Standard Class promises 4 days and delivers in 4.

**2. Lateness is not the main profit problem.** Late orders earn $21.62 average profit vs. $22.58 for on-time orders. Even if every late order earned the on-time amount, that is about $95K, roughly 2.5% of the $3.8M profit.

**3. Losing orders are the bigger issue.** About 19% of orders lose money, roughly $3.7M in total. I tested five possible explanations (shipping mode, discount level, category, customer segment, region). The loss rate stayed around 19% in every one, so I could not find a single driver.

## Recommendations

1. Reset the delivery promise for First and Second Class to match real transit times.
2. Collect shipping cost, product cost, and returns data to explain the loss-making orders.
3. If 5-10% of the losing orders could be avoided, that is worth roughly **$185K-$370K**. This is a scenario based on my assumption, not a forecast.

## Limitations

- The dataset has no shipping cost, product cost, or customer retention data, so I cannot measure customers lost to late deliveries.
- The last few months are incomplete, so I did not draw conclusions about a recent profit decline.
- Some patterns look built into the data, so findings should be confirmed on real data before acting.

## What I would do next

- Ask Finance for cost and returns data and re-test the loss-making orders.
- Check with Operations whether First and Second Class promises can change.
- Compare the 19% loss rate against what Finance considers normal.

## What's in this repo

| File | What it is |
|---|---|
| `COO_Memo.pdf` | One-page memo for the COO |
| `COO_Briefing.pptx` | 3-slide briefing with speaker notes |
| `Report.pdf` | Output of the Excel "Update Report" macro |
| `dataco_cleaning.ipynb` | Python: trimming and cleaning |
| `sql_analysis.ipynb` | SQL queries and results |

The raw data is not included because of file size. Download it from the Kaggle link above.
