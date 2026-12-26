# interncircle.project1
# Titanic Dataset — Exploratory Data Analysis (EDA)

**Program:** InternCircle — Data Science & AI  
**Project:** 01 — Exploratory Data Analysis & Data Cleaning  
**Tools:** Python, Pandas, NumPy

## Overview
This project performs a structured exploratory data analysis on the Titanic passenger dataset. It focuses on core Pandas workflows: inspecting schema and distributions, cleaning missing and duplicate records, engineering basic features, and summarizing survival patterns across passenger demographics.

## Files Included
- `interncircle_project1.ipynb`): End-to-end data loading, cleaning, aggregation, and export script.
- `titanic_cleaned.csv`: Cleaned dataset prepared for downstream visualization (Project 02).

## Methodology
1. **Data Inspection:** Reviewed dataset shape, data types, and summary statistics using `head()`, `info()`, and `describe()` across both numeric and categorical features.
2. **Data Cleaning:**
   - Removed duplicate records with `drop_duplicates()`.
   - Imputed missing `age` values using the **median grouped by `(pclass, sex)`** to preserve subgroup distributions rather than flattening them with a global mean.
   - Filled missing `embarked` entries with the mode.
   - Dropped high-missingness columns (`deck`/`cabin`) that offer limited signal without heavy assumptions.
3. **Feature Engineering:** Created `family_size` (`sibsp + parch + 1`) and `is_alone` to evaluate how traveling companions affected survival.
4. **Aggregation & Grouping:** Used `groupby().agg()` and `pivot_table()` to compare survival rates, average ages, and fares across `sex` and `pclass`.

## Key Findings
- **Strong Gender Disparity:** Female passengers survived at a substantially higher rate than male passengers across every ticket class.
- **Socioeconomic Impact (`pclass`):** First-class passengers experienced the highest survival rate and paid the highest median fares, while third-class passengers had the lowest survival rate.
- **Compound Effect:** The pivot table analysis shows survival odds drop sharply for men in second and third class compared to women in first and second class.
- **Data Quality Takeaway:** Targeted imputation retained nearly all usable passenger rows for downstream modeling and visualization without introducing global-average bias.

## How to Run
```bash
pip install pandas numpy
python eda_titanic.py
