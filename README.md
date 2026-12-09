# Data Visualization & Business Intelligence Dashboards

A collection of interactive business intelligence dashboards analyzing retail sales performance, profitability, and global market trends across **Tableau**, **SAS Visual Analytics (SAS Viya)**, and **Google Looker Studio**.

---

## 1. Enterprise Retail Performance Dashboard (Tableau)

Interactive retail dashboards featuring KPI scorecards, time-series charts, treemaps, and geospatial visualisations, exploring a dataset with approximately **$133M in revenue** and **1.6M orders**.

[![Enterprise Retail Tableau Dashboard](retail-dashboard-preview.png)](https://public.tableau.com/shared/N9SYJG362?:display_count=n&:origin=viz_share_link)

🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/shared/N9SYJG362?:display_count=n&:origin=viz_share_link)**

* **Tools:** Tableau Public / Tableau Desktop
* **Key Features:** Executive KPI scorecards, revenue and order volume time-series trends, category treemaps, and geospatial regional breakdowns.

---

## 2. Global Superstore Multi-Chart Dashboard (Tableau)

Exploratory multi-view dashboard analyzing quarterly discount trends, category profitability, shipping costs, and customer segment performance from 2011–2014.

[![Global Superstore Multi-Chart Dashboard](global-superstore-multichart-preview.png)](https://public.tableau.com/shared/M9CBM23QJ?:display_count=n&:origin=viz_share_link)

🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/shared/M9CBM23QJ?:display_count=n&:origin=viz_share_link)**

* **Files:** `GLOBAL SUPERSTORE .twbx` & `Global Superstore Data Visualizations_2.pdf`
* **Key Insights & Visuals:**
  * **Quarterly Discount Trends (2012):** Line chart with trendlines tracking Q1–Q4 discount spikes, peaking in November.
  * **Category Profitability & Shipping:** Bar chart comparing Technology ($532K total sales / highest avg. profit), Office Supplies ($421K), and Furniture ($237K) encoded by shipping cost.
  * **Sub-Category & Segment Breakdown:** Scatter plot contrasting Consumer vs. Corporate profit across sub-categories (led by Copiers, Bookcases, and Chairs) alongside a 2011–2014 segment heatmap.

---

## 3. US Superstore Sales & Product Story (Tableau Story)

Two-part interactive Tableau Story covering regional sales distribution, shipping modes, product profitability, and state-level recommendations.

[![US Superstore Sales & Product Story](us-superstore-story-preview.png)](https://public.tableau.com/shared/WD6K2ZFQT?:display_count=n&:origin=viz_share_link)

🔗 **[View Interactive Dashboard on Tableau Public](https://public.tableau.com/shared/WD6K2ZFQT?:display_count=n&:origin=viz_share_link)**

* **File:** `US Superstore Sales & Product Story.pdf`
* **Part 1 — Sales Overview Dashboard:** Choropleth map of US sales by state (led by California at $457,688, followed by New York and Texas), category revenue breakdown (Technology: $836,154; Furniture: $742,000; Office Supplies: $719,047), and 2016 shipping mode distribution (Standard Class leading at 782 orders).
* **Part 2 — Product & Customer Analysis:** Identifies top loss-making products (led by Cubify CubeX 3D Printer at -$8,880), top-selling products in California (High Speed Automatic Electric Letter Opener at $13,100), total binder quantity sold (5,974 units), Newell 322 profit ($6.661), and 2017 New York category sales vs. profit performance.

---

## 4. International Bestsellers Book Dashboard (Google Looker Studio)

Interactive analysis of international bestseller trends from June 2013 to December 2022 covering **7,909 total records**, **3,754 unique books**, **1,849 unique authors**, and **45 countries**.

[![International Bestsellers Book Dashboard](bestsellers-preview.png)](https://public.tableau.com/shared/X3T73HYJ5?:display_count=n&:origin=viz_share_link)

* **File:** `International_Bestsellers_Dashboard.pdf`
* **Tools:** Google Looker Studio (Data Studio)
* **Key Insights & Visuals:**
  * **Top Bestseller Authors:** Ranked bar chart led by Elena Ferrante (120 records), followed by Joël Dicker (87), Stephen King (87), and John Grisham (84).
  * **Author Gender Distribution:** Donut chart showing 55.9% Male-only, 42.4% Female-only, and mixed-gender authorship.
  * **Most Frequently Listed Books & Ranks:** Table highlighting top titles including *The Girl on the Train* (62 appearances, avg. rank 4.48), *My Brilliant Friend* (61 appearances, avg. rank 4.95), and *Where the Crawdads Sing* (60 appearances, avg. rank 4.45).
  * **Geographic & Monthly Trends:** World map of record density across 45 countries alongside a 2013–2022 monthly listing timeline with interactive country and gender filters.

---

## 5. Global Superstore Executive Report (SAS Visual Analytics / SAS Viya)

Interactive cloud BI report built in SAS Viya evaluating discount distribution, segment profitability, regional order volume, and global customer footprint.

[![Superstore SAS Viya Dashboard](sas-viya-superstore-preview.png)](https://vfl-040.engage.sas.com/links/resources/report?uri=%2Freports%2Freports%2F377ab078-0f3c-4e38-8cf3-113677137879)

🔗 **[Open Report in SAS Viya](https://vfl-040.engage.sas.com/links/resources/report?uri=%2Freports%2Freports%2F377ab078-0f3c-4e38-8cf3-113677137879)** *(requires SAS Viya access; static export available in `Superstore Dashboard Using SAS Viya.pdf`)*

* **File:** `Superstore Dashboard Using SAS Viya.pdf`
* **Tools:** SAS Visual Analytics (SAS Viya)
* **Key Insights & Visuals:**
  * **Discount by Category:** Horizontal bar chart highlighting Office Supplies receiving the highest cumulative discounts (>4,200), followed by Furniture and Technology.
  * **Profit by Segment:** Donut KPI chart displaying **$1.5M total profit** segmented across Consumer, Corporate, and Home Office customers.
  * **Quantity & Frequency by Region:** Treemap sizing global regions by quantity (up to 20,107 units) and coloring by order frequency (182 to 5,335), led by Central and South regions.
  * **Geo Map of Country:** Global coordinate map plotting order distribution across countries worldwide.

---

## 6. Product Revenue & Order Frequency Dashboard (SAS Visual Analytics / SAS Viya)

Multi-year retail analytics report built in SAS Viya tracking order frequency, unit pricing, and discount performance from January 2012 to December 2016.

[![Product Analytics SAS Viya Dashboard](sas-viya-product-preview.png)](https://vfl-040.engage.sas.com/links/resources/report?uri=%2Freports%2Freports%2F880da709-5158-464a-8228-d91bab296e1e)

🔗 **[Open Report in SAS Viya](https://vfl-040.engage.sas.com/links/resources/report?uri=%2Freports%2Freports%2F880da709-5158-464a-8228-d91bab296e1e)** *(requires SAS Viya access; static export available in `Analytics Dashboard using SAS Viya.pdf`)*

* **File:** `Analytics Dashboard using SAS Viya.pdf`
* **Tools:** SAS Visual Analytics (SAS Viya)
* **Key Insights & Visuals:**
  * **Executive KPI Scorecards:** Summarises **$133M Total Revenue**, **1.6M Quantity Ordered**, **$78 Average Unit Cost**, and **38% Discount Percent**.
  * **Order Placement Time-Series (2012–2016):** High-granularity area/line chart tracking daily customer order frequency across a 5-year window, highlighting recurring seasonal cycles and mid-year peaks.
