# Fremont Bridge Bicycle Traffic Analysis

## Project Overview
This project analyses bicycle crossing data collected from the Fremont Bridge bicycle counter in Seattle, Washington.

The analysis covers January 2023 to November 2026 and includes exploratory data analysis, data preprocessing, and daily bicycle traffic forecasting.

## Tasks

### Task 1: Exploratory Data Analysis (EDA)
- Analysed historical bicycle crossing data.
- Examined hourly, monthly, yearly and weekday/weekend traffic patterns.
- Identified and handled missing observations.
- Created visualisations to communicate key insights.

### Task 2: Daily Bicycle Crossing Forecasting
- Forecast daily bicycle crossings for 1–7 December 2026.
- Compared Holt-Winters Exponential Smoothing with a Seasonal Naive baseline.
- Evaluated performance using MAE, RMSE, WAPE and sMAPE.
- Selected Seasonal Naive based on its better validation performance.

## Repository Structure

- `Task1_EDA.ipynb` – Data preprocessing and exploratory analysis.
- `Fremont_Bridge_Task1_Insight_Report.md` – Task 1 insight report.
- `Fremont_Bridge_Task2_Technical_Report.pdf` – Task 2 forecasting report.
- `images/` – Visualisations generated during the analysis.

## Dataset
Source: [Seattle Open Data – Fremont Bridge Bicycle Counter](https://cos-data.seattle.gov/d/65db-xm6k)

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- Jupyter Notebook
