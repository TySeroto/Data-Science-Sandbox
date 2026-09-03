# Question 9: ARIMA Forecasting
**Dataset:** `09_arima_forecasting.csv`

## Scenario
A retailer wants to forecast daily sales for the next month to plan stock levels. Apply ARIMA time series modelling to the dataset.

## Tasks & Marking Weights (Total: 20 marks)

| # | Crucial Step / Task | Marks |
|---|---|---|
| a | Plot the Sales time series and test for stationarity using the Augmented Dickey-Fuller (ADF) test. | 4 |
| b | Apply differencing (if required) to achieve stationarity, and confirm this with a second ADF test. | 3 |
| c | Identify appropriate p, d, q parameters using ACF and PACF plots, with justification. | 4 |
| d | Fit an ARIMA model using the identified parameters. | 3 |
| e | Forecast the next 30 days, evaluate forecast accuracy on a held-out period using RMSE and MAE, and plot forecasted vs actual values. | 6 |
| | **Total** | **20** |
