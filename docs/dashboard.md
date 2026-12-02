# Dashboard

The AI/BI dashboard **GB Energy Markets Lakehouse** is defined as code: `dashboards/build.py`
generates [`dashboards/energy_lakehouse.lvdash.json`](../dashboards/energy_lakehouse.lvdash.json)
from the SQL in [`dashboards/sql/`](../dashboards/sql) and
[`sql/week_ahead_report.sql`](../sql/week_ahead_report.sql), and the bundle deploys it with
everything else. It has three pages. Screenshots from 1 Dec 2026.

## Week-ahead outlook

![Headline numbers: day-ahead error, improvement on the naive forecast and past forecasts scored](images/dashboard-outlook-1.png)

**Headline numbers:** the average day-ahead error over every past forecast, how much better
that is than the naive "same as the last 7 days" forecast, and how many past forecasts were
scored.

![This week's outlook: estimate, low, high and last 7 days' average](images/dashboard-outlook-2.png)

**This week's outlook:** the estimated daily average price for each of the next 7 days, the
likely range (it held about 72% of outcomes in the backtest), and last week's average.

![Estimates and what drives them, one row per day](images/dashboard-outlook-3.png)

**Estimates and what drives them:** the forecast residual demand (demand minus wind), wind and
gas price behind each estimate, and where the wind forecast came from: the grid operator's
forecast (WINDFOR), our weather forecast through a wind power curve, or both.

![Error by days ahead, this model against the naive forecast](images/dashboard-outlook-4.png)

**Error by days ahead:** the model against the naive forecast for each horizon, 1 to 7 days.

![Day-ahead error by month, this model against the naive forecast](images/dashboard-outlook-5.png)

**Day-ahead error by month:** errors grow with the price level, so autumn 2026's high prices
show up as larger errors for both.

![Day-ahead estimate against the actual price, last 120 days](images/dashboard-outlook-6.png)

**Estimate against actual,** last 120 days.

## Market

![Price counters and the daily GB price over two years](images/dashboard-market-1.png)

**Price counters and the daily GB price** over the last two years.

![Price against residual demand, coloured by year](images/dashboard-market-2.png)

**Price against residual demand, by year:** the relationship the forecast relies on, and how
it shifts as gas prices move.

![GB SAP and Dutch TTF gas prices](images/dashboard-market-3.png)

**Gas prices:** GB's System Average Price and Dutch TTF, which track each other closely.

![Wind's share of GB generation per day](images/dashboard-market-4.png)

**Wind's share of generation,** per day.

![Day-ahead prices in GB, France, the Netherlands and southern Norway, last 180 days](images/dashboard-market-5.png)

**GB and its neighbours:** day-ahead prices in France, the Netherlands and southern Norway.

## Platform health

![Successful daily runs, incomplete settlement days and cost over the last 30 days](images/dashboard-platform-1.png)

**Counters:** successful daily runs, incomplete settlement days (days with fewer half-hours
loaded than they should have) and Databricks cost, all over the last 30 days.

![Latest data per source, days behind and allowed](images/dashboard-platform-2.png)

**Latest data per source:** how far behind each source is against what is allowed.

![Cost per day by environment](images/dashboard-platform-3.png)

![Cost per day by product](images/dashboard-platform-4.png)

**Cost per day,** from Databricks' billing system tables at list price, split by environment
(prod, CI, dev and the shared SQL warehouse) and by product.

![Prod job runs per day by outcome](images/dashboard-platform-5.png)

**Prod job runs by outcome,** from Databricks' job system tables.
