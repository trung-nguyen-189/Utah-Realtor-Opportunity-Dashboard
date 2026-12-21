# Which Utah Towns Give Realtors the Best Mix of Earning Potential and Speed?

A Tableau dashboard that compares Utah towns by **how fast homes sell** and **how much commission each sale and each market is worth**, to help a realtor choose where to work.

**[View the interactive dashboard on Tableau Public →](https://public.tableau.com/app/profile/trung.nguyen4501/viz/UtahRealtorMarkets/UtahRealtorMarkets)**

**Tools:** Tableau, Python (pandas) for data prep · **Context:** my rebuild of a 3-person team project from MSBA Data Visualization (IS 6491), University of Utah, Fall 2026

![Utah realtor markets dashboard](dashboard.png)

## The question
A realtor has to choose a market. Some towns sell homes quickly at moderate prices; others have expensive homes that sit longer. Which towns offer the best mix of earning potential and speed?

## Data
Monthly housing inventory metrics by ZIP code for Utah (Realtor.com research data format), rolled up to towns for the 12 months from Oct 2025 to Sep 2026. Towns with fewer than 20 new listings a month are left out, because their numbers swing too much from month to month (47 towns remain).

## What the dashboard shows
- **Quadrant chart:** commission per sale (2.5% of listing price, log scale) against average days on market. Median lines split towns into four market types. Bubble size shows new listings per month, and only the top 20 towns by commission pool are colored.
- **Bar chart:** the top 15 towns by monthly commission pool (2.5% of the value of new listings each month).

## Findings
- **Salt Lake City matches Park City's commission pool (about $7.7M a month each), and its homes sell about a month faster** (57 vs. 86 days).
- **Park City, Heber City and Kamas** pay the most per sale ($35K-$55K), but homes sit for close to 90 days.
- **Sandy and Draper** combine above-median commissions with fast sales, making them strong second-tier markets.

## The makeover
This rebuilds my team's original Power BI dashboard (below). Changes I made:

1. **Fixed the core metric.** The original commission pool used *active* listings, the stock of homes on the market. Homes that sit longest get counted every month, which inflated slow, expensive markets: Park City showed $11.6M against Salt Lake City's $9.0M. Using *new* listings per month, a closer proxy for deal flow, the two are tied.
2. **Gave each encoding one job.** In the original, bubble size repeated the y-axis, and every town had its own color. Now size shows listing volume and color shows market type.
3. **Reduced clutter.** A log scale spreads the crowded $10K-$20K band, small towns are filtered out, and only the top 20 towns are colored, with the rest in gray.
4. **The title asks the question the dashboard answers,** and the caveat about market-wide pools sits right under it.

<details>
<summary>Original team dashboard (Power BI)</summary>

![Original Power BI dashboard](original_powerbi.png)
</details>

## Caveat
Commission pools are market-wide totals, shared by every realtor in that town, and based on listing prices rather than final sale prices. They show where the money is, not what one realtor would earn.
