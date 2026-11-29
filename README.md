# Forecasting U.S. Inflation with ARIMA and Prophet

## Objective
I compared ARIMA and Prophet forecasts of monthly U.S. CPI to see which one tracks inflation better over a two-year holdout period.

## Methodology
- I pulled the monthly Consumer Price Index for All Urban Consumers (CPIAUCSL) from FRED, covering January 1990 to July 2026.
- I filled the one missing month (October 2025) and took the log of the series.
- I held out the last 24 months as a test set and trained on everything before that.
- I let `auto_arima` choose the model order on the training data. It picked ARIMA(0, 1, 2) with an AIC of −3821.21.
- I checked the ARIMA residuals with the Ljung-Box test at lags 6, 12, 18 and 24.
- I fitted Prophet on the same training months and produced a 24-month forecast from each model, scoring both with MASE.
- I wrote a function, `expanding_mae()`, that refits ARIMA before each of the 24 test months and forecasts one month ahead. I compared its MAE with a naive forecast on the same months.
- For the challenge, I repeated the ARIMA and Prophet comparison on the U.S. unemployment rate, running `auto_arima` once with `d=None` and once with `d=0`.

## Key Findings
- **Residual checks:** The Ljung-Box p-value at lag 6 was 0.5803, so I found no sign of short-range autocorrelation. At lags 12, 18 and 24 the p-values were 0.0034, 0.0013 and 0.0022. These are all below 0.05, which tells me ARIMA(0, 1, 2) leaves some structure at longer lags that it does not capture, possibly a yearly pattern.
- **24-month forecasts:** ARIMA scored a MASE of 1.2564 and Prophet scored 1.9529. ARIMA did better, but both scores are above 1. That means neither model's errors over the two years were smaller than the one-step naive errors used to scale MASE.
- **One-step-ahead forecasts:** When I refit ARIMA each month and forecast only one month ahead, the MAE was 0.00140, compared with 0.00283 for the naive forecast. That is roughly half the naive error, so ARIMA is much more useful for short-range forecasts that get updated with new data than for a single long-range forecast.
- **Challenge (unemployment rate):** With `d=None`, `auto_arima` chose ARIMA(0, 1, 0) with no intercept, which is a random walk, and it scored a MASE of 0.6643. Forcing `d=0` gave ARIMA(2, 0, 1) with an intercept and a much worse MASE of 4.0728. Prophet came last with 5.3815. For this series, the simplest model, which just carries the last value forward, beat both the more complex ARIMA model and Prophet.
