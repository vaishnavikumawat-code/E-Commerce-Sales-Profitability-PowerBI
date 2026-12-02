# E-Commerce Sales Forecasting & Profitability Analysis

An interactive, single-page **Microsoft Power BI** dashboard designed to evaluate historical e-commerce sales performance, regional and category-level profitability, promotional discount impact, order fulfillment status, and future sales projections using built-in time-series forecasting.

---

## Dashboard Preview

![E-Commerce Sales Forecasting & Profitability Analysis](dashboard_preview.png)


---

## Key Performance Indicators (KPI Overview)

| KPI Metric | Value | Business Context |
| :--- | :--- | :--- |
| **Total Sales** | **$36.78M** | Cumulative revenue generated across all orders |
| **Total Orders** | **66K** | Total distinct customer orders processed |
| **Total Discount** | **$3.73M** | Total promotional discount granted on transactions |
| **Total Profit** | **$3.97M** | Net cumulative profit earned across categories and regions |
| **Profit Margin %** | **11.00% (0.11)** | Overall net profit ratio (`Total Profit / Total Sales`) |

---

## Dashboard Visuals & Analytical Breakdown

1. **Monthly Sales Trend & Forecast (Line Chart with Confidence Interval):**
   * Tracks historical monthly revenue alongside Power BI's built-in Exponential Smoothing forecast cone to project future demand trends and upper/lower confidence bounds.
2. **Region-wise Sales & Profit (Clustered Bar Chart):**
   * Compares total sales against net profit across global regions — led by **Western Europe**, **Central America**, **South America**, and **Northern Europe**, followed by **Southern Europe**, **Southeast Asia**, and **Oceania**.
3. **Top Categories: Sales vs. Profit (Clustered Column Chart):**
   * Highlights the top 8 revenue-generating categories (**Fishing**, **Cleats**, **Camping & Hiking**, **Cardio Equipment**, **Women's Apparel**, **Water Sports**, **Indoor/Outdoor Games**, and **Men's Footwear**) alongside their profit contribution.
4. **Discount vs. Profit Margin (Line & Clustered Column Combo Chart):**
   * Evaluates how average discount rates (**~10.14%–10.16%**) interact with category-level profit margins, revealing where steep discounting compresses net profitability.
5. **Order Status Breakdown (Donut Chart):**
   * Monitors operational fulfillment health across order stages: **COMPLETE (33.03% / 22K)**, **PENDING_PAYMENT (21.87% / 14K)**, **PROCESSING (12.02% / 8K)**, **PENDING (11.1% / 7K)**, **CLOSED (7.26%)**, **ON_HOLD**, and **SUSPECTED_FRAUD**.
6. **Interactive Slicers:**
   * Dynamic dropdown filters for **Year**, **Category Name**, **Order Region**, and **Order Status** to slice all visuals in real time.

---

## Key Business Insights

* **Strong Revenue Core:** **Western Europe** and **Central America** account for the largest share of both sales and net profit, making them priority markets for inventory allocation.
* **Category Profitability:** **Fishing** and **Cleats** lead category revenue, while maintaining steady profit margins relative to promotional discounts.
* **Fulfillment Bottleneck Opportunity:** Nearly **22% (14K)** of total orders sit in `PENDING_PAYMENT` alongside `COMPLETE` (**33.03%**), indicating strong potential to recover revenue through automated payment reminders.

---

## Tech Stack & Power BI Workflow

* **Power Query Editor:** Data cleaning, date formatting, removal of irrelevant fields, and validation of numeric metrics.
* **Data Modeling:** Dedicated `Calendar` table linked (`1-to-Many`) to order dates for continuous time-series analysis.
* **DAX (Data Analysis Expressions):** Custom measures for `Total Sales`, `Total Profit`, `Profit Margin %`, `Total Orders`, `Total Discount`, and `Avg Discount %`.
* **Analytics Pane:** Built-in forecasting with a 95% confidence interval.

---
