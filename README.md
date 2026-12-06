# E-Commerce Executive Performance & Profitability Dashboard (Tableau)

🔗 **Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com:9443/views/E-CommerceExecutivePerformanceProfitabilityDashboard/E-CommerceExecutivePerformanceProfitabilityDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

![Dashboard Preview](dashboard_preview.png)

---

## 📌 Project Overview
An end-to-end Business Intelligence and Data Analytics project built in **Tableau Desktop Public Edition** to evaluate revenue growth, category profitability, fulfillment SLA performance, product return rates, and regional demand across an Indian e-commerce operation (**January 2025 – November 2026**).

The dashboard enables stakeholders to shift from high-level executive KPIs to granular product-level margin analysis using dynamic parameters, sets, Level of Detail (LOD) expressions, and interactive cross-filtering.

---

## 🗂️ Dataset & Data Modeling
* **Source Scope:** 1,050 raw transaction records cleaned and filtered to **1,030 valid orders** spanning 23 months (Jan 2025 – Nov 2026).
* **Relational Schema:** Modeled across three normalized tables using Tableau Relationships:
  * `Orders_Master` (Order dates, ship dates, quantities, discounts, customer IDs, city/state geography)
  * `Products_Master` (Product hierarchy: Category → Sub-Category → Product Name, Unit Price INR, Unit Cost INR)
  * `Returns_Log` (Order return status and defect/transit return reasons)
* **Data Preparation:** Standardized product names (`Product_Name_Clean`), validated numeric quantities (`Quantity_Clean`), built multi-level drill-down hierarchies, and grouped continuous discounts into `10%` intervals (`Discount Pct (bin)`).

---

## 📊 Key Business Insights

### Category Performance Breakdown
| Category | Gross Revenue (INR) | Net Revenue (INR) | Total Profit (INR) | Profit Margin (%) | Return Rate (%) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Electronics** | ₹3,90,30,556 | ₹3,43,81,019 | ₹39,95,969 | 11.6% | 18.9% |
| **Fashion** | ₹46,98,293 | ₹41,82,466 | ₹16,55,716 | 39.6% | 18.8% |
| **Home & Kitchen** | ₹47,25,285 | ₹41,67,582 | ₹12,62,782 | 30.3% | 17.5% |
| **Overall Total** | **₹4,84,54,134** | **₹4,27,31,067** | **₹69,14,467** | **16.2%** | **18.6%** |

* **Volume vs. Margin Trade-Off:** **Electronics** generates **80.5%** of total net revenue (₹3.44 Cr), led by high-ticket items like the *Dell XPS 13 Laptop* (₹54.6L) and *Asus ROG Strix Gaming Laptop* (₹51.9L), but operates at a thin **11.6%** profit margin.
* **High-Margin Growth Drivers:** **Fashion** (**39.6%** margin) and **Home & Kitchen** (**30.3%** margin) contribute significantly higher profitability per rupee sold, offering strong upsell opportunities to improve blended company margin.
* **Return Rate Exposure:** Nearly **1 in 5 orders (18.6%)** is returned across categories due to defective items or transit damage, creating direct margin erosion in high-value electronics.

---

## 🛠️ Technical Implementation in Tableau

### 1. Core KPI & Operational Calculations
* **Row-Level vs. Aggregate Logic:** Computed `Gross_Revenue`, `Net_Revenue`, and `Profit` at the row level while wrapping ratios (`Profit_Margin_Pct = SUM([Profit]) / SUM([Net_Revenue])` and `Return_Rate_Pct`) in `SUM()` aggregations to preserve true weighted averages.
* **Fulfillment SLA Tracking:** Calculated shipping turnaround via `DATEDIFF('day', [Order_Date], [Ship Date])` and classified shipments into **Fast (1–2 Days)**, **Standard (3–5 Days)**, and **Delayed (>5 Days)** tiers.

### 2. Level of Detail (LOD) Expressions
* **`Customer_LTV` (`{FIXED}`):** `{ FIXED [Customer ID] : SUM([Net_Revenue]) }` — measures total customer lifetime spend independent of view granularity.
* **`First_Order_Date` & `Customer_Type` (`{FIXED}`):** Identifies each customer's earliest purchase date to classify transactions into **New Customer** vs. **Repeat Customer** cohorts.
* **`Order_Level_Revenue` (`{INCLUDE}`):** `{ INCLUDE [Order ID] : SUM([Net_Revenue]) }` — preserves order-level granularity inside category views for accurate Average Order Value (AOV) analysis.
* **`State_Total_Revenue` (`{EXCLUDE}`):** `{ EXCLUDE [City] : SUM([Net_Revenue]) }` — benchmarks individual city sales against parent state totals.

### 3. Table Calculations
* **`Cumulative_Revenue`:** `RUNNING_SUM(SUM([Net_Revenue]))` tracking cumulative top-line growth to ₹4.27 Cr.
* **`MoM_Revenue_Growth_Pct`:** `(SUM([Net_Revenue]) - LOOKUP(SUM([Net_Revenue]), -1)) / ABS(LOOKUP(SUM([Net_Revenue]), -1))` measuring month-over-month momentum.
* **`Moving_Avg_3M_Revenue`:** `WINDOW_AVG(SUM([Net_Revenue]), -2, 0)` smoothing monthly volatility into a 3-month rolling trendline.
* **`Product_Profit_Rank`:** `RANK_DENSE(SUM([Profit]))` for tie-safe product profitability ranking.

### 4. Interactive Parameters, Sets & Dashboard Actions
* **Dynamic KPI Switcher (`Select_KPI_Parameter` + `CASE`):** Allows users to toggle the product ranking chart live between **Net Revenue**, **Total Profit**, and **Order Volume (`COUNTD([Order ID])`)**.
* **Dynamic Top-N Filter (`Top_N_Products_Param` + `Top_N_Products_Set`):** Dynamically resizes product rankings from Top 3 to Top 20 items, color-coded by `Profit_Margin_Pct`.
* **What-If Discount Simulator (`What_If_Discount_Shock`):** Models the bottom-line impact of `-10%` to `+15%` discount changes on `Simulated_Profit`.
* **Cross-Filtering (`Use as Filter`):** Clicking any state on the **Regional Map** or category in the **Category KPI Table** dynamically filters the monthly trendline and Top-N product bars.

---

## 📁 Repository Structure
```text
├── README.md                                           # Project documentation, insights & technical architecture
├── dashboard_preview.png                               # Full-screen preview of the interactive Tableau dashboard
├── E-Commerce_Executive_Performance_Dashboard.twbx     # Packaged Tableau workbook with data extract & calculations
└── data/
    └── ecommerce_raw_dataset.xlsx                      # Raw e-commerce dataset (Orders, Products, Returns)
```

---

## 👤 Author
**Aditya Warankar**  
*Aspiring Data Analyst | SQL • Python • Tableau • Power BI • Advanced Excel*  
[LinkedIn](https://www.linkedin.com/in/aditya-warankar-2013571b9) | [Tableau Public](https://public.tableau.com/app/profile/aditya.warankar)
