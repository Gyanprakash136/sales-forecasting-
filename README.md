# Forecasting Case Study

This repository contains a professional time series forecasting analysis for national beverage sales using a transaction-level dataset consolidated from 43 US states.

## Overview

The core asset is `main.ipynb`, a Jupyter notebook that implements a complete forecasting pipeline from raw data ingestion through model evaluation and future sales projection.

The analysis is designed to:

- prepare and validate sales time series data
- identify seasonal and trend behavior
- engineer robust forecasting features
- compare classical and machine learning forecasting approaches
- produce actionable short-term weekly forecasts

## Delivered Work

The notebook covers:

- Data cleansing and aggregation from transaction-level input
- National and state-level monthly sales profiles
- Weekly resampling for short-horizon forecasting
- Stationarity diagnostics with ADF and KPSS
- Seasonal decomposition and calendar effect inspection
- Lag features and rolling statistics for autoregressive modeling
- Forecasting models with:
  - SARIMAX
  - Prophet
  - XGBoost
  - PyTorch LSTM

## Data Source

The input dataset is located at:

- `data/Forecasting Case- Study.xlsx - Sheet1.csv`

The notebook transforms the dataset into:

- a national daily/weekly/monthly sales series
- a monthly state-level sales matrix
- enriched feature sets for machine learning and deep learning models

## Key Results

The analysis demonstrates how different forecasting methodologies behave on the same sales history, including:

- monthly trend forecasting with SARIMAX
- weekly demand projection with Prophet
- autoregressive machine learning forecasting with XGBoost
- sequence learning with a PyTorch LSTM

## Installation

Install the required dependencies in a Python environment before running the notebook.

```bash
python -m pip install pandas numpy matplotlib seaborn statsmodels scikit-learn prophet xgboost torch
```

> On macOS, if `xgboost` fails to load, install the OpenMP runtime first:
>
> ```bash
> brew install libomp
> ```

## Usage

1. Open `main.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Execute the notebook cells sequentially.
3. Review the model diagnostics, forecasts, and visualizations.

## Structure

The notebook is organized into the following stages:

1. Data ingestion and cleaning
2. Exploratory data analysis
3. Time series resampling and stationarity checks
4. Feature engineering for monthly and weekly models
5. Forecasting with SARIMAX, Prophet, XGBoost, and LSTM
6. Visualization of model performance and forecast results

## Notes

- The notebook focuses on reproducibility and clarity.
- Multiple forecasting models are included for direct comparison.
- Weekly forecasts are built from the same national sales series using alternative algorithms.

