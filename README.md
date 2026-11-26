# Amazon India vs Flipkart — E-Commerce Performance Analytics

**Author / Maintainer:** Kartik Mehta ([GitHub](https://github.com/kartikmehta1717))  
**Repository:** [Amazon-vs-Flipkart-Ecommerce-Analytics.](https://github.com/kartikmehta1717/Amazon-vs-Flipkart-Ecommerce-Analytics.)

## Project status
- **MySQL Database & SQL Analysis (Completed):** Created the `a_vs_f` database in MySQL 8.0, loaded **161,279 rows** across 7 tables from `data/processed/`, added table indexes, reviewed and fixed `sql/Amazon_vs_Flipkart_Analysis_Reference.sql`, and executed all 14 analytical queries.
- **GitHub Upload (Completed):** Initialized Git and pushed the project to `https://github.com/kartikmehta1717/Amazon-vs-Flipkart-Ecommerce-Analytics.`.
- **Power BI (In Progress):** Customizing the interactive dashboard with updated KPIs and insights.

## Tools
- Microsoft Excel: initial inspection, cleaning checks, PivotTables and charts
- Python (Pandas): reproducible data cleaning and preprocessing
- MySQL 8.0: relational storage (`a_vs_f` database) and business analysis
- Power BI: interactive reporting

## Database & SQL Summary
Loaded tables in `a_vs_f`:
- `categories`: 1,000 rows
- `customers`: 21,862 rows
- `products`: 5,000 rows
- `orders`: 36,000 rows
- `order_items`: 50,000 rows
- `payments`: 36,000 rows
- `reviews`: 11,417 rows

### SQL Fixes Applied (`sql/Amazon_vs_Flipkart_Analysis_Reference.sql`)
- **Q12:** Fixed the review-to-order join to map through `order_items` on `product_id` instead of loosely joining on `customer_id`.
- **Q13:** Updated the Pareto 80% threshold condition to `(Running_Total - Revenue) / Total_Amazon_Revenue < 0.80` so the product crossing the 80% mark is included.
- **Indexes:** Removed redundant primary-key indexes (`idx_order_id`, `idx_customer_id`, `idx_category_id`) and invalid prefix lengths on `VARCHAR` columns.

### Key Findings (from executed queries)
- **Revenue & AOV:** Equal order volume (18,000 orders each), with Flipkart generating higher total revenue (₹59.72 Cr vs ₹50.87 Cr) and higher delivered AOV (₹32,986.61 vs ₹28,839.28).
- **Top Categories:** Electronics / Mobiles & Electronics lead revenue on both platforms, followed by Home and Sports.
- **Retention & Cancellations:** Both platforms have >52% repeat customers; cancellation rates are 8.89% on Amazon and 9.68% on Flipkart.

## Folder guide
- `data/raw/`: original Amazon and Flipkart Excel workbooks
- `data/processed/`: combined CSV files (`161,279` total rows)
- `excel/`: workbook copies for inspection and Excel analysis
- `python/`: reference cleaning notebook; create your own customized notebook here
- `sql/`: validated and updated SQL analysis script (`Amazon_vs_Flipkart_Analysis_Reference.sql`)
- `powerbi/`: reference PBIX; create your own dashboard copy here
- `documentation/`: reference README and license

## Attribution
This workspace includes reference materials from:
https://github.com/mayanksingh2108/Amazon-vs-Flipkart-Performance-Project

The original project and its assets belong to their respective author. Retain applicable license/attribution notices. Do not claim copied work as entirely original.

## Next steps
1. Inspect raw workbook sheets and dimensions in Excel if needed.
2. Re-run and validate the cleaning workflow in Python.
3. Build a redesigned Power BI dashboard with custom KPIs and insights.
