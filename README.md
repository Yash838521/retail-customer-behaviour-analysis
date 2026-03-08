## Project Overview
This project analyses 3,900 retail transactions spanning multiple product categories to answer key business questions:

Who are our most valuable customers?
Which products and categories drive the most revenue?
Are discount strategies working — or hurting margins?
How can we convert more buyers into subscribers?

The full pipeline covers data ingestion → cleaning → SQL querying → interactive visualisation.

## Key Findings
# Top Revenue Gender -- Male customers generated ~2.1× more revenue than female customers
# Customer Loyalty -- 80% of customers are classified as Loyal (6+ purchases)
# Best Category Clothing leads revenue, followed by Accessories, Footwear, and Outerwear
# Discount RiskHats, Sneakers & Coats have discount rates approaching 50%
# Subscription Gap73% of customers are unsubscribed, including thousands of repeat buyers
# Top Rated ProductGloves lead with an average rating of 3.86
# Express ShoppersExpress shipping customers spend $2 more per transaction on average
# Top Age GroupYoung Adults generate the highest total revenue ($62,143)

Tool
Python -- PandasData ingestion, cleaning, feature engineering
PostgreSQL -- Structured business queries
Power BI -- Interactive dashboard & visualisation

retail-customer-behaviour-analysis/
│
├── customer_shopping_behavior.csv/
│   ├── raw/                     # Original dataset
│   └── cleaned/                 # Processed dataset (post-cleaning)
│
├── notebooks/
│   └── Customer_Shopping_Behavior_Analysis.ipynb      # Python data preparation walkthrough
│
├── sql/
│   ├── 01_revenue_by_gender.sql
│   ├── 02_high_value_discount_users.sql
│   ├── 03_top_rated_products.sql
│   ├── 04_shipping_vs_spend.sql
│   ├── 05_subscribers_vs_non.sql
│   ├── 06_discount_dependency.sql
│   ├── 07_customer_segmentation.sql
│   ├── 08_best_selling_by_category.sql
│   ├── 09_repeat_buyers_subscription.sql
│   └── 10_revenue_by_age_group.sql
│
├── dashboard/
│   └── customer_behaviour_dashboard.pbix   # Power BI file
│
├── reports/
│   └── Customer_Behaviour_Report.pdf       # Full project report
│
└── README.md
