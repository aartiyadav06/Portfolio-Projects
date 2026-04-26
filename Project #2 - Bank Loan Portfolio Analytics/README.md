# Bank Loan Portfolio Analytics

## Project Overview
This project delivers a comprehensive **Bank Loan Report** built using **PostgreSQL, SQL, and Power BI**. It provides critical insights into the performance of a bank’s loan portfolio by tracking key lending metrics, assessing portfolio health, and identifying trends for data-driven decision-making.

The project demonstrates an end-to-end analytics workflow: database setup, data import, SQL analysis, and dashboard development.

## Tools Used
- PostgreSQL
- pgAdmin
- SQL
- Power BI
- Excel

---

# Key Objectives

The main goals of the project are:

- **Monitor Lending Performance**  
  Track total loan applications, funded amounts, and total repayments received.

- **Distinguish Between Good and Bad Loans**  
  Classify loans based on status (*Fully Paid, Current, Charged Off*) and evaluate portfolio quality.

- **Provide Insights via Dashboards**  
  Build interactive Power BI dashboards to visualize trends, regional performance, loan term analysis, and borrower behavior.

---

# Dataset Features

## ID Fields
- `id`
- `member_id`

## Loan Information
- `loan_status`
- `loan_amount`
- `int_rate`
- `installment`
- `term`

## Borrower Information
- `emp_length`
- `emp_title`
- `home_ownership`
- `annual_income`
- `dti`
- `total_acc`

## Date Fields
- `issue_date`
- `last_credit_pull_date`
- `last_payment_date`
- `next_payment_date`

## Other Fields
- `address_state`
- `application_type`
- `grade`
- `sub_grade`
- `verification_status`
- `purpose`
- `total_payment`

---

# Dashboard Pages

# 1. Dashboard 1: Summary

![Summary](images/Summary.png)

This dashboard provides an overview of key KPIs:

- Total Loan Applications  
- Month-to-Date (MTD) Loan Applications  
- Total Funded Amount  
- MTD Funded Amount  
- Total Amount Received  
- Average Interest Rate  
- Average Debt-to-Income Ratio (DTI)  

### Good Loan vs Bad Loan KPIs
- Good Loan Applications & Funded Amounts (*Fully Paid + Current*)
- Bad Loan Applications & Funded Amounts (*Charged Off*)

---

# 2. Dashboard 2: Overview

![Overview](images/Overview.png)

This dashboard includes visual representations of portfolio performance:

- **Monthly Trends (Line Chart)**  
  Applications, funded amount, and repayments over time.

- **Regional Analysis (Map)**  
  State-wise loan activity.

- **Loan Term Analysis (Donut Chart)**  
  Distribution by loan terms (36 months, 60 months).

- **Employment Length Analysis (Bar Chart)**  
  Lending metrics by borrower employment history.

- **Loan Purpose Analysis (Bar Chart)**  
  Loan demand by purpose (debt consolidation, refinancing, etc.).

- **Home Ownership Analysis (Tree Map)**  
  Lending metrics by ownership type.

---

# 3. Dashboard 3: Details

![Details](images/Details.png)

A detailed dashboard offering a deeper view of:

- Loan performance
- Borrower profiles
- Financial metrics
- Risk indicators
- Drill-down analysis with filters

---

# How to Run the Project

## SQL Queries
Open:

[SQL Query Bank Loan Report.pdf](./SQL%20Query%20Bank%20Loan%20Report.pdf)

This file contains:
- SQL commands used for analysis
- Query outputs
- KPI logic
- Explanations

## Power BI Dashboard
Open:

[Bank Loan Analysis.pbix](./Bank%20Loan%20Analysis%20Queries.pbix)

Use filters and slicers to explore:
- State
- Loan Term
- Loan Status
- Purpose
- Borrower Segments

---

# Key Insights

- **38,576** total loan applications received.  
- **4,314** applications processed in December 2021.  
- **$435.76M** total funded amount disbursed.  
- **$53.98M** funded in December 2021.  
- **$473.07M** total amount received from borrowers.  
- **$58.07M** received in December 2021.  
- **12.05%** average interest rate.  
- **12.36%** MTD average interest rate.  
- **13.33%** average DTI.  
- **13.67%** MTD average DTI.  
- **86% Good Loans** (33,243 applications).  
- **13.82% Bad Loans** (5,333 applications).  

---

# Business Impact

This report helps stakeholders:

- Monitor loan portfolio performance
- Measure funding vs repayment efficiency
- Detect risk through charged-off loans
- Understand customer borrowing behavior
- Optimize lending strategy using trends and segmentation

---

# Files Included

- `SQL Query Bank Loan Report.pdf`
- `Bank Loan Analysis.pbix`
- `README.md`

---

# Conclusion

This project showcases how **PostgreSQL + SQL + Power BI** can transform raw banking data into actionable business insights through interactive dashboards and performance reporting.
