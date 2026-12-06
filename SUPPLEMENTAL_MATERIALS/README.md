

# Supplemental Materials

The following resources provide background information and technical guidance for the case study, *Catching the Next Wave: Forecasting Seasonal Influenza Activity in Virginia*.

Students should review the two recommended readings before beginning the analysis. Additional resources are provided for reference throughout the assignment.

## 1. Recommended Readings

### Reading 1: Public Health Background

**Centers for Disease Control and Prevention. (2026). About Flu Forecasting.**

https://www.cdc.gov/flu-forecasting/about/index.html

This explainer introduces influenza forecasting and its importance in public health. It discusses how forecasts can help healthcare systems anticipate increases in influenza activity and prepare resources accordingly.

Questions to consider:
- Why is forecasting influenza activity useful?
- Why might influenza activity differ between seasons?
- How could hospitals benefit from accurate forecasts?

### Reading 2: Technical Background

**Lu, J., & Meyer, S. (2020). Forecasting Flu Activity in the United States: Benchmarking an Endemic-Epidemic Beta Model. International Journal of Environmental Research and Public Health.**

https://pmc.ncbi.nlm.nih.gov/articles/PMC7068443/

This article compares several approaches to influenza forecasting, including SARIMA and naive forecasting methods. It provides context for the forecasting methods used in this case study and demonstrates why comparing model performance is important.

Students should focus on the abstract, introduction, baseline models, and discussion. Understanding every mathematical equation is not necessary.

Questions to consider:
- Why is seasonality important when forecasting influenza activity?
- Why should forecasting models be compared against a baseline?
- Does a more complicated model always produce better predictions?

## 2. Key Concepts

### Influenza Percent Positivity

Percent positivity represents the percentage of tested specimens that are positive for influenza. It does not represent the percentage of the entire population infected.

### Time-Series Forecasting

Time-series forecasting uses historical observations to predict future values. Because the order of observations matters, training and testing data must be separated chronologically.

### Seasonal-Naive Baseline

A seasonal-naive forecast uses observations from a previous seasonal cycle to predict future activity. In this case study, a 52-week seasonal period is used.

### SARIMA

Seasonal Autoregressive Integrated Moving Average (SARIMA) is a statistical forecasting method that accounts for historical observations and recurring seasonal patterns.

### Model Evaluation

- Mean Absolute Error (MAE): Measures the average absolute prediction error.
- Root Mean Squared Error (RMSE): Places greater emphasis on larger prediction errors.

Lower values indicate better forecasting performance. Students should evaluate whether SARIMA provides an improvement over the seasonal-naive baseline.

## 3. Additional Technical Resources

These resources are optional and can be consulted while completing the starter notebook.

### Seasonal-Naive Forecasting

https://otexts.com/fpp3/simple-methods.html

### Seasonal ARIMA Models

https://otexts.com/fpp3/seasonal-arima.html

### Evaluating Forecast Accuracy

https://otexts.com/fpp3/accuracy.html

### Statsmodels SARIMAX Documentation

https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html

## 4. Data Source and Acknowledgements

**CDC FluView**

https://www.cdc.gov/fluview/

**Original DS 4002 Group Project**

https://github.com/emmchung/DS-Project-2

The prepared dataset is available in the DATA folder, and the starter notebook is available in the SCRIPTS folder.

