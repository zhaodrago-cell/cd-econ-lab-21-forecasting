# Time Series Forecasting — ARIMA, GARCH & Bootstrap

## Objective
Develop and validate a robust time-series forecasting workflow by diagnosing a broken ARIMA pipeline, correcting it with proper SARIMA specification and residual diagnostics, extending the analysis to conditional volatility modeling with GARCH(1,1), and implementing reusable forecast evaluation and bootstrap-based uncertainty quantification tools.

## Methodology
- Diagnosed three specification failures in the original ARIMA pipeline:
  - incorrect use of `d=0` on non-stationary CPI data
  - omission of monthly seasonal structure
  - forecasting without residual autocorrelation diagnostics
- Rebuilt the forecasting workflow using a corrected SARIMA specification with:
  - appropriate differencing for stationarity
  - seasonal terms for monthly CPI dynamics
  - Ljung–Box residual testing to verify that remaining autocorrelation was statistically insignificant
- Modeled S&P 500 daily returns with a GARCH(1,1) process to estimate time-varying conditional volatility and assess volatility persistence
- Developed a reusable `forecast_evaluation.py` module containing:
  - `compute_mase()` for scale-free forecast accuracy measurement
  - `backtest_expanding_window()` for rolling out-of-sample forecast evaluation
- Implemented block bootstrap forecast intervals to produce distribution-free uncertainty bounds that do not rely on strict parametric error assumptions

## Key Findings
- The original ARIMA pipeline was misspecified because it treated CPI as stationary, ignored seasonality, and skipped residual diagnostics before forecasting.
- The corrected SARIMA pipeline produced statistically cleaner residuals, with Ljung–Box results indicating no meaningful remaining autocorrelation at the tested lags.
- The GARCH(1,1) model confirmed volatility clustering in S&P 500 returns and showed persistent but mean-reverting conditional variance dynamics.
- Estimated volatility persistence was `alpha + beta ≈ [YOUR VALUE]`, implying a volatility-shock half-life of approximately `[YOUR VALUE]` days.
- The forecast evaluation module improved reproducibility and made the workflow portable across future forecasting exercises.
- Block bootstrap intervals provided a flexible, distribution-free approach to forecast uncertainty quantification, complementing model-based interval estimates.
