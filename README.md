# Stock Price Forecasting — Time Series Analysis

A complete time series forecasting project using real stock data from Yahoo Finance. Implements ARIMA, SARIMA, and Exponential Smoothing (Simple, Holt, Holt-Winters). Runs entirely on Google Colab — no local setup needed.

## Data Source

Real historical stock data downloaded live via yfinance (Yahoo Finance API).
Default: Apple (AAPL) 2021-2024. Change the TICKER variable to analyse any stock:
- AAPL, MSFT, GOOGL, AMZN, NVDA, META, TSLA
- ^GSPC for S&P 500 Index
- JPM, GS for financials

## Models Implemented

| Model | Type | Handles |
|---|---|---|
| ARIMA(1,1,1) | Classical | Trend + autocorrelation |
| SARIMA(1,1,1)(1,1,1,52) | Seasonal | Trend + weekly seasonality |
| Simple Exponential Smoothing | Exponential | Level only |
| Holt Double ES | Exponential | Level + trend |
| Holt-Winters Triple ES | Exponential | Level + trend + seasonality |

## Run on Google Colab

Open the notebook in Colab and click Runtime > Run All. Data downloads automatically.

## Notebook Sections

1. Setup and Installation (includes yfinance)
2. Real Data Download via Yahoo Finance
3. Exploratory Time Series Analysis
4. Stationarity Testing (ADF, KPSS)
5. Time Series Decomposition
6. ACF and PACF Analysis
7. Train / Test Split (chronological 80/20)
8. ARIMA Model
9. SARIMA Model
10. Exponential Smoothing (Simple, Holt, Holt-Winters)
11. Model Comparison (MAE, RMSE, MAPE, AIC/BIC)
12. Residual Diagnostics

## Tech Stack

- yfinance: Real stock data from Yahoo Finance
- statsmodels: ARIMA, SARIMA, ExponentialSmoothing
- pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn
- Google Colab: Cloud runtime

Built with yfinance, statsmodels, pandas, NumPy, Matplotlib, Google Colab, Python.
