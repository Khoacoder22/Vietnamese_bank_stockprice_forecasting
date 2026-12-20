# Vietnamese Bank Stock Price Forecasting

An academic research project integrating machine learning and statistical approaches to forecast Vietnamese bank stock prices.

## Experimental Results

Eight models were evaluated across three datasets (BID, CTG, and STB) using RMSE, MAPE, MAE, and MSLE.

| Stock | Best Model | Train/Test | RMSE | MAPE (%) | MAE |
|---|---|---|---:|---:|---:|
| BID | SARIMAX | 90/10 | 700.007 | 1.0775 | 476.721 |
| CTG | SVR | 90/10 | 300.253 | 0.7812 | 228.209 |
| STB | SVR | 90/10 | 377.578 | 1.0002 | 304.433 |

## Key Findings

- SARIMAX achieved the lowest RMSE for BID.
- SVR achieved the lowest RMSE for CTG and STB.
- LSTM demonstrated competitive forecasting performance.
- The selected models were used to generate 30-day stock price forecasts.

## Research Report

[View Full Research Report](./Team8_FinalProject.pdf)
