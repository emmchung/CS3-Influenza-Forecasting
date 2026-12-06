
# Supplemental Materials

## Overview

These resources provide background information and additional guidance for the case study, *Catching the Next Wave: Forecasting Seasonal Influenza Activity in Virginia*.

The materials introduce influenza surveillance, seasonal forecasting methods, and ways to evaluate model performance. Students are encouraged to review the journal articles before beginning their analysis.

## 1. Background Information

Influenza is a seasonal respiratory illness that generally increases during the fall and winter months in the United States. However, the timing and severity of influenza seasons vary from year to year.

The CDC monitors influenza activity through its FluView surveillance system. For this case study, students will use weekly influenza percent positivity data from Virginia.

Percent positivity represents the percentage of tested specimens that are positive for influenza. It does not represent the percentage of the entire population infected.

Forecasting influenza activity can help public health officials and healthcare systems anticipate periods of increased illness and prepare resources accordingly.

## 2. Recommended Journal Articles

### Article 1: Forecasting Flu Activity in the United States

**Citation:** Lu, J., & Meyer, S. (2020). Forecasting Flu Activity in the United States: Benchmarking an Endemic-Epidemic Beta Model. *International Journal of Environmental Research and Public Health*.

**Article:** https://pmc.ncbi.nlm.nih.gov/articles/PMC7068443/

**Printable PDF:** https://pmc.ncbi.nlm.nih.gov/articles/PMC7068443/pdf/

**Relevance:** This study compares different statistical approaches to forecasting influenza activity, including seasonal time-series models. It provides background for understanding why we compare SARIMA with a simpler forecasting approach.

**Question to consider:** Why is it important to compare a more complex forecasting model against a simpler baseline?

### Article 2: Multiscale Influenza Forecasting

**Citation:** Osthus, D., & Moran, K. R. (2021). Multiscale influenza forecasting. *Nature Communications*.

**Article:** https://pmc.ncbi.nlm.nih.gov/articles/PMC8137955/

**Printable PDF:** https://pmc.ncbi.nlm.nih.gov/articles/PMC8137955/pdf/

**Relevance:** This study examines influenza forecasting at state, regional, and national levels. It provides context for why forecasting influenza activity specifically in Virginia may be useful.

**Question to consider:** What are some advantages and limitations of forecasting influenza activity at the state level?

### Article 3: Evaluation of FluSight Influenza Forecasting

**Citation:** Mathis, S. M., et al. (2024). Evaluation of FluSight influenza forecasting in the 2021–22 and 2022–23 seasons with a new target laboratory-confirmed influenza hospitalizations. *Nature Communications*.

**Article:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11282251/

**Printable PDF:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11282251/pdf/

**Relevance:** This study evaluates influenza forecasting performance across multiple seasons. Although it focuses on hospitalizations rather than laboratory percent positivity, it illustrates the importance of model evaluation and the challenges of predicting changing influenza patterns.

**Question to consider:** Why might a forecasting model perform well during one influenza season but poorly during another?

## 3. Forecasting Concepts

### Time-Series Forecasting

Time-series forecasting uses observations collected over time to predict future values.

Influenza surveillance data often exhibit seasonality, meaning activity follows recurring patterns over the course of a year.

Because time order matters, forecasting models should be trained using earlier observations and evaluated on later observations.

### Seasonal-Naive Baseline

A seasonal-naive forecast assumes future observations will resemble those from a previous seasonal cycle.

In this case study, the baseline repeats values from the preceding 52 weeks.

This provides a simple benchmark for evaluating whether SARIMA offers an improvement.

### SARIMA

SARIMA stands for Seasonal Autoregressive Integrated Moving Average.

It is a statistical model that accounts for relationships between past observations, changes over time, previous prediction errors, and recurring seasonal patterns.

Students are not expected to derive SARIMA mathematically. Instead, they should focus on interpreting the forecasts and comparing them with the baseline.

### Model Evaluation

Two metrics are used in this case study:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between predicted and observed values.
- **Root Mean Squared Error (RMSE):** Measures prediction error while placing greater emphasis on larger mistakes.

For both metrics, lower values indicate better performance.

Students should evaluate whether SARIMA produces more accurate forecasts than the seasonal-naive baseline and discuss possible reasons for the results.

## 4. Additional Resources

The following resources are optional references for students who would like further explanations.

**CDC FluView — Influenza Surveillance Data**

https://www.cdc.gov/fluview/

Provides information about how influenza surveillance data are collected and reported.

**Forecasting: Principles and Practice — Hyndman and Athanasopoulos**

https://otexts.com/fpp3/

Offers explanations of time-series forecasting, seasonal-naive models, SARIMA, and forecasting accuracy metrics.

**Statsmodels SARIMAX Documentation**

https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html

Provides technical information about the Python implementation of the forecasting model.

## 5. Data Source and Original Project

**CDC FluView**

https://www.cdc.gov/fluview/

**Original DS 4002 Group Project**

https://github.com/emmchung/DS-Project-2

The dataset used in this case study is provided in the repository's DATA folder. The journal articles above are intended as background readings rather than sources of the Virginia dataset.

