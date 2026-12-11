# Supply Chain Management & Financial Impact Analysis — SQL and Power BI
> ### Part 1 - SQL Analysis  
> ### Part 2 - Power BI Dashboard

---

A data analytics project analyzing a multi-table supply chain dataset across sales performance, product profitability, supplier evaluation, delivery efficiency, and shipping cost impact. All analysis was performed in MySQL using a structured 4-table relational database covering 98,000+ order records. 

Every query in this project is annotated with its business question and the finding it produced — making the SQL file readable as both code and analysis documentation.

---

## SQL Analysis (Part 1)

### 1. Customer Type & Industry Revenue
![SQL Analysis - Customer Type and Industry Revenue](Images/sql_screenshot_1.png)

These queries join the `customers` and `orders` tables on `Customer_ID` and aggregate sales with `SUM()`, grouped first by customer type and then by industry. Results are sorted in descending order to rank each group. Institutional customers generate the most revenue among customer types. By industry, Automotive ranks highest and Construction ranks lowest.

### 2. Regional Sales & Overall Business Performance
![SQL Analysis - Regional Sales and Business Performance](Images/sql_screenshot_2.png)

The first query ranks US regions by total sales, showing South and Midwest as the top two and Northeast as the lowest. The second query summarizes overall performance using `COUNT()`, `MAX()`, `MIN()`, and `SUM()`. It returns 15,250 orders, a largest single sale of 88,720.19, a smallest of 6.30, and total sales of 118,005,124.31.

### 3. Product Category Revenue & Gross Profit
![SQL Analysis - Product Categories and Gross Profit](Images/sql_screenshot_3.png)

Joining `orders` with `products`, the first query identifies the top three categories by revenue: Cleaning & Facility, Packaging, and Tools. The second query calculates gross profit per product as total sales minus total cost (`Quantity * unit_cost`). Multi-Pack Impact Wrench - 1089 lb delivers the highest gross profit.

### 4. Supplier Cost & Sales Analysis
![SQL Analysis - Supplier Cost and Sales](Images/sql_screenshot_4.png)

The first query joins `products` with `suppliers` to rank suppliers by the total unit cost of their products, with Titan Systems Inc. highest at 7,969.99. The second query uses a three-table join (`suppliers`, `products`, `orders`) to rank suppliers by sales generated. Midwest Manufacturing Co. leads in total sales, giving a clear view of both cost exposure and revenue contribution by supplier.

### 5. Delivery Status & Regional Delays
![SQL Analysis - Delivery Status and Regional Delays](Images/sql_screenshot_5.png)

The first query counts orders by `Delivery_Status` to show how reliably shipments arrive, with "On Time" being the most frequent status. The second query joins `customers` and `orders`, filters for delayed deliveries, and groups them by region. This helps pinpoint which customer regions experience the most delivery issues.

### 6. Products with the Highest Shipping Cost
![SQL Analysis - Product Shipping Cost](Images/sql_screenshot_6.png)

This query joins `products` with `orders` and sums `shipping_cost` per product, ranked in descending order. Multi-Pack Impact Wrench - 1089 lb has the highest total shipping cost at 168,180.31. Identifying high-cost products like this supports better logistics and pricing decisions.

### 7. Shipping Cost Categorization
![SQL Analysis - Shipping Cost Categories](Images/sql_screenshot_7.png)

After profiling shipping costs with `AVG()`, `MAX()`, and `MIN()`, a `CASE` statement segments orders into High (700 or more), Low (200 or less), and Average shipping cost categories. Each category is summarized by order count and total sales. The Low category has the highest order volume but the lowest total sales, so it is the segment management should investigate first.

### 8. Product Category Sales Ranking
![SQL Analysis - Product Category Sales](Images/sql_screenshot_8.png)

This query joins `products` with `orders` and totals `sales_amount` by category, sorted from highest to lowest. Cleaning & Facility generates the highest sales amount, consistent with its top ranking in the earlier category revenue analysis. It confirms this category as a core revenue driver.

### 9. Core KPIs & Category Gross Profit
![SQL Analysis - Core KPIs and Category Gross Profit](Images/sql_screenshot_9.png)

The first two queries calculate the headline KPIs: total sales amount and total shipping cost, which comes to 6,262,727.64. The third query joins `products` with `orders` to compute gross profit per category (sales minus `unit_cost * Quantity`). Packaging ranks highest with a gross profit of 5,854,835.56.

### 10. Top City & Region by Performance
![SQL Analysis - Top City and Region](Images/sql_screenshot_10.png)

The first query groups total sales by city, with Atlanta generating the highest sales amount. The second query uses a three-table join across `customers`, `orders`, and `products` to rank regions by gross profit. The South region delivers the highest gross profit, reinforcing its strong position in earlier regional sales results.

### 11. Products Requiring Management Review
![SQL Analysis - Financial Impact by Category](Images/sql_screenshot_11.png)

This query summarizes sales amount, quantity sold, and shipping cost for each product category, sorted in ascending order across all three metrics. Surfacing the weakest performers first makes underperformance easy to spot. Based on this financial impact view, Electrical products are the category management should investigate.

### 12. High-Sales Customer Segments vs. Shipping Cost
![SQL Analysis - Customer Segments and Shipping Cost](Images/sql_screenshot_12.png)

The query joins `customers` with `orders` and compares total sales against total shipping cost for each customer type. Institutional customers rank highest in sales and also carry the highest shipping cost. This indicates a high-value segment where logistics costs may be eroding margins and are worth monitoring.

---

## KPI Summary

| KPI | Value |
|-----|-------|
| Total Sales Amount | $118,005,124 |
| Total Shipping Cost | $5,854,836 |
| Total Orders | 15,250 |
| Maximum Single Sale | $88,720.19 |
| Minimum Single Sale | $6.30 |
| Top Product (Gross Profit) | Multi-Pack Impact Wrench - 1089 lb |
| Top Category (Gross Profit) | Packaging |
| Top City (Sales) | Atlanta |
| Top Region (Gross Profit) | South Region |
| Top Supplier (Sales) | Midwest Manufacturing Co. |

---

## Database Structure

| Table | Records | Description |
|-------|---------|-------------|
| `orders` | 100,000 | Order transactions, sales amounts, shipping costs, delivery status |
| `customers` | 5,000 | Customer type, industry, region, city |
| `products` | 2,000 | Product name, category, unit cost, unit price |
| `suppliers` | 250 | Supplier name, linked to products via Supplier_ID |

**Table Relationships:**
- `customers` → `orders` via `Customer_ID`
- `products` → `orders` via `Product_ID`
- `suppliers` → `products` via `Supplier_ID`

---

## Analysis Sections & Key Findings

### 1. Sales & Customer Performance Analysis

| Business Question | Finding |
|------------------|---------|
| Which customer types generate the most revenue? | Institutional customers generate the most revenue |
| Which industries generate the highest revenue? | Automotive is highest; Construction is lowest |
| Top 2 US regions by sales? | South and Midwest lead; Northeast is lowest |
| Overall business performance? | 15,250 total sales; $118M total revenue |

---

### 2. Product Performance Analysis

| Business Question | Finding |
|------------------|---------|
| Top 3 product categories by revenue? | Cleaning & Facility, Packaging, Tools |
| Which product generates the highest gross profit? | Multi-Pack Impact Wrench - 1089 lb |

---

### 3. Supplier Performance Analysis

| Business Question | Finding |
|------------------|---------|
| Supplier with highest total product cost? | Titan Systems Inc. ($7,969.99) |
| Supplier whose products generate highest sales? | Midwest Manufacturing Co. |

---

### 4. Supply Chain & Financial Impact Analysis

| Business Question | Finding |
|------------------|---------|
| Most frequent delivery status? | On Time |
| Region with most delayed deliveries? | Identified via WHERE + GROUP BY |
| Product with highest shipping cost? | Multi-Pack Impact Wrench - 1089 lb ($168,180.31) |
| Which shipping category needs investigation? | Low Shipping Cost — highest order count but lowest total sales |
| Which product category has highest sales? | Cleaning & Facility |
| Which products need financial investigation? | Electrical products |
| Which customer segment has high sales + high shipping? | Institutional customers |

---

## SQL Concepts & Functions Used

| Concept / Function | Purpose |
|--------------------|---------|
| `CREATE DATABASE` / `USE` | Database setup |
| `ALTER TABLE` / `MODIFY` | Data type normalization |
| `DESCRIBE` | Schema inspection |
| `SELECT` / `FROM` / `WHERE` | Core data retrieval |
| `INNER JOIN` (2-table) | Connecting customers ↔ orders, orders ↔ products |
| `INNER JOIN` (3-table) | Connecting suppliers → products → orders |
| `GROUP BY` / `ORDER BY` | Aggregation and sorting |
| `SUM()` / `COUNT()` / `MAX()` / `MIN()` / `AVG()` | Aggregate functions |
| `CASE WHEN` | Shipping cost categorization |
| `AS` (aliasing) | Table and column aliases |
| `LIMIT` / `OFFSET` | Result limiting |
| Gross Profit Calculation | `SUM(sales_amount) - SUM(quantity × unit_cost)` |

---

## Recommendations

Based on the analysis findings:

1. **Investigate Multi-Pack Impact Wrench shipping cost** — it generates the highest gross profit but also the highest shipping cost ($168,180), which could be significantly eroding margin

2. **Review the Northeast region's gross profit** — it is the lowest performing region despite not being the lowest in raw sales, suggesting a cost or margin issue worth investigating

3. **Investigate Construction and Food Service industries** — both are the lowest sales-generating industries across the entire customer base and may benefit from targeted sales or pricing strategy review

---
---

# Power BI Dashboard (Part 2)

The final phase of this project turns the SQL analysis into an interactive Power BI dashboard. It gives stakeholders a single view of sales performance, customer mix, and shipping cost, with slicers to drill into any region, supplier type, or state.

---

### Objectives

- Identify which product categories, customer types, and regions drive the most sales.
- Understand where shipping cost concentrates by industry and product category.
- Track headline KPIs (sales, unit cost, shipping cost) in one place.
- Provide interactive filtering so users can explore the data without writing queries.

---

### Data Model

![Power BI Data Model](Images/Data_Model_View.png)

The model uses four related tables, with `orders` as the central fact table. All relationships are one-to-many, so filters flow cleanly from the dimension tables down to the transactions.

| Table | Role | Key Columns |
|---|---|---|
| `orders` | Fact table | Order_ID, Customer_ID, Product_ID, Order_Date, Quantity, Sales_Amount, Shipping_Cost, Delivery_Status, Order_Status |
| `customers` | Dimension | Customer_ID, Customer_Name, Customer_Type, Industry, Region, State, City |
| `products` | Dimension | Product_ID, Product_Name, Category, Subcategory, Supplier_ID, Unit_Cost, Unit_Price |
| `suppliers` | Dimension | Supplier_ID, Supplier_Name, Supplier_Type, Region, State, City, Payment_Terms |

**Relationships**

- `customers` (1) → `orders` (*) on `Customer_ID`
- `products` (1) → `orders` (*) on `Product_ID`
- `suppliers` (1) → `products` (*) on `Supplier_ID`

---

### Dashboard Preview

![Regional Sales and Shipping Cost Analysis Dashboard](Images/Dashboard_Screenshot.png)

**Interactive filters:** Region, Supplier_Type, and State. Every visual and KPI card responds to these slicers.

---

### Key Performance Indicators

| KPI | Value |
|---|---|
| Total Sales Amount | **782.03M** |
| Average Unit Cost | **430.46** |
| Total Shipping Cost | **41.23M** |

Shipping cost equals roughly **5.3%** of total sales, a useful benchmark for tracking logistics efficiency.

---

### Visual Breakdown & Insights

#### 1. Which Product Category Produces the Highest Sales?
Tools (about 114M), Packaging (about 113M), and Cleaning & Facility (about 112M) form a tight leading group and together contribute roughly 43% of total sales. Electrical is the weakest category at about 71M.

#### 2. Customer Type Breakdown by Total Sales
Retail Chain, Commercial, and Institutional customers each contribute around 158M to 160M, with Government and Industrial slightly behind at about 150M. Revenue is evenly spread across segments, so the business does not depend on a single customer type.

#### 3. Which Region Produces the Highest Sales?
South leads at about 217M, followed by Midwest (about 207M) and West (about 200M). Northeast trails at about 156M, roughly 28% below the South, making it the main growth opportunity.

#### 4. Total Shipping Cost by Industry
Hospitality (4.59M) and Automotive (4.49M) carry the highest shipping cost, followed by Education (4.32M). Food Service is lowest at 3.77M. The funnel shows a narrow spread (100% down to 82.2%), so no single industry dominates logistics spend.

#### 5. Product Category Wise Shipping Cost
Tools (6.01M, 14.58%), Packaging (5.97M, 14.48%), and Cleaning & Facility (5.88M, 14.26%) account for the largest shares of shipping cost. Electrical is lowest at 3.8M (9.22%). Each category's shipping share closely matches its sales share, so shipping cost scales with sales volume and no category is disproportionately expensive to ship.

---

### Business Takeaways

- **Core revenue drivers:** Tools, Packaging, and Cleaning & Facility should remain priorities for inventory, marketing, and supplier negotiation.
- **Regional opportunity:** Northeast has the lowest sales. Targeted campaigns or sales coverage there could close the gap with other regions.
- **Balanced customer base:** With five segments within a narrow band, growth can come from any segment rather than depending on one.
- **Logistics efficiency:** Shipping cost is proportional to sales across categories. The biggest savings potential lies in high-spend industries such as Hospitality and Automotive.
- **Underperforming category:** Electrical has the lowest sales and the lowest shipping cost, so it deserves a review of demand, pricing, and margin.

---

### Tools & Technologies

- **Power BI Desktop** for data modeling, DAX measures, and dashboard design
- **SQL** for the exploratory analysis and KPI validation (see the SQL section above)
- **Data model:** Star/snowflake schema with one fact table and three dimension tables

---

### How to Use

1. Download the `.pbix` file and open it in Power BI Desktop.
2. Use the **Region**, **Supplier_Type**, and **State** slicers at the top to filter the dashboard.
3. Click any bar, slice, or funnel segment to cross-filter the other visuals.
4. Select the same item again (or click blank space) to clear the highlight.

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

> *This is a self-driven project created for learning and portfolio purposes.*
