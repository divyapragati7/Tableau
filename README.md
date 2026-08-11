# Retail Performance Analytics Dashboard Using Tableau

## Project Overview

This project analyzes retail sales performance using the Superstore dataset to identify revenue drivers, profitability trends, customer behavior, and regional performance. The objective is to provide business stakeholders with an interactive dashboard that supports data-driven decision-making related to sales growth, profit optimization, and operational efficiency.

## Business Problem

The company operates across multiple regions and product categories but lacks a centralized view of performance metrics. Management wants to understand:

* Which products and categories generate the highest revenue and profit.
* Which regions perform best and worst.
* How discounts affect profitability.
* Which customer segments contribute most to sales.
* How sales and profit trends change over time.

## Tools Used

* Tableau Desktop
* Microsoft Excel
* Tableau Public
* GitHub

## Dataset

Sample Superstore Dataset

### Key Fields

* Order Date
* Ship Date
* Region
* State
* Category
* Sub-Category
* Customer Segment
* Sales
* Quantity
* Discount
* Profit

---

## Data Preparation

### Data Quality Checks

* Verified missing values.
* Checked duplicate Order IDs.
* Standardized date fields.
* Validated numerical fields such as Sales, Profit, and Discount.

### Derived Metrics

#### Profit Margin

Profit / Sales

#### Average Order Value

Sales / Distinct Orders

#### Shipping Duration

Ship Date - Order Date

---

## Key Performance Indicators (KPIs)

### Executive Metrics

* Total Sales
* Total Profit
* Total Orders
* Profit Margin %
* Average Order Value

---

## Dashboard Design

### Dashboard 1: Executive Overview

Purpose:
Provide management with a high-level view of business performance.

Visualizations:

1. KPI Cards

   * Total Sales
   * Total Profit
   * Profit Margin
   * Total Orders

2. Monthly Sales Trend

   * Line Chart

3. Monthly Profit Trend

   * Line Chart

4. Sales by Category

   * Bar Chart

5. Regional Sales Distribution

   * Filled Map

Filters:

* Year
* Region
* Category

---

### Dashboard 2: Product Performance Analysis

Purpose:
Identify best-performing and underperforming products.

Visualizations:

1. Top 10 Products by Sales

2. Top 10 Products by Profit

3. Category vs Sub-Category Performance

4. Discount Impact Analysis

   * Scatter Plot
   * X-axis: Discount
   * Y-axis: Profit

Insights:

* High-discount products often generate lower profits.
* Technology products produce higher margins.

---

### Dashboard 3: Customer and Regional Analysis

Purpose:
Understand customer purchasing behavior.

Visualizations:

1. Sales by Customer Segment

2. Profit by Customer Segment

3. Sales by State

4. Regional Profitability Map

5. Top Customers by Revenue

Insights:

* Consumer segment contributes highest revenue.
* Certain states generate high sales but low profits.

---

## Business Insights

### Insight 1

Technology category generated the highest profit contribution despite lower order volume than Office Supplies.

### Insight 2

Furniture generated significant revenue but exhibited lower profit margins due to discounting.

### Insight 3

The West region consistently outperformed other regions in both sales and profit.

### Insight 4

Higher discount levels showed a negative correlation with profitability.

### Insight 5

A small percentage of products contributed disproportionately to overall revenue, following the Pareto principle.

---

## Recommendations

### Pricing Strategy

Reduce excessive discounting on low-margin products.

### Product Focus

Increase marketing investment in high-profit technology products.

### Regional Expansion

Replicate successful sales strategies used in the West region.

### Inventory Optimization

Prioritize stocking top-performing products.

### Customer Retention

Develop loyalty programs targeting high-value customers.

---

## Tableau Features Implemented

* Interactive Filters
* Dashboard Actions
* Geographic Mapping
* Calculated Fields
* Parameters
* Dynamic KPI Cards
* Drill-Down Analysis
* Tooltips
* Cross-Filtering

---

## Outcome

The dashboard provides a centralized analytics solution that enables stakeholders to monitor sales performance, identify profit opportunities, and make informed business decisions through interactive visualizations and real-time insights.

## Future Enhancements

* Customer Lifetime Value Analysis
* Sales Forecasting
* Profit Prediction Models
* Inventory Analytics
* Automated Reporting Pipeline
