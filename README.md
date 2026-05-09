# E-Commerce Customer Analytics: RFM Segmentation

## 📌 Project Overview
This project analyzes a dataset of over 540,000 transactions from a UK-based online retailer. The goal is to move beyond basic reporting and implement a data-driven RFM (Recency, Frequency, Monetary) Analysis to understand customer behavior and optimize marketing strategies for international growth.

## 🛠 Tech Stack
*   Analysis: Python (Pandas, NumPy, Datetime)
*   Visualization: Seaborn, Matplotlib
*   Business Intelligence: Tableau (Interactive Dashboards)
*   Environment: Google Colab / Jupyter Notebook

## 📈 Methodology

### 1. Data Cleaning & Preparation
*   Removed records missing CustomerID to ensure individual tracking.
*   Filtered out returns and cancellations (negative quantities) to maintain revenue accuracy.
*   Calculated TotalSum per transaction to track gross revenue.

### 2. RFM Feature Engineering
Engineered a customer-level dataframe calculating:
*   Recency: Days since the last transaction.
*   Frequency: Total number of distinct orders.
*   Monetary: Total revenue generated per customer.

### 3. Segmentation Logic
Applied statistical quartiles (1-4 scores) to rank customers. Based on these scores, customers were assigned to one of three strategic tiers:
*   Champions: Recent, frequent, and high-spending customers.
*   Loyal Customers: Regular shoppers with consistent engagement.
*   At Risk: Former high-value customers who haven't purchased in a significant period.

## 📊 Key Results
From a base of 4,338 unique customers:

*   Champions (1,682): High ROI segment; targeted for loyalty rewards.
*   Loyal Customers (1,889): Growth segment; targeted for cross-selling.
*   At Risk (767): Churn segment; targeted for re-activation campaigns.

## 💡 Business Insights
*   High-Value Retention: The "Champions" segment represents the core revenue driver; personalized VIP programs are recommended here.
*   Churn Prevention: 767 customers identified as "At Risk" require immediate automated email triggers or discounts to prevent permanent loss.
*   Global Reach: While centered in the UK, the analysis identifies high-value customer clusters in international markets, providing a roadmap for expansion.

---
*Developed as part of a Data Analytics Portfolio for International Roles.*
