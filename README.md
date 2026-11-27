# Customer Purchase Behaviour Analysis

## Project Overview
This project analyzes an online retail dataset to understand customer purchasing behaviour, sales trends, product performance, and country-wise revenue.

The goal is to extract meaningful business insights using Python and data analysis techniques.

## Objectives
- Understand and clean retail transaction data.
- Analyze monthly sales revenue.
- Identify top-selling products.
- Analyze customer purchasing patterns.
- Perform RFM (Recency, Frequency, Monetary) analysis.
- Segment customers based on purchasing behaviour.
- Analyze country-wise sales performance.

## Dataset
**Online Retail Dataset** – UCI Machine Learning Repository.

The dataset contains 541,909 transactions from an online retail business.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Excel

## Project Workflow
1. Data loading and understanding
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Monthly revenue analysis
5. Product performance analysis
6. Customer analysis
7. RFM analysis and customer segmentation
8. Country-wise sales analysis
9. Business analytics dashboard

## Data Cleaning
- Removed duplicate records.
- Excluded cancelled invoices.
- Removed transactions with negative quantities.
- Removed transactions with zero or negative unit prices.
- Retained records with missing CustomerID for overall sales analysis.

**Original records:** 541,909  
**Cleaned records:** 524,878  
**Records removed:** 17,031

## Key Findings
- November 2011 recorded the highest monthly revenue.
- February 2011 recorded the lowest monthly revenue.
- The United Kingdom contributed the highest revenue.
- Customer segmentation was performed using RFM analysis.

## Dashboard

![Business Analytics Dashboard](visuals/business_analytics_dashboard.png)

## Project Structure
```text
Customer-Purchase-Behaviour-Analysis/
│
├── dataset/
│   ├── Online Retail.xlsx
│   ├── cleaned_online_retail.csv
│   ├── customer_rfm_analysis.csv
│   └── country_sales.csv
│
├── notebooks/
│   └── 01_data_understanding.ipynb
│
├── visuals/
│   ├── monthly_sales.png
│   ├── top_10_products.png
│   ├── top_10_countries.png
│   └── business_analytics_dashboard.png
│
├── requirements.txt
└── README.md
```

## Conclusion
This project demonstrates practical data analytics skills, including data cleaning, exploratory data analysis, customer segmentation, and data visualization. It provides insights that can help businesses understand sales performance and customer behaviour.

## Author
**Sushma Yadav**

GitHub: [sushma-ds-code](https://github.com/sushma-ds-code