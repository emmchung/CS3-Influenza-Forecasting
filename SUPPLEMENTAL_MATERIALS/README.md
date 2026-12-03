# Supplemental Materials

These resources are intended to help students understand the public health context of influenza forecasting and become familiar with the statistical methods used in this case study. No previous experience with time-series forecasting is required.

## 1. Background: Understanding Seasonal Influenza

Influenza is a contagious respiratory illness that typically increases during the fall and winter months in the United States. Although influenza occurs every year, the timing, duration, and severity of each season can vary considerably.

The Centers for Disease Control and Prevention (CDC) monitors influenza activity through its FluView surveillance system. Clinical laboratories report the number of specimens tested for influenza, the number of positive specimens, and the percentage of specimens that test positive.

In this case study, we focus on weekly influenza percent positivity in Virginia. Percent positivity is calculated by dividing the number of positive specimens by the total number of specimens tested and multiplying by 100.

Forecasting influenza activity could help healthcare providers anticipate periods of increased demand and better prepare their resources. However, influenza positivity should not be interpreted as the percentage of the entire population infected with influenza, since testing practices and healthcare-seeking behavior can vary over time.

### Recommended Reading

**CDC – Flu Season**

https://www.cdc.gov/flu/about/season.html

This resource provides background on seasonal influenza, including when influenza activity typically increases and peaks in the United States.

**World Health Organization – Seasonal Influenza**

https://www.who.int/news-room/fact-sheets/detail/influenza-(seasonal)

This resource explains the broader public health significance of influenza, including its transmission, symptoms, and prevention.

### Questions to Consider

- Why might influenza activity vary between seasons?
- How could hospitals benefit from knowing when influenza activity will peak?
- What factors could influence reported influenza positivity?

## 2. Introduction to Time-Series Forecasting

A time series is a collection of observations recorded in chronological order. Examples include daily temperatures, monthly sales, and weekly influenza positivity.

Time-series forecasting uses historical observations to make predictions about future values.

Three important characteristics of time-series data are:

- **Trend:** A long-term increase or decrease in the observed values.
- **Seasonality:** A recurring pattern that occurs at relatively regular intervals.
- **Random variation:** Changes that cannot easily be explained by historical patterns.

Influenza activity is particularly suitable for exploring seasonality because it generally increases during colder months and decreases during warmer months.

Unlike many other machine learning applications, time-series forecasting requires observations to remain in chronological order. Randomly splitting the data could allow information from future observations to influence the model, resulting in an unreliable evaluation.

### Recommended Reading

**Forecasting: Principles and Practice – Time Series Graphics**

https://otexts.com/fpp3/graphics.html

This chapter introduces methods for visualizing time-series data and identifying patterns.

## 3. Seasonal-Naive Baseline

Before developing a more complicated forecasting model, it is important to establish a baseline.

A baseline is a simple prediction method that provides a point of comparison for more advanced models.

In this case study, we use a seasonal-naive baseline. This method assumes that future influenza activity will follow a pattern similar to the most recent year of observed data.

Because influenza data are collected weekly, we use the last 52 weeks of the training dataset and repeat those values across the testing period.

Although this approach is simple, it can perform surprisingly well when the data contain strong seasonal patterns.

A more complicated model is not necessarily a better model. Comparing forecasting methods against a baseline allows us to determine whether additional model complexity actually improves predictions.

### Recommended Reading

**Forecasting: Principles and Practice – Some Simple Forecasting Methods**

https://otexts.com/fpp3/simple-methods.html

Pay particular attention to the section on seasonal-naive forecasting.

## 4. Introduction to SARIMA

SARIMA stands for Seasonal Autoregressive Integrated Moving Average. It is a statistical forecasting model designed to account for both short-term patterns and recurring seasonal patterns in time-series data.

SARIMA builds upon the ARIMA model by incorporating an additional seasonal component.

The main components are:

- **Autoregressive (AR):** Uses previous observations to help predict future values.
- **Integrated (I):** Uses differencing to help account for changes in the statistical properties of the data over time.
- **Moving Average (MA):** Uses previous forecasting errors to improve predictions.
- **Seasonal component:** Accounts for patterns that repeat at regular intervals.

SARIMA models are generally written as:

SARIMA(p, d, q)(P, D, Q, s)

Where:

| Parameter | Meaning |
|---|---|
| p | Nonseasonal autoregressive order |
| d | Nonseasonal differencing order |
| q | Nonseasonal moving average order |
| P | Seasonal autoregressive order |
| D | Seasonal differencing order |
| Q | Seasonal moving average order |
| s | Length of the seasonal cycle |

In this case study, the seasonal period is set to 52 because the data are collected weekly and influenza activity generally follows an annual pattern.

The starter notebook provides the code necessary to fit a SARIMA model. Students are not expected to understand the mathematical derivation of the model or perform an extensive parameter search.

Instead, the goal is to understand why a seasonal forecasting model might be appropriate and evaluate whether it produces useful predictions.

### Recommended Reading

**Forecasting: Principles and Practice – Seasonal ARIMA Models**

https://otexts.com/fpp3/seasonal-arima.html

This chapter explains how seasonal ARIMA models incorporate recurring patterns into forecasts.

**Statsmodels – SARIMAX Documentation**

https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html

This documentation provides information about the Python implementation used in the starter notebook.

## 5. Evaluating Forecasting Performance

Once a forecasting model has been developed, its predictions must be compared against observed values that were not used to train the model.

In this case study, we evaluate forecasting performance using two common metrics.

### Mean Absolute Error (MAE)

MAE measures the average absolute difference between predicted and observed values.

For example, if a model has an MAE of 3 percentage points, its predictions differ from the observed influenza positivity by an average of 3 percentage points.

Lower MAE values indicate better forecasting performance.

### Root Mean Squared Error (RMSE)

RMSE also measures the difference between predicted and observed values, but it places greater emphasis on larger prediction errors.

A model that occasionally makes very inaccurate predictions may therefore have a relatively high RMSE.

Lower RMSE values indicate better forecasting performance.

### Comparing Models

When evaluating the seasonal-naive baseline and SARIMA model, consider the following:

- Which model has the lower MAE?
- Which model has the lower RMSE?
- Does either model accurately predict periods of high influenza activity?
- Are there particular periods when the models perform poorly?
- Does the more complicated model provide a meaningful improvement?

It is acceptable for the baseline model to outperform SARIMA. The purpose of this assignment is to evaluate the models objectively rather than demonstrate that one particular method is better.

### Recommended Reading

**Forecasting: Principles and Practice – Evaluating Point Forecast Accuracy**

https://otexts.com/fpp3/accuracy.html

This chapter explains common forecasting evaluation metrics and the importance of evaluating models on unseen data.

## 6. Dataset and Original Project

The dataset used in this case study was obtained from the CDC FluView Interactive Dashboard and contains weekly clinical laboratory influenza surveillance data for Virginia.

The dataset covers ten influenza seasons, from 2016-2017 through 2025-2026.

The original dataset and preprocessing scripts are available in the original DS 4002 group project repository.

**CDC FluView Interactive Dashboard**

https://gis.cdc.gov/grasp/fluview/fluportaldashboard.html

**Original Group Project**

https://github.com/emmchung/DS-Project-2

Students should use the preprocessed VirginiaFlu.csv file provided in the DATA folder of this case study.

## References

[1] World Health Organization, "Influenza (Seasonal)."
[Online]. Available:
https://www.who.int/news-room/fact-sheets/detail/influenza-(seasonal)

[2] Centers for Disease Control and Prevention, "Flu Season."
[Online]. Available:
https://www.cdc.gov/flu/about/season.html

[3] Centers for Disease Control and Prevention, "FluView Interactive Dashboard."
[Online]. Available:
https://gis.cdc.gov/grasp/fluview/fluportaldashboard.html

[4] R. J. Hyndman and G. Athanasopoulos, Forecasting: Principles and Practice, 3rd ed. Melbourne, Australia: OTexts, 2021.
[Online]. Available:
https://otexts.com/fpp3/

[5] Statsmodels, "SARIMAX Documentation."
[Online]. Available:
https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html

[6] DS 4002 Group Project, "Seasonal Influenza Forecasting in Virginia," University of Virginia, 2026.
[Online]. Available:
https://github.com/emmchung/DS-Project-2
