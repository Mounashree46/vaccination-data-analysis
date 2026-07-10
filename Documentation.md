# Vaccination Data Analysis and Visualization

## Project Documentation

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tools and Technologies](#2-tools-and-technologies)
3. [Project Structure](#3-project-structure)
4. [Dataset Description](#4-dataset-description)
5. [Data Cleaning Summary](#5-data-cleaning-summary)
6. [Database Setup](#6-database-setup)
7. [Exploratory Data Analysis — Key Findings](#7-exploratory-data-analysis--key-findings)
8. [Power BI Dashboard](#8-power-bi-dashboard)
9. [Business Questions Answered](#9-business-questions-answered)
10. [Dataset Limitations](#10-dataset-limitations)
11. [Conclusion](#11-conclusion)

---

## 1. Project Overview

This project performs an end-to-end data analysis on global vaccination data
sourced from the World Health Organization (WHO). The goal is to understand
trends in vaccination coverage, disease incidence, and the effectiveness of
vaccination programs across countries and regions.

**Problem Statement:**
Analyze global vaccination data to understand trends in vaccination coverage,
disease incidence, and effectiveness. Data is cleaned and stored in a SQL
database. Power BI is used to create interactive dashboards that provide
insights on vaccination strategies and their impact on disease control.

**Key Objectives:**

- Clean and prepare 5 real-world WHO vaccination datasets
- Store cleaned data in a structured MySQL database
- Perform exploratory data analysis to answer business questions
- Build an interactive Power BI dashboard for visual insights

---

## 2. Tools and Technologies

| Tool                       | Purpose                                      |
| -------------------------- | -------------------------------------------- |
| Python (Pandas, NumPy)     | Data cleaning and EDA                        |
| Matplotlib & Seaborn       | Data visualization in EDA                    |
| Jupyter Notebook (VS Code) | Interactive coding environment               |
| MySQL                      | Relational database for storing cleaned data |
| MySQL Workbench            | Database management and query execution      |
| Power BI Desktop           | Interactive dashboard and visualization      |

---

## 3. Project Structure

```
vaccination_project/
│
├── data/
│   ├── coverage-data.xlsx                  (raw)
│   ├── incidence-rate-data.xlsx            (raw)
│   ├── reported-cases-data.xlsx            (raw)
│   ├── vaccine-introduction-data.xlsx      (raw)
│   ├── vaccine-schedule-data.xlsx          (raw)
│   ├── coverage_data_cleaned.csv           (cleaned)
│   ├── incidence_rate_cleaned.csv          (cleaned)
│   ├── reported_cases_cleaned.csv          (cleaned)
│   ├── vaccine_introduction_cleaned.csv    (cleaned)
│   └── vaccine_schedule_cleaned.csv        (cleaned)
│
├── 01_data_cleaning.ipynb                  (data cleaning notebook)
├── 02_eda.ipynb                            (exploratory data analysis notebook)
├── 03_load_to_mysql.ipynb                  (MySQL loading notebook)
└── documentation.md                        (this file)
```

---

## 4. Dataset Description

All datasets are sourced from WHO Global Vaccination Data.

### Table 1: Coverage Data

Tracks vaccination coverage percentages across countries, years, antigens,
and coverage categories.

| Column                        | Description                                    |
| ----------------------------- | ---------------------------------------------- |
| GROUP                         | Categorization (countries, regions, global)    |
| CODE                          | ISO Alpha-3 country code                       |
| NAME                          | Country name                                   |
| YEAR                          | Year of record                                 |
| ANTIGEN                       | Vaccine code                                   |
| ANTIGEN_DESCRIPTION           | Full vaccine name                              |
| COVERAGE_CATEGORY             | Type of coverage (ADMIN, OFFICIAL, WUENIC)     |
| COVERAGE_CATEGORY_DESCRIPTION | Description of coverage category               |
| TARGET_NUMBER                 | Number of individuals targeted for vaccination |
| DOSES                         | Number of doses administered                   |
| COVERAGE                      | Percentage of target population vaccinated     |

**Raw Size:** 399,859 rows × 11 columns

---

### Table 2: Incidence Rate Data

Tracks disease incidence rates per population unit across countries and years.

| Column              | Description                           |
| ------------------- | ------------------------------------- |
| GROUP               | Categorization                        |
| CODE                | ISO Alpha-3 country code              |
| NAME                | Country name                          |
| YEAR                | Year of record                        |
| DISEASE             | Disease code                          |
| DISEASE_DESCRIPTION | Full disease name                     |
| DENOMINATOR         | Population basis for rate calculation |
| INCIDENCE_RATE      | Cases per specified population unit   |

**Raw Size:** 84,946 rows × 8 columns

---

### Table 3: Reported Cases Data

Tracks the number of reported disease cases per country and year.

| Column              | Description              |
| ------------------- | ------------------------ |
| GROUP               | Categorization           |
| CODE                | ISO Alpha-3 country code |
| NAME                | Country name             |
| YEAR                | Year of record           |
| DISEASE             | Disease code             |
| DISEASE_DESCRIPTION | Full disease name        |
| CASES               | Number of reported cases |

**Raw Size:** 84,870 rows × 7 columns

---

### Table 4: Vaccine Introduction Data

Tracks whether specific vaccines have been introduced into each country's
national immunization program.

| Column      | Description                     |
| ----------- | ------------------------------- |
| ISO_3_CODE  | ISO Alpha-3 country code        |
| COUNTRYNAME | Country name                    |
| WHO_REGION  | WHO region classification       |
| YEAR        | Year of record                  |
| DESCRIPTION | Vaccine name                    |
| INTRO       | Introduction status (Yes/No/ND) |

**Raw Size:** varies × 6 columns

---

### Table 5: Vaccine Schedule Data

Tracks vaccination schedule details including dose rounds, target populations,
and age of administration across countries.

| Column                | Description                       |
| --------------------- | --------------------------------- |
| ISO_3_CODE            | ISO Alpha-3 country code          |
| COUNTRYNAME           | Country name                      |
| WHO_REGION            | WHO region classification         |
| YEAR                  | Year of record                    |
| VACCINECODE           | Vaccine code                      |
| VACCINE_DESCRIPTION   | Full vaccine name                 |
| SCHEDULEROUNDS        | Dose round in schedule            |
| TARGETPOP             | Target population code            |
| TARGETPOP_DESCRIPTION | Target population description     |
| GEOAREA               | Geographic area of administration |
| AGEADMINISTERED       | Age of administration             |
| SOURCECOMMENT         | Additional context                |

**Raw Size:** 8,053 rows × 12 columns

---

## 5. Data Cleaning Summary

All cleaning was performed in `01_data_cleaning.ipynb` using Python (Pandas).

### Common Steps Applied to All 5 Tables:

1. **Removed metadata footer row** — each file contained a stray timestamp
   row at the bottom ("Created: 2025-02-01 16:00 UTC") that was not real data
2. **Fixed YEAR data type** — converted from float (2023.0) to integer (2023)
3. **Checked for duplicate rows** — no duplicates found in any table
4. **Left number columns as NULL where missing** — TARGET_NUMBER, DOSES,
   COVERAGE, INCIDENCE_RATE, CASES were left as NULL intentionally.
   Missing numbers mean "not recorded", not zero — filling with 0 would
   create misleading results in analysis

### Table-Specific Cleaning:

| Table                | Specific Actions                                                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Coverage Data        | Filled missing NAME with 'Unknown'; flagged COVERAGE > 100% as 'Above 100%'; set 2 impossible TARGET_NUMBER values (trillions) to NULL |
| Incidence Rate       | No additional cleaning needed beyond common steps                                                                                      |
| Reported Cases       | No additional cleaning needed beyond common steps                                                                                      |
| Vaccine Introduction | No additional cleaning needed beyond common steps                                                                                      |
| Vaccine Schedule     | Filled missing TARGETPOP, GEOAREA, AGEADMINISTERED, SOURCECOMMENT with 'Unknown'                                                       |

### Cleaned Dataset Summary:

| Table                | Raw Rows | Cleaned Rows | Rows Removed |
| -------------------- | -------- | ------------ | ------------ |
| Coverage Data        | 399,859  | 399,858      | 1 (footer)   |
| Incidence Rate       | 84,946   | 84,945       | 1 (footer)   |
| Reported Cases       | 84,870   | 84,869       | 1 (footer)   |
| Vaccine Introduction | varies   | varies       | 1 (footer)   |
| Vaccine Schedule     | 8,053    | 8,052        | 1 (footer)   |

---

## 6. Database Setup

All cleaned data was loaded into a MySQL database called `vaccination_project`.

### Database: `vaccination_project`

### Tables Created:

```sql
-- Table 1
CREATE TABLE coverage_data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    `group` VARCHAR(50),
    code VARCHAR(50),
    name VARCHAR(100),
    year INT,
    antigen VARCHAR(50),
    antigen_description VARCHAR(255),
    coverage_category VARCHAR(50),
    coverage_category_description VARCHAR(100),
    target_number FLOAT,
    doses FLOAT,
    coverage FLOAT,
    coverage_flag VARCHAR(50)
);

-- Table 2
CREATE TABLE incidence_rate (
    id INT AUTO_INCREMENT PRIMARY KEY,
    `group` VARCHAR(50),
    code VARCHAR(50),
    name VARCHAR(100),
    year INT,
    disease VARCHAR(50),
    disease_description VARCHAR(255),
    denominator VARCHAR(100),
    incidence_rate FLOAT
);

-- Table 3
CREATE TABLE reported_cases (
    id INT AUTO_INCREMENT PRIMARY KEY,
    `group` VARCHAR(50),
    code VARCHAR(50),
    name VARCHAR(100),
    year INT,
    disease VARCHAR(50),
    disease_description VARCHAR(255),
    cases FLOAT
);

-- Table 4
CREATE TABLE vaccine_introduction (
    id INT AUTO_INCREMENT PRIMARY KEY,
    iso_3_code VARCHAR(50),
    country_name VARCHAR(100),
    who_region VARCHAR(50),
    year INT,
    description VARCHAR(255),
    intro VARCHAR(50)
);

-- Table 5
CREATE TABLE vaccine_schedule (
    id INT AUTO_INCREMENT PRIMARY KEY,
    iso_3_code VARCHAR(50),
    country_name VARCHAR(100),
    who_region VARCHAR(50),
    year INT,
    vaccine_code VARCHAR(50),
    vaccine_description VARCHAR(255),
    schedule_rounds VARCHAR(100),
    target_pop VARCHAR(50),
    target_pop_description VARCHAR(255),
    geo_area VARCHAR(50),
    age_administered VARCHAR(100),
    source_comment VARCHAR(500)
);
```

### Row Counts Loaded:

| Table                | Rows Loaded |
| -------------------- | ----------- |
| coverage_data        | 399,858     |
| incidence_rate       | 84,945      |
| reported_cases       | 84,869      |
| vaccine_introduction | 138,320     |
| vaccine_schedule     | 8,052       |

### Loading Method:

Data was loaded using Python's `mysql-connector-python` library with
bulk insert (`executemany`) for performance. NaN values were converted
to `None` (MySQL NULL) before insertion.

---

## 7. Exploratory Data Analysis — Key Findings

All EDA was performed in `02_eda.ipynb`.

### Finding 1: Vaccination Coverage vs Disease Incidence

- **Correlation coefficient: -0.15 to -0.25** (negative correlation)
- Higher vaccination coverage strongly correlates with lower disease incidence
- Countries with >80% coverage consistently show lower incidence rates

### Finding 2: Dose Drop-off Rate

- Clear pattern of decreasing coverage from 1st to subsequent doses
- DTPCV1 (1st dose) consistently shows higher coverage than DTPCV3 (3rd dose)
- Completing full vaccine schedules remains a key public health challenge

### Finding 3: Gender Disparities (HPV)

- Female HPV coverage (HPV_FEM) is consistently higher than male (HPV_MALE)
- Reflects historical targeting of HPV vaccination programs toward females
- Male HPV programs were introduced significantly later in most countries

### Finding 4: Regional Disparities in Vaccine Introduction

- Significant differences in average year of vaccine introduction across WHO regions
- Some regions introduced vaccines years or decades later than others
- This reflects disparities in healthcare infrastructure and resource availability

### Finding 5: Measles Progress Toward WHO 95% Target

- Global MCV1 coverage has improved significantly from ~45% in 1980 to ~80% in 2023
- Still below the WHO 95% target for 2030
- Gap of approximately 15% needs to be closed in the next 7 years

### Finding 6: Most Significant Disease Reductions

- Measles, Polio, and Pertussis show the most significant reductions in reported cases
- These reductions closely follow the introduction and scale-up of vaccines
- Confirms the direct impact of vaccination programs on disease control

---

## 8. Power BI Dashboard

An interactive dashboard was built in Power BI Desktop connected
directly to the MySQL `vaccination_project` database.

### Dashboard Title: Global Vaccination Analysis Dashboard

### KPI Cards:

| KPI                  | Value   |
| -------------------- | ------- |
| Global Avg Coverage  | 78.03%  |
| Total Reported Cases | 292.81M |
| Countries Tracked    | 243     |
| 2023 Avg Coverage    | 80.04%  |

### Visualizations:

| Visual       | Description                                        |
| ------------ | -------------------------------------------------- |
| World Map    | Bubble map showing vaccination coverage by country |
| Line Chart   | Global vaccination coverage trend from 1980–2023   |
| Scatter Plot | Correlation between coverage and disease incidence |
| Bar Chart    | Top diseases by total reported cases               |

### Interactive Filters (Slicers):

- Year Range Slicer (1980–2023)
- WHO Region Dropdown Slicer

### Key Insight from Dashboard:

The scatter plot clearly shows a downward trend line — confirming that
higher vaccination coverage correlates with lower disease incidence rates
across all countries and years.

---

## 9. Business Questions Answered

### Easy Level:

| Question                                                    | Answer                                                                     | Visual       |
| ----------------------------------------------------------- | -------------------------------------------------------------------------- | ------------ |
| How do vaccination rates correlate with disease incidence?  | Negative correlation — higher coverage = lower incidence                   | Scatter plot |
| What is the drop-off rate between 1st and subsequent doses? | Clear downward trend from dose 1 to dose 3                                 | Bar chart    |
| Are vaccination rates different between genders?            | Female HPV coverage higher than male                                       | Bar chart    |
| Has booster dose uptake increased over time?                | Generally increasing trend since 1980                                      | Line chart   |
| Which regions have high incidence despite high coverage?    | Some countries show high incidence due to non-vaccine-preventable diseases | Bar chart    |

### Medium Level:

| Question                                                    | Answer                                                            | Visual               |
| ----------------------------------------------------------- | ----------------------------------------------------------------- | -------------------- |
| Correlation between vaccine introduction and disease cases? | Cases decline as more countries introduce vaccines                | Dual-axis line chart |
| Trend in disease cases before/after vaccination campaigns?  | ~significant reduction in measles cases after year 2000           | Line chart           |
| Which diseases showed most significant reduction?           | Measles, Polio, Pertussis                                         | Bar chart            |
| Target population coverage by vaccine?                      | BCG and POL3 near universal; HPV and newer vaccines lower         | Bar chart            |
| Vaccine introduction disparities across WHO regions?        | Significant gaps — some regions introduced vaccines decades later | Bar chart            |
| Coverage gaps for high-priority diseases?                   | Some countries below 50% for BCG and HEPB3                        | Box plot             |
| Are certain diseases more prevalent in specific areas?      | Yes — different diseases cluster in different geographic regions  | Bar charts           |

### Scenario Based:

| Scenario                                         | Finding                                                                    |
| ------------------------------------------------ | -------------------------------------------------------------------------- |
| S1: Low coverage regions for resource allocation | 20 countries identified with <50% average coverage                         |
| S2: Measles campaign effectiveness               | MCV1 coverage increase directly correlates with measles case decline       |
| S5: Polio incidence without coverage             | Countries with low POL3 coverage show significantly higher polio incidence |
| S6: WHO 95% measles target tracking              | Current global MCV1 at ~80% — gap of ~15% to WHO 2030 target               |

---

## 10. Dataset Limitations

The following questions could not be answered due to missing data:

| Question                              | Limitation                                       |
| ------------------------------------- | ------------------------------------------------ |
| Education level impact on vaccination | No education column in any table                 |
| Urban vs rural vaccination difference | No urban/rural column in any table               |
| Seasonal vaccination patterns         | Only yearly data available, no monthly breakdown |
| Population density vs coverage        | No population density data available             |
| Socioeconomic disparities             | No income or socioeconomic data available        |
| Vaccination strategy comparison       | No delivery method data (door-to-door vs clinic) |

These limitations are inherent to the WHO dataset and would require
additional data sources to address in future analysis.

---

## 11. Conclusion

This project successfully demonstrates an end-to-end data analytics workflow:

1. **Data Cleaning** — 5 real-world WHO datasets were cleaned using Python,
   handling missing values, data type issues, junk rows, and outliers
2. **Database Storage** — All cleaned data was loaded into a structured
   MySQL database with proper table design and primary keys
3. **Exploratory Data Analysis** — Business questions across easy, medium,
   and scenario levels were answered using Python visualizations
4. **Interactive Dashboard** — A professional Power BI dashboard was built
   allowing users to explore vaccination data interactively by year and region

**Key Takeaway:**
The data clearly shows that vaccination programs work — countries with higher
vaccination coverage consistently show lower disease incidence rates. Global
progress has been significant since 1980, but a gap still remains to reach
the WHO 95% coverage target by 2030, particularly for newer vaccines and
in certain geographic regions.

---

_Documentation prepared as part of Vaccination Data Analysis Project_
_Tools: Python | MySQL | Power BI_
_Data Source: WHO Global Vaccination Data (Updated: 2023)_
