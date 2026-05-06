# Customer-Churn-Prediction-for-Brazilian-E-Commerce-Platform-

📊 Customer Churn Analysis using Olist E-Commerce Dataset

*  Project Overview

This project analyzes customer behavior in an e-commerce platform to identify churn patterns and understand what drives customers to stop purchasing.The dataset comes from Olist and is stored in multiple related tables (customers, orders, payments, reviews, etc.), making SQL an essential part of the analysis.

* The goal of this project is to:

-Understand customer purchasing behavior

-Define churn using business logic

-Create a customer-level dataset for analysis

-Extract insights to improve customer retention

* Dataset Information

-Dataset: Olist Brazilian E-Commerce

-Time Period: 2016 – 2018

-Orders: 100,000+

-Tables Used:customers,orders,order_items,order_payments,order_reviews

* Tools Used

-Python (Pandas, Matplotlib, Seaborn)

-MySQL

-SQLAlchemy

* Project Workflow

-Loaded CSV files into MySQL database

-Combined tables using SQL joins

-Created a master table using CTEs

-Loaded final dataset into Python

-Performed analysis and visualization

* Churn Definition

*A customer is considered churned if they have not made any purchase in the last 180 days.

* Feature Engineering

The following features were created using SQL:

-Total Orders

-Total Spend (price + freight)

-Average Spend per Order

-Average Review Score

-Number of Payment Methods

-Customer Tenure

-Last Purchase Date

-Churn Flag

* Data Visualization & Insights

 1. Customer Distribution by State

 Insight:

-A majority of customers are concentrated in a few states

-Indicates regional dominance in customer base

-Marketing strategies can be region-specific

 2. Payment Method Distribution

 Insight:

-Credit card is the most preferred payment method

-Other methods like boleto and vouchers form smaller segments

-Different payment types may represent different customer groups

 3. Churn Distribution

 Insight:

-A significant number of customers have churned

-Highlights the importance of retention strategies

 4. Total Spend vs Churn

 Insight:

-Customers with higher total spending are less likely to churn

-Low-spending customers show higher churn probability

-High-value customers should be prioritized

 5. Review Score vs Churn

 Insight:

-Customers with lower review scores tend to churn more

-Customer satisfaction plays a major role in retention

* Key Insights Summary

-Customer satisfaction strongly impacts churn

-High-value customers are more loyal

-Inactive customers are at high risk of churn

-Payment behavior can indicate customer segments

-Region-wise concentration suggests targeted marketing opportunities


* Business Recommendations

-Improve customer experience to increase satisfaction

-Target inactive customers with offers and campaigns

-Focus on retaining high-value customers

-Use personalized marketing strategies

-Monitor customer feedback regularly


* Conclusion

*This project shows how data from multiple sources can be combined and analyzed to understand customer behavior.By defining churn and analyzing customer patterns, businesses can take proactive steps to improve retention and overall performance.
