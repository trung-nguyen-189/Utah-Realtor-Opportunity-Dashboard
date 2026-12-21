# Utah Towns: Where Should a Realtor Work?

A Power BI dashboard that compares Utah towns by **how fast homes sell** and **how much commission is on the table**, to help a realtor decide which market to work in.

**Tools:** Power BI, DAX · **Type:** 3-person team project, MSBA Data Visualization (IS 6491), University of Utah, Fall 2026

![Utah realtor opportunity dashboard](dashboard.png)

## The question
A realtor starting out or looking to grow their income has to choose a market. Some towns sell homes quickly at lower prices; others have expensive homes that sit longer. Which trade-off fits which goal?

## Data
Monthly housing inventory metrics by ZIP code for Utah (Realtor.com research data format): 9,199 ZIP-month records covering 277 ZIP codes in 237 towns, Aug 2023 to Sep 2026. Fields include active listings, median and average listing price, and median days on market.

## Approach
- Aggregated ZIP codes to town level (`zip_name`), which matches how realtors think about markets better than ZIP codes do.
- Built DAX measures over a rolling 12 months for **average days on market** and **estimated monthly commission opportunity** (2.5% of the value of listed homes).
- **Bubble chart:** days on market (x) against commission opportunity (y), with bubble size also scaled to the commission pool, so speed and size can be read together.
- **Ranked bar chart** of the top 15 towns, plus a full table for every town.
- Applied Gestalt principles (proximity and enclosure) to group the three views, and added an annotation that tells the reader how to read the bubble chart.

## Findings
- **Park City** has the largest commission pool (about $11.6M a month), but homes stay on the market longer: fewer, larger paydays.
- **Salt Lake City** has the second-largest pool (about $9.0M) with faster turnover: more frequent sales.
- **Next tier, from fastest to slowest turnover:** Ogden, St. George and Heber City.

## Caveat
The commission opportunity is the total pool: 2.5% applied to all listed homes, not to homes actually sold, and shared by every realtor in that market. It shows where the money is, not what one realtor would earn.
