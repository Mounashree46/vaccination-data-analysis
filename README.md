
# Vaccination Data Analysis and Visualization

## Overview

An end-to-end data analytics project analyzing global vaccination data
from the World Health Organization (WHO). The project covers data cleaning,
SQL database setup, exploratory data analysis, and interactive dashboards.

## Tools Used

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- MySQL
- Power BI Desktop
- Jupyter Notebook (VS Code)

## Project Structure

- `01_data_cleaning.ipynb` — Data cleaning for all 5 WHO datasets
- `02_eda.ipynb` — Exploratory data analysis answering 20+ business questions
- `03_load_to_mysql.ipynb` — Loading cleaned data into MySQL database
- `documentation.md` — Full project documentation and findings

## Dataset

5 WHO global vaccination datasets covering:

- Vaccination coverage by country, year, and antigen
- Disease incidence rates
- Reported disease cases
- Vaccine introduction timelines
- Vaccine schedule details

## Key Findings

- Higher vaccination coverage strongly correlates with lower disease incidence
- Clear dose drop-off pattern from 1st to subsequent doses
- Global MCV1 coverage at ~80% — still 15% below WHO 2030 target of 95%
- Significant regional disparities in vaccine introduction timelines

## Dashboard

Interactive Power BI dashboard showing:

- Global vaccination coverage map
- Coverage trend from 1980–2023
- Coverage vs disease incidence correlation
- Top diseases by reported cases

## Data Source

WHO Global Vaccination Data (Updated: 2023)
