# Credit Card Financial Dashboard

## Project Overview

This project presents a comprehensive **Credit Card Financial Dashboard** built using **PostgreSQL and Power BI**. It provides valuable insights into customer spending behavior, transaction trends, revenue generation, and credit card portfolio performance.

The project demonstrates an end-to-end analytics workflow, including database creation, data cleaning, SQL analysis, KPI calculation, and interactive Power BI dashboard development to support business decision-making.

## Tools Used

- PostgreSQL
- pgAdmin
- SQL
- Power BI

---

# Key Objectives

The primary goals of this project are:

- **Monitor Credit Card Performance**  
  Track revenue, transaction volume, transaction amount, customer count, and interest earned.

- **Analyze Customer Behavior**  
  Understand customer spending patterns across demographics, occupations, education levels, income groups, and geographical regions.

- **Evaluate Transaction Trends**  
  Analyze quarterly performance, weekly revenue changes, expenditure categories, and payment methods.

- **Provide Interactive Business Insights**  
  Develop Power BI dashboards enabling stakeholders to explore portfolio performance using filters and slicers.

---

# Dataset Features

## Customer Information

- Client Number
- Customer Age
- Gender
- Education
- Marital Status
- Income
- Income Group
- Job Category
- Dependents

## Credit Card Information

- Card Category
- Credit Limit
- Average Utilization Ratio

## Transaction Details

- Revenue
- Total Transaction Amount
- Total Transaction Volume
- Interest Earned
- Expenditure Type
- Transaction Mode (Chip, Swipe, Online)

## Time Information

- Week Number
- Quarter
- Year

## Other Fields

- State
- Customer Satisfaction Score (CSS)

---

# Dashboard Pages

# 1. Dashboard 1: Credit Card Transaction Report

![Transaction Report](images/Credit%20Card%20Transaction%20Report.png)

This dashboard provides a detailed analysis of credit card transactions and portfolio performance.

### Key KPIs

- Total Revenue
- Total Transaction Amount
- Total Transaction Volume
- Total Interest Earned

### Dashboard Highlights

- **Quarter-wise Revenue & Transaction Volume**
- **Revenue by Expenditure Category**
- **Revenue by Card Category**
- **Revenue by Transaction Mode (Chip, Swipe, Online)**
- **Weekly Revenue with Week-over-Week (WoW) Analysis**
- **Revenue Distribution by Income Group**
- **Card Category Performance Table**

---

# 2. Dashboard 2: Credit Card Customer Report

![Customer Report](images/Credit%20Card%20Customer%20Report.png)

This dashboard focuses on customer segmentation and demographic analysis.

### Dashboard Highlights

- **Revenue by Age Group**
- **Revenue by Gender**
- **Revenue by Occupation**
- **Revenue by Education Level**
- **Revenue by Number of Dependents**
- **Top Performing States**
- **Quarter-wise Revenue Trends**
- **Customer Satisfaction Score (CSS)**

---

# How to Run the Project

## SQL Queries

Open:

`Credit Card Financial SQL Queries.sql`

This file contains:

- Database creation scripts
- Data cleaning queries
- KPI calculations
- Business analysis queries

## Power BI Dashboard

Open:

`Credit Card Financial Dashboard.pbix`

Use slicers and filters to explore:

- Quarter
- Gender
- Card Category
- Income Group
- State
- Week Number

---

# Key Insights

- **$57M** total revenue generated.
- **$46M** total transaction amount processed.
- **667K** total credit card transactions.
- **$7.98M** interest earned from customers.
- **Blue Card** customers contributed approximately **$47M**, making it the highest-performing card category.
- **Swipe transactions** accounted for **63%** of total revenue, followed by Chip (**31%**) and Online (**6%**).
- **Bills** generated the highest spending among all expenditure categories.
- **Businessmen** contributed the highest customer revenue among occupation groups.
- Customers aged **60+** generated the highest revenue among all age groups.
- **Texas (TX)**, **New York (NY)**, and **California (CA)** were the top revenue-generating states.
- Weekly analysis enables tracking of revenue fluctuations through **Week-over-Week (WoW)** performance. :contentReference[oaicite:2]{index=2} :contentReference[oaicite:3]{index=3}

---

# Business Impact

This dashboard enables stakeholders to:

- Monitor overall credit card portfolio performance.
- Understand customer purchasing behavior.
- Identify high-value customer segments.
- Evaluate spending trends across demographic groups.
- Compare performance across card categories.
- Track transaction channel preferences.
- Support data-driven marketing and customer engagement strategies.

---

# Files Included

- `Credit Card Financial Dashboard.pbix`
- `Credit Card Financial SQL Queries.pdf`
- `README.md`

---

# Conclusion

This project demonstrates how **PostgreSQL and Power BI** can transform raw credit card transaction and customer data into meaningful business insights. Through interactive dashboards and comprehensive KPI reporting, the solution enables effective portfolio monitoring, customer segmentation, transaction analysis, and strategic decision-making for financial institutions.