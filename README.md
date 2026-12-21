# Monthly Electricity Demand Forecasting

## About
PJM is the electricity grid operator in the eastern United States.
The data is hourly electricity consumption in MW from 2002 to 2018.
I converted it to monthly averages and forecasted the last 24 months.

## Results
I compared 9 models. The best three were:
| Model | MAE (MW) |
|---|---|
| Prophet multiplicative | 1027|
| Prophet | 1042 |
| log-SARIMA | 1084 |

The average error is about 3%.

## Main finding
Seasonality is the most important part: models without it were 2–3× worse.
