# Time Series Analysis and Forecasting: Course Assignments

Three applied projects from *Time Series Analysis and Forecasting*, University of Melbourne (2026), written in R.
Author: Anabela Vaitkevičiūtė

| # | Topic | Data | Main methods |
|---|---|---|---|
| 1 | Trend, structural break and forecasting of the gold price | Monthly gold price, 2000 to 2022 | Linear trend, AR errors, break-date search, recursive forecasts |
| 2 | Unit root testing and forecasting of the gold price | Same as Assignment 1 | ADF tests, simulated critical values, ARIMA with drift, direct multi-step forecasts |
| 3 | Qantas returns: AR, GARCH, market efficiency and a foundation model | Daily QAN.AX prices, 2021 to 2026 | AR(p), AR(p)-GARCH(1,1), bootstrap prediction intervals, Chronos |

---

## Assignment 1: Gold price, linear trend and structural break

**Question.** Does a linear trend with a break in its slope, plus autoregressive errors, describe the log gold price better than a plain linear trend, and does it forecast better?

**Data.** Monthly gold price, January 2000 to December 2022, in logs. Estimation sample 2000-01 to 2021-12 (264 observations); forecast sample 2022 (12 observations).

**Method.**
1. Linear trend model `Y_t = β0 + β1·Time_t + Z_t` with AR(p) errors. The lag length (0 to 12) is chosen using the Ljung-Box test and AICc: AR(2).
2. Trend break model with `TB_t = 1(Time_t > b)·(Time_t − b)`. The break date is found by a grid search over 2010 to 2014 that minimises the residual sum of squares: June 2011, with AR(3) errors.
3. Recursive one-step-ahead forecasts for 2022, compared by RMSE.

**Results.**

| | Linear trend + AR(2) | Trend break + AR(3) |
|---|---|---|
| Trend slope (per year) | 0.0854 | 0.1468 before 2011-06; about 0.021 after |
| RMSE, 2022 | 0.0351 | 0.0349 |

The break clearly improves the in-sample fit, but the 2022 one-step-ahead forecasts are almost identical.

---

## Assignment 2: Unit roots in the gold price

**Question.** Is the log gold price stationary around a (broken) trend, or does it contain a unit root, and what does that imply for forecasting?

**Method.**
1. ADF test with a linear trend (`urca::ur.df()`, one lagged difference), reproduced with `lm()` to show that the statistic is the t-ratio on the lagged level.
2. ADF test with trend and trend break, estimated with `lm()`. Critical values and the p-value come from a Monte Carlo simulation (1,000 random walks).
3. Imposing the unit root gives ARIMA(1,1,0) with drift (no break) and ARIMA(2,1,0) with drift and a post-break regressor (with break).
4. Direct multi-step forecasts for the 12 months of 2022, integrated back to log price levels.

**Results.**

| Test | Statistic | 5% critical value | p-value |
|---|---|---|---|
| ADF, trend only | −1.08 | −3.42 | 0.929 |
| ADF, trend + break (simulated) | −2.726 | −3.980 | 0.469 |

A unit root is not rejected in either case, so the series is differenced before forecasting. The forecast RMSE is 0.0765 without the break and 0.0513 with it: the model without a break keeps extrapolating the fast pre-2011 growth.

---

## Assignment 3: Qantas returns, GARCH and Chronos

**Question.** Can past returns predict Qantas share returns, does modelling volatility help, and is a pretrained foundation model (Chronos) any better? What does this say about weak-form market efficiency?

**Data.** Daily adjusted closing prices for Qantas (QAN.AX) from Yahoo Finance via `quantmod`, 2021-01-01 to 2026-09-04. Returns are `100 × diff(log(price))`. The last 10 trading days (2026-08-24 to 2026-09-04) are held out; the estimation sample has 1,425 returns.

**Method.**
1. AR(p) with p from 0 to 10 chosen by AICc: AR(6), Ljung-Box p-value 0.577. Stationarity checked with the inverse AR roots.
2. AR(6)-GARCH(1,1) estimated jointly with `rugarch`, checked with ARCH LM tests.
3. 10-day forecasts: normal 90% intervals for the AR(6) and 90% bootstrap intervals (5,000 replications) for the AR(6)-GARCH(1,1).
4. Comparison with Chronos forecasts and with a constant-mean benchmark, using RMSE and MAE.
5. Discussion of weak-form efficiency and the implied random walk with drift for log prices.

**Results.**

| Model | RMSE | MAE |
|---|---|---|
| Constant mean | 1.7326 | – |
| AR(6) | 1.7220 | – |
| AR(6)-GARCH(1,1) | 1.7198 | 1.2678 |
| Chronos | 1.7554 | 1.1830 |

- Only the AR coefficients at lags 2 and 6 are significant at 5%, and all are below 0.09 in absolute value.
- GARCH(1,1): α = 0.125, β = 0.565, so volatility shocks die out quickly. ARCH LM tests find no remaining ARCH effects (p-values 0.949, 0.775, 0.827).
- The AR(6) beats the constant-mean forecast by only about 0.6% in RMSE, which is consistent with weak-form efficiency.
- Bootstrap intervals are slightly narrower and asymmetric. Chronos intervals are about 10% wider. Each set of intervals covers 9 of the 10 actual returns.
- RMSE and MAE rank the GARCH model and Chronos in opposite order, and with only 10 forecast days neither model can be declared better.

---

## Limitations

- **Assignments 1 and 2:** the break date is estimated on the same data used to fit the models, and the simulated critical values in Assignment 2 treat it as known. Forecasts are evaluated over a single 12-month window.
- **Assignment 3:** all forecast comparisons use only 10 observations, so differences in RMSE, MAE and interval coverage are not statistically meaningful.

## Repository structure

```
.
├── README.md
├── assignment1_gold-trend-break/
│   ├── Assignment1_TSAF.pdf
│   └── assignment1.R
├── assignment2_gold-unit-root/
│   ├── Assignment2_TSAF.pdf
│   └── assignment2.R
├── assignment3_qantas-garch-chronos/
│   ├── Assignment3_TSAF.pdf
│   ├── assignment3.R
│   └── ChronosForecasts.csv
└── data/
    └── GoldPrice.csv          # include only if redistribution is allowed
```

## How to run

Requires R and these packages: `forecast`, `urca`, `quantmod`, `rugarch`.

```r
install.packages(c("forecast", "urca", "quantmod", "rugarch"))
```

- **Assignments 1 and 2:** place the gold price CSV in `data/` and adjust the `read.csv()` path at the top of each script. Data source: [add source, e.g. "provided by the course"].
- **Assignment 3:** the script downloads the Qantas prices from Yahoo Finance, so no data file is needed. The Chronos forecasts were generated separately ([add model variant and how they were produced]) and are read from `ChronosForecasts.csv`, which holds the point forecast and the lower and upper 90% bounds for the 10 forecast days.
