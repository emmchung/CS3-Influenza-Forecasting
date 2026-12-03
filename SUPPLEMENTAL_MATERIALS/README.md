# Supplemental Materials

These resources are intended to help students understand the public health context of influenza forecasting and become familiar with the statistical methods used in this case study. No previous experience with time-series forecasting is required.

## 1. Background: Understanding Seasonal Influenza

### Recommended Reading

**CDC – Flu Season**

https://www.cdc.gov/flu/about/season.html

This resource provides background on seasonal influenza, including when influenza activity typically increases and peaks in the United States.

**World Health Organization – Seasonal Influenza**

https://www.who.int/news-room/fact-sheets/detail/influenza-(seasonal)

This resource explains the broader public health significance of influenza, including its transmission, symptoms, and prevention.

## 2. Introduction to Time-Series Forecasting

### Recommended Reading

**Forecasting: Principles and Practice – Time Series Graphics**

https://otexts.com/fpp3/graphics.html

This chapter introduces methods for visualizing time-series data and identifying patterns.

## 3. Seasonal-Naive Baseline

### Recommended Reading

**Forecasting: Principles and Practice – Some Simple Forecasting Methods**

https://otexts.com/fpp3/simple-methods.html

Pay particular attention to the section on seasonal-naive forecasting.

## 4. Introduction to SARIMA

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
