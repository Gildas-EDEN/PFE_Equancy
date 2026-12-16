# Fruit Sales Forecasting

## Overview

This project explores daily sales forecasting for fruit products across multiple stores. The dataset contains 60 possible product-store series.

The current experiment uses **LightGBM** to forecast one selected product-store series at a time. The notebook prepares forecasting features, trains the model, and compares its predictions with actual sales over a chronological test period.

## Current Scope

The current workflow includes:

- Exploring daily sales by product and store.
- Joining sales data with calendar covariates using the date as the key.
- Selecting one product-store series for the LightGBM experiment.
- Creating lagged sales and calendar features.
- Encoding weekly and monthly seasonality with sine and cosine transformations.
- Calculating moving averages from past sales.
- Training LightGBM and evaluating predictions on a later test period.
- Plotting predicted and actual sales for comparison.

This repository documents the current LightGBM experiment. Further forecasting models and comparisons will be added later.

## Data

The notebooks use daily sales data and calendar covariates. The sales data contains fields such as date, product, store, and quantity sold. The calendar data contains date-based indicators such as public holidays and weekends.

Data files are kept locally and are not tracked by Git. Place the required files in the local `Data/` directory before running the notebook. Do not commit confidential data, credentials, or environment files.

## Feature Engineering

The current model features may include:

- **Sales lags** for the same product-store series, such as quantities from previous days.
- **Calendar indicators**, including public holidays and weekends, for the forecast date and selected previous dates.
- **Weekly seasonality**, encoded with sine and cosine transformations of the day of the week.
- **Monthly seasonality**, encoded with sine and cosine transformations of the month.
- **Moving averages**, calculated from past sales while excluding the quantity for the date being predicted.

The target variable is the quantity sold for the selected product-store series. It must not be included among the model input features.

## Model Evaluation

The data is split chronologically so that a later period is used for testing. The current experiment evaluates LightGBM on the selected series and compares predicted quantities with actual quantities.

The notebook reports:

- **MAE (Mean Absolute Error):** the average absolute prediction error, in the same units as the sales quantity.
- **RMSE (Root Mean Squared Error):** the prediction error in the same units, with larger errors receiving more weight.
- **WAPE (Weighted Absolute Percentage Error):** the total absolute error relative to total actual sales, expressed as a percentage.

Lower error values indicate predictions closer to the actual quantities. WAPE can exceed 100% when total prediction errors are larger than total actual sales over the test period.

## Project Structure

```text
PFE_Equancy/
├── Data/                         # Local data files; excluded from Git
├── TSFM_Données_Fruits.ipynb     # Sales analysis and LightGBM forecasting
├── README.md
└── .gitignore
