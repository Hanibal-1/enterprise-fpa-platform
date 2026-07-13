# Enterprise FP&A Platform

An enterprise-style Financial Planning & Analysis (FP&A) platform built with **Python**, **SQLite**, **SQL**, and **Power BI**.

The project demonstrates how to design and implement a complete finance analytics solution, including synthetic ERP data generation, ETL pipelines, a dimensional data warehouse, analytical SQL views, and executive dashboards.

---

# Project Overview

This project simulates an enterprise FP&A environment where financial data is generated, transformed, stored in a star-schema warehouse, and visualized through interactive Power BI dashboards.

The solution automates the complete data pipeline from raw ERP-like files to business-ready reporting.

---

# Key Features

* Automated ETL pipeline in Python
* Synthetic ERP financial data generation
* Enterprise star-schema data warehouse
* SQLite analytical database
* Financial SQL views
* Executive Power BI dashboards
* Budget vs Actual analysis
* Profit & Loss reporting
* Cost center analysis
* Department profitability
* Company performance reporting
* Daily ETL logging
* Modular project architecture

---

# Technology Stack

| Category        | Technology |
| --------------- | ---------- |
| Language        | Python     |
| Database        | SQLite     |
| Data Processing | Pandas     |
| SQL             | SQLite SQL |
| BI              | Power BI   |
| Version Control | Git        |
| Repository      | GitHub     |

---

# Project Architecture

```
Raw ERP Data
        │
        ▼
Python ETL Pipeline
        │
        ▼
Validation
        │
        ▼
Transformation
        │
        ▼
SQLite Data Warehouse
        │
        ▼
SQL Views
        │
        ▼
Power BI Dashboards
```

---

# Project Structure

```
enterprise-fpa-platform/

│
├── app/
│
├── assets/
│
├── config/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── reference/
│
├── etl/
│   ├── logging/
│   ├── load/
│   └── transform/
│
├── logs/
│
├── powerbi/
│
├── scripts/
│
├── sql/
│
├── warehouse/
│
├── run.py
├── requirements.txt
└── README.md
```

---

# Data Warehouse

The warehouse follows a dimensional star schema.

### Dimension Tables

* dim_date
* dim_company
* dim_department
* dim_cost_center
* dim_account
* dim_currency

### Fact Tables

* fact_actuals
* fact_budget
* fact_forecast

---

# ETL Pipeline

The pipeline automatically performs the following steps:

1. Generate reference data
2. Generate exchange rates
3. Generate ERP Actuals
4. Generate Budgets
5. Generate Forecasts
6. Create SQLite warehouse
7. Load dimension tables
8. Load fact tables
9. Create analytical SQL views
10. Produce ETL logs

---

# Power BI Dashboard

The dashboard contains five executive reporting pages.

### Executive Overview

* Revenue
* Expenses
* Profit
* Budget
* KPIs
* Monthly Trends

### Budget vs Actual

* Budget Variance
* Variance %
* Company Comparison
* Department Comparison

### Profit & Loss

* Revenue
* Expenses
* Profit
* Profit Margin
* Monthly P&L

### Cost Analysis

* Department Costs
* Cost Centers
* Operating Expenses
* Expense Trends

### Management Summary

* Executive KPIs
* Company Ranking
* Department Ranking
* Financial Scorecards

---

# Sample Dashboard

## Executive Overview

![Executive Overview](assets/executive_overview.png)

## Budget vs Actual

![Budget vs Actual](assets/budget_vs_actual.png)

## Profit & Loss

![Profit & Loss](assets/profit_loss.png)

## Cost Analysis

![Cost Analysis](assets/cost_analysis.png)

## Management Summary

![Management Summary](assets/management_summary.png)

---

# Running the Project

Clone the repository.

```bash
git clone https://github.com/yourusername/enterprise-fpa-platform.git
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Execute the complete ETL pipeline.

```bash
python run.py
```

---

# Output

The pipeline generates:

* ERP financial data
* Reference datasets
* SQLite warehouse
* Analytical SQL views
* ETL log files
* Power BI reporting dataset

---

# Future Improvements

* Incremental ETL processing
* Slowly Changing Dimensions (SCD Type 2)
* Data quality validation framework
* Automated testing
* REST API with FastAPI
* Docker deployment
* CI/CD with GitHub Actions
* Cloud deployment on Azure

---

# Author

**Houcine Ben Romdhane**

Data Analyst | Business Intelligence | FP&A Analytics | SQL | Python | Power BI
