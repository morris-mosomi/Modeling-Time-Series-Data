# Airline Passenger Forecasting with ARIMA

A time series forecasting project that models and predicts monthly airline passenger volume using an ARIMA (AutoRegressive Integrated Moving Average) model.

## Overview

This project builds on prior exploratory analysis of the classic **AirPassengers** dataset (monthly totals of international airline passengers, 1949–1960) to develop a forecasting model. It covers the full workflow: data preparation, transformation for stationarity, parameter selection via ACF/PACF analysis, model fitting, diagnostics, forecasting, and performance evaluation.

## Dataset

`AirPassengers.csv` - 144 monthly observations (Jan 1949–Dec 1960) with two columns:

| Column | Description |
|--------|-------------|
| `time` | Decimal-year timestamp |
| `value` | Number of airline passengers (in thousands) |

## Workflow

1. **Load & Inspect** - Import libraries and load the dataset.
2. **Time Series Formatting** - Convert to a proper datetime index (`Month`, frequency `MS`) and rename `value` to `Passengers`.
3. **Transformation** - Apply a log transform to stabilize variance and first-order differencing to remove trend; inspect ACF/PACF plots to inform ARIMA parameters.
4. **Model Fitting** - Fit an `ARIMA(2,1,2)` model on the log-transformed series and evaluate fit via AIC/BIC.
5. **Diagnostics** - Review residual diagnostics to check model adequacy.
6. **Forecasting** - Forecast the next 12 months, convert back to the original scale, and plot forecasts against historical data.
7. **Evaluation** - Compute in-sample MAE and RMSE to quantify model accuracy.

## Results

| Metric | Value |
|--------|-------|
| AIC | -247.8 |
| BIC | -233.0 |
| MAE (log scale) | 0.1167 |
| RMSE (log scale) | 0.4052 |

## Requirements

```
pandas
numpy
matplotlib
seaborn
statsmodels
scikit-learn
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn
```

## Usage

1. Clone the repo and ensure `AirPassengers.csv` is in the same directory as the notebook.
2. Open `CG_C09_M04_solution.ipynb` in Jupyter or Google Colab.
3. Run all cells to reproduce the analysis, forecasts, and evaluation metrics.

## Files

- `CG_C09_M04.ipynb` - Full notebook with data prep, ARIMA modeling, forecasting, and evaluation.
- `AirPassengers.csv` - Source dataset.

## Notes

This project reflects a common industry use case: airlines and travel companies rely on demand forecasts like this to inform scheduling, pricing, and resource allocation decisions.
