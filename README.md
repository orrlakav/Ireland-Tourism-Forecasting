# Ireland Tourism Forecasting

## Overview

This project analyses and forecasts domestic tourism trends in Ireland using a combination of data analytics, statistical analysis, and machine learning techniques.

The objective was to explore patterns in domestic travel behaviour (trips, expenditure, and length of stay) and build predictive models to estimate future tourism trends. The project follows the CRISP-DM methodology, covering the full data analytics lifecycle from data collection to modelling and evaluation.

---

## Dataset

The analysis uses publicly available datasets from the Central Statistics Office (CSO), including:

* Domestic travel data (trips, nights, length of stay)
* Tourism expenditure data
* Consumer Price Index (CPI) data

The data spans from 2000 to 2024 and includes quarterly observations.

---

## Key Steps

### 1. Data Preparation & Cleaning

* Merged multiple datasets with different formats and time ranges
* Handled missing values and inconsistencies
* Converted quarterly data into datetime format
* Created new features (e.g. lag variables for time series modelling)

### 2. Exploratory Data Analysis (EDA)

* Identified trends in domestic tourism over time
* Analysed seasonal patterns across quarters
* Investigated relationships between:

  * expenditure
  * number of trips
  * length of stay
* Visualised data using line plots, scatter plots, and bar charts

### 3. Statistical Analysis

* Applied Binomial, Poisson, and Normal distributions
* Evaluated suitability of statistical models for the dataset
* Used hypothesis testing and distribution analysis to assess data characteristics

### 4. Machine Learning & Time Series Modelling

* Implemented Linear Regression models for prediction
* Applied feature scaling and lag variables to improve performance
* Used STL (Seasonal-Trend decomposition) to analyse time series components
* Built forecasting models using ARIMA

### 5. Evaluation & Insights

* Evaluated models using R-squared and residual analysis
* Identified limitations of traditional statistical models for time-series data
* Observed impact of external factors (e.g. COVID-19, inflation) on tourism trends

---

## Key Insights

* Domestic tourism trends show strong seasonal patterns
* COVID-19 significantly disrupted travel behaviour
* Expenditure has increased over time, partly influenced by inflation
* Time series models (STL + ARIMA) provided more meaningful forecasts than basic statistical approaches

---

## Tools & Technologies

* Python (Pandas, NumPy, Scikit-learn, Statsmodels)
* Data visualisation (Matplotlib, Seaborn)
* Jupyter Notebook

---

## Limitations & Future Improvements

* Hyperparameter tuning could be improved using systematic approaches (e.g. GridSearch)
* Additional machine learning models could be explored and compared
* Further feature engineering could improve predictive performance
* Incorporating more external variables may improve forecasting accuracy

---

## Project Structure

* `CA_1.ipynb` – Main analysis and modelling notebook
* `Write up.docx` – Full report with detailed explanations
* `data/` – Source datasets (if included)

---

## Author

Orla Kavanagh
MSc Data Analytics

---
