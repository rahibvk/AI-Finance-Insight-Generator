# AI Sales Forecast & Insight Generator

An end-to-end sales analytics and forecasting project built using the *Store Sales - Time Series Forecasting* dataset from Kaggle. This project combines *SQL, Python, pandas, and machine learning* to analyze grocery sales, generate KPI trends, and produce automated business insights.

## Project Overview

This project uses historical grocery store sales data to:

- validate and organize raw retail datasets
- create reusable SQL analytics views
- calculate monthly KPI trends
- engineer time-series forecasting features
- train a baseline sales forecasting model
- generate automated insight summaries from KPI outputs

The goal is to simulate a real-world analytics workflow where raw operational data is transformed into business-ready metrics and predictive insights.

## Dataset

*Kaggle Competition:* Store Sales - Time Series Forecasting

The dataset includes:

- train.csv — historical sales data
- test.csv — future periods for prediction
- transactions.csv — daily store transaction counts
- stores.csv — store metadata
- oil.csv — daily oil prices
- holidays_events.csv — holiday and event information
- sample_submission.csv — example Kaggle submission format

## Tech Stack

### SQL / PostgreSQL
Used to:
- validate imported tables
- clean holiday data
- build joined analytics views
- calculate monthly, store-level, and family-level KPIs
- generate business insight queries

### Python
Used to:
- load raw CSV data
- build a model-ready dataset
- preprocess missing values
- engineer lag-based time-series features
- train a baseline forecasting model
- generate automated insight summaries

### Pandas
Used for:
- data cleaning
- joins and transformations
- feature preparation
- KPI calculation
- output generation

### Scikit-learn
Used to:
- train the baseline forecasting model
- evaluate predictions using RMSLE

## Project Structure

```text
AI Finance Insight Generator/
├── data/
│   ├── holidays_events.csv
│   ├── oil.csv
│   ├── sample_submission.csv
│   ├── stores.csv
│   ├── test.csv
│   ├── train.csv
│   └── transactions.csv
├── sql/
│   ├── 01_validate_raw_tables.sql
│   ├── 02_create_clean_holidays_view.sql
│   ├── 03_create_sales_base_view.sql
│   ├── 04_create_monthly_kpis.sql
│   ├── 05_create_store_family_kpis.sql
│   ├── 06_create_model_dataset.sql
│   └── 07_business_insight_queries.sql
├── src/
│   ├── load_data.py
│   ├── build_dataset.py
│   ├── kpi_analysis.py
│   ├── preprocess.py
│   ├── feature_engineering.py
│   ├── train_baseline_model.py
│   └── generate_insights.py
├── outputs/
├── notebooks/
├── requirements.txt
└── README.md
