# Online Retail II Data Analysis

## Overview

This project presents an exploratory data analysis (EDA) of the **Online Retail II** dataset using Python.

The objective was to clean and transform transactional data, answer key business questions, create visualizations, and provide business insights based on sales data from a UK-based online retailer.

---

## Dataset

The project uses the **Online Retail II** dataset containing transactional records from a UK online gift retailer between **2009 and 2011**.

The dataset includes:

- Invoice numbers
- Product codes
- Product descriptions
- Quantities
- Transaction dates
- Unit prices
- Customer IDs
- Countries

---

## Technologies

- Python
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Project Workflow

### 1. Data Exploration

- Loaded and explored the dataset
- Examined data types
- Investigated missing values
- Identified potential data quality issues

### 2. Data Cleaning

- Renamed columns
- Converted data types
- Removed duplicate records
- Cleaned text fields
- Created the **Revenue** column
- Classified transactions into:
  - Sold
  - Cancelled
  - InventoryAdjustment

### 3. Business Analysis

The project answers several business questions, including:

- Monthly revenue trends
- Top-performing products
- Top countries by revenue
- Average order value by country
- Revenue lost due to cancelled orders
- Customer purchasing patterns by month and weekday

### 4. Data Visualization

The notebook includes visualizations for:

- Monthly revenue trend
- Top countries by revenue
- Revenue by weekday
- Top-selling products
- Order status distribution

---

## Sample Visualizations

### Monthly Revenue Trend

![Monthly Revenue](images/monthly_revenue.png)

---

### Top 10 Countries by Revenue

![Top Countries](images/top_countries.png)

---

### Top 10 Products by Quantity Sold

![Top Products](images/top_products.png)

## Key Findings

- A relatively small number of products generate a large share of total revenue.
- Customer demand shows clear seasonal patterns.
- Revenue is concentrated in several major international markets.
- Most transactions are completed successfully, although cancelled orders deserve further investigation.

---

## Skills Demonstrated

- Data Cleaning
- Data Transformation
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Business Analytics
- Data Visualization
- Working with real-world transactional data

---

## Repository Structure

```
online-retail-analysis/
│
├── README.md
├── online_retail.ipynb
└── images/
```

---

## Author

**Assem Makhatova**

Aspiring Data Analyst
