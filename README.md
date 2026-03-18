# 💰 Personal Finance Analysis

> End-to-end data analysis of 806 personal finance transactions — from raw CSV to a polished business report.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7+-11557C?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-2ECC71?style=flat)

---

## 📌 Project Overview

This project performs a full exploratory data analysis (EDA) on a real-world personal finance dataset spanning **21 months** (January 2018 – September 2019). It covers the complete data analyst workflow:

- Data loading and inspection
- Cleaning, transformation, and feature engineering
- KPI calculation and exploratory analysis
- Data visualisation (5 charts)
- Business insight generation
- Professional report delivery

**Dataset:** [Personal Finance Dataset — Kaggle](https://www.kaggle.com/datasets/bukolafatunde/personal-finance)

---

## 🔍 Key Findings

| KPI | Value |
|-----|-------|
| 📅 Analysis period | Jan 2018 – Sep 2019 (21 months) |
| 🔢 Total transactions | 806 |
| 💵 Total income | $124,269.76 |
| 💸 Total expenses | $63,042.42 |
| 💰 Total net savings | $61,227.34 |
| 📈 Avg savings rate | **44.9%** *(benchmark: 20%)* |
| 🏠 Largest expense category | Housing — 69.6% of total spend |
| 📆 Best savings month | March 2019 (+$5,649) |
| 📉 Worst savings month | June 2019 (−$6,398) |

### 💡 Biggest Insight

A **recurring Q2 spending spike** (2× normal monthly spend) occurred in both May 2018 and June 2019, wiping out 2+ months of savings each time. Without a dedicated sinking fund, this pattern repeats indefinitely — the kind of structural risk that only surfaces when you actually look at the data.

---

## 📊 Visualisations

### Monthly Income vs Expenses vs Net Savings
![Monthly Overview](charts/01_monthly_overview.png)

### Monthly Savings Rate
![Savings Rate](charts/02_savings_rate.png)

### Spending by Broad Category
![Category Pie](charts/03_category_pie.png)

### Quarterly Expenses (Q2 Anomaly)
![Quarterly](charts/04_quarterly.png)

### Top 10 Spending Subcategories
![Top 10](charts/05_top10_categories.png)

---

## 🗂️ Repository Structure
