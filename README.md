Superstore Full EDA Analysis

Project Overview

This project focuses on cleaning, exploring, and analyzing Superstore sales data using Python, Pandas, NumPy, and data visualization libraries.

The objective is to understand sales patterns, identify trends, calculate business metrics, and extract meaningful insights through Exploratory Data Analysis (EDA).

Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

Project Structure

superstore-full-eda-analysis/
│
├── data/
│
├── clean_data.csv
├── cleaned_superstore_final.csv
│
├── data_cleaning_pipeline.ipynb
├── full_eda_analysis.ipynb
├── numpy_time_series_analysis.ipynb
│
├── requirements.txt
└── README.md

Project Tasks

1. Data Cleaning

Dataset inspection

Missing value analysis

Duplicate detection

Data type handling

Data preparation

2. Exploratory Data Analysis (EDA)

Sales analysis

Revenue analysis

Trend identification

Business insights

Data exploration

3. NumPy Time Series Analysis

Performed time-series calculations using NumPy.

Tasks completed:

Month-over-Month (MoM) revenue growth calculation using np.diff.

Four-week moving average calculation.

Identification of maximum and minimum revenue months.

Appending computed features to the cleaned dataset.

New calculated columns:

Column

Description

mom_growth_pct

Monthly revenue growth percentage

moving_avg_4week

Four-week moving average revenue

Final Deliverables

cleaned_monthly_revenue.csv

cleaned_weekly_revenue.csv

cleaned_superstore_final.csv

Jupyter notebooks containing analysis and calculations.

Key Learning Outcomes

Data cleaning using Pandas.

Numerical computations using NumPy.

Time-series analysis.

Revenue growth calculations.

Moving average analysis.

Data-driven business insights.
