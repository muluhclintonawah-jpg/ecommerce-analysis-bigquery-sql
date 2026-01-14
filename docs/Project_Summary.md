# Project Summary — E-Commerce Performance Analysis (BigQuery SQL)

## Overview
This project analyzes real-world e-commerce data from Google BigQuery’s public `thelook_ecommerce` dataset to evaluate business performance, customer value, and profitability risks. The goal was to answer practical business questions using SQL and present insights in a clear, recruiter-friendly structure.

The analysis focuses on how pricing decisions, customer behavior, and operational outcomes (such as returns) impact revenue and profit.

---

## Dataset
**Source:** Google BigQuery Public Datasets  
**Dataset:** `thelook_ecommerce`

**Key Tables Used:**
- `orders` — order-level information
- `order_items` — item-level revenue and profit data
- `users` — customer demographic information
- `products` — product attributes

This dataset represents a realistic e-commerce environment commonly used for analytics practice and interviews.

---

## Business Questions Answered

### 1. How do discounts impact profitability?
Analyzed total sales, total profit, and profit margins across different discount levels to identify whether higher discounts drive growth or erode margins.

**Insight:**  
Higher discounts increase sales volume but often reduce profit margins, indicating a need for controlled discount strategies rather than aggressive markdowns.

---

### 2. Who are the most valuable customers?
Joined users, orders, and order items to identify top customers by revenue and profit contribution.

**Insight:**  
A small group of customers accounts for a disproportionately large share of revenue, highlighting opportunities for targeted retention and loyalty strategies.

---

### 3. Are returns and cancellations causing financial losses?
Evaluated order item status to quantify revenue and profit impact from completed, returned, and canceled orders.

**Insight:**  
Returns and cancellations represent a measurable profitability risk and should be monitored as part of operational performance metrics.

---

## SQL Techniques Demonstrated
- Multi-table `JOIN`s
- Aggregation with `SUM`, `COUNT`, and `GROUP BY`
- Business metric calculations (revenue, profit, margins)
- Safe calculations using `SAFE_DIVIDE`
- Result ordering and limiting for decision-making

---

## Tools Used
- **Google BigQuery** — query execution and data exploration  
- **SQL** — data analysis and aggregation  
- **GitHub** — version control and project documentation  

---

## Key Takeaway
This project demonstrates the ability to translate raw transactional data into meaningful business insights using SQL, while maintaining clean documentation and a professional portfolio structure suitable for data analyst roles.
