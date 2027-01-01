# retail-sales-performance-analysis
Multi-tool analysis (SQL, Python, Power BI) of Global Superstore sales, featuring deep-dive profitability metrics and Simpson’s Paradox detection.


# Global Superstore: End-to-End Retail Profitability & Operational Analysis

An end-to-end business intelligence and statistical analysis of the Global Superstore dataset (51,290 transactions across 1,590 customers and 25,035 unique orders from 2011–2014). Using SQL, Python, and Power BI, this project uncovers hidden profit leakages, evaluates SLA shipping bottlenecks, and resolves Simpson's Paradox across discount tiers, ticket sizes, and product categories.

------------------------------------------------------------------------

## Executive Summary & Top-Line KPIs

* Total Sales: $12,642,501.91
* Total Profit: $1,467,457.29
* Overall Profit Margin: 11.61%
* Total Orders: 25,035
* Total Customers: 1,590
* Total Quantity Sold: 178,312 units
* Average Order Value (AOV): $504.99
* Average Discount: 14.29%
* Average Profit / Order: $58.62
* Average Profit / Item: $8.23
* Total Shipping Cost: $1,352,820.69
* Average Shipping / Order: $54.04

### Year-over-Year (YoY) Growth Trajectory
* 2011: $2,259,450.90 Sales | $248,940.81 Profit (4,440 Orders)
* 2012: $2,677,438.69 Sales (+18.5%) | $307,415.28 Profit (+23.49%)
* 2013: $3,405,746.45 Sales (+27.2%) | $406,935.23 Profit (+32.37%)
* 2014: $4,299,865.87 Sales (+26.3%) | $504,165.97 Profit (+23.89%)

------------------------------------------------------------------------

## Key Analytical Findings

### 1. The 20% Discount Cliff & Profit Leakage
Discounts up to 20% remain profitable (+$511.4K net profit), but any discount exceeding 20% triggers severe financial losses:
* No Discount (0%): 15,211 Orders | $6,992,410.95 Sales | +$1,770,695.27 Profit (+$61.04 avg/item)
* Low Discount (1-20%): 7,084 Orders | $3,719,880.18 Sales | +$511,444.10 Profit (+$46.69 avg/item)
* High Discount (21-50%): 4,258 Orders | $1,558,586.12 Sales | -$402,100.43 Loss (-$56.19 avg/item)
* Very High Discount (51-85%): 2,369 Orders | $371,624.66 Sales | -$412,581.66 Loss (-$98.89 avg/item)

* Top Profit-Draining Countries: Turkey (-$98,447.23), Nigeria (-$80,750.72), and Netherlands (-$41,070.07) generate the steepest losses due to heavy discounting (51-85%) with zero full-price orders.
* Top Performing Markets: APAC leads in both revenue ($3.59M, 28.36% share) and profit ($436.0K, 29.71% share), while Canada maintains the highest profit margin (26.62%).

### 2. Pareto Principle (80/20 Rule) & Product Portfolio
* 12.83% of Products Drive 80% of Profit: Out of 3,788 unique products, just 486 products generate 80% of total company profit.
* Top Profitable SKU: Canon imageCLASS 2200 Advanced Copier generated $25,199.93 in profit across just 5 orders ($5,039.99 avg profit/order).
* Sub-Category Bleeding Money: Tables is the only unprofitable sub-category overall, losing -$64,083.39 (-8.46% margin) despite generating $757,041.92 in sales.
* Worst Loss-Making SKUs: Cubify CubeX 3D Printer Double Head Print (-$8,879.97 loss at 53.33% avg discount) and Lexmark MX611dhe Monochrome Laser Printer (-$4,589.97 loss at 40% avg discount).

------------------------------------------------------------------------

## Simpson's Paradox & Statistical Dispersion

### 1. Resolving Simpson's Paradox
* The Aggregated Illusion: At the macro level, offering a Low Discount (1-20%) appears to boost Average Order Value from $241.04 (at 0% discount) to $339.62—making moderate discounting look like a strong revenue driver.
* The Disaggregated Reality: When data is segmented across Transaction Ticket Tiers (Small $0-$31, Average $31-$86, Large $86-$252, and Bulk $252-$22,639) and Product Categories, the trend reverses:
  - Within every individual ticket tier, average sales remain flat or decline slightly under discounting.
  - Meanwhile, average profit drops immediately across every single tier as soon as any discount is introduced (e.g., Bulk Ticket profit drops from +$195.18 at 0% discount to +$108.13 at 1-20%, and crashes to -$645.86 at 51-85%).
  - The apparent AOV jump in aggregated data is caused by mix-shift bias (a higher concentration of Bulk orders receiving 1-20% discounts), not discounts increasing basket size.

### 2. Coefficient of Variation (CV) & Dispersion Analysis
* Overall Sales Instability: Sales exhibit a high Coefficient of Variation of 197.8%.
* Debunking the B2B Hypothesis: Segment-level CVs are uniformly high across Consumer (194.41%), Corporate (196.07%), and Home Office (209.69%), proving that dispersion is not caused by corporate bulk orders.
* True Root Cause: Category breakdown pinpoints Office Supplies (CV: 247.17%) as the primary driver of variance—spanning from $0.44 (Hoover Replacement Belt) to $9,892.74 (GBC Ibimaster 500 Binding System).

------------------------------------------------------------------------

## Logistics & SLA Breach Analysis

* Overall SLA Performance: 80.23% of orders met delivery SLAs, while 20.66% (5,173 orders) breached SLA targets.
* Primary Operational Bottleneck: Second Class - Medium Priority shipments account for the highest volume of delays (1,478 breached orders), followed by Standard Class - Medium Priority (952).
* Regional & Country Hotspots: Central (22.37%) and Caribbean (22.57%) show the highest regional breach rates. Among major markets, United Kingdom (25.42%), Netherlands (26.96%), and France (23.24%) experience the highest fulfillment delays.

------------------------------------------------------------------------

## Tech Stack & Methodology

1. Python (Pandas, NumPy, SciPy, Matplotlib, Seaborn)
   - Data Quality & Cleaning: Audited 51,290 rows and 24 columns; standardized column names, converted string dates to datetime objects, and dropped postal_code (80.51% null values).
   - Feature Engineering: Created year, month, quarter, day_name, Processing_Time, sla_status, custom discount_bucket tiers, and quantile-based sales_bucket tiers.
   - Statistical Validation: Performed IQR outlier detection (5,655 high-value transactions), correlation analysis (Sales vs. Shipping Cost = 0.77; Discount vs. Profit = -0.32), Coefficient of Variation tests, and Simpson's Paradox cross-matrix validation.

2. SQL
   - Extracted core business KPIs, Year-over-Year and Month-over-Month growth rates, Pareto cumulative profit rankings, and multi-dimensional profit-leakage aggregations.

3. Power BI
   - Designed an interactive multi-page executive dashboard featuring dynamic KPI cards, YoY/QoQ trendlines, geographic profit maps, discount simulation slicers, and SLA fulfillment tracking.

------------------------------------------------------------------------

## Strategic Business Recommendations

1. Enforce a 20% Discount Cap: Implement automated manager-approval gates for any discount above 20%, directly preventing $814.6K+ in combined margin erosion.
2. Audit Pricing & Shipping on Tables: Renegotiate supplier costs and shipping subsidies for the Tables sub-category (-$64K net loss) and high-loss SKUs (Cubify CubeX 3D Printers).
3. Eliminate Unprofitable Deep-Discount Markets: Restructure promotional strategies in Turkey, Nigeria, and Netherlands, where 51-85% discounting has eliminated all profitability.
4. Optimize Second-Class Fulfillment in Europe: Audit warehouse dispatch workflows for Second Class orders across the UK, France, and Netherlands to reduce the 20.66% SLA breach rate.

------------------------------------------------------------------------
