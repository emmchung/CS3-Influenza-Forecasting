# Catching the Next Wave: Forecasting Seasonal Influenza Activity in Virginia

**Author:** Emma Chung  
**Course:** DS 4002 – Fall 2026  
**University:** University of Virginia  
**Target Audience:** Second-year undergraduate students

## Overview

Every year, influenza activity increases during the fall and winter months. However, the timing and severity of each influenza season can vary considerably.

In this case study, you will take on the role of a public health data analyst tasked with determining whether historical influenza surveillance data can be used to predict future influenza activity in Virginia.

You will explore seasonal patterns, develop forecasts, compare two forecasting methods, and evaluate how reliable their predictions are.

## Research Question

Can historical influenza surveillance data be used to predict future weekly influenza positivity in Virginia, and does a seasonal forecasting model outperform a simple baseline?

## Learning Objectives

- Work with real-world public health data.
- Explore and visualize time-series data.
- Identify seasonal patterns in influenza activity.
- Understand chronological training and testing splits.
- Compare a seasonal-naive baseline with a SARIMA model.
- Evaluate model performance using MAE and RMSE.
- Communicate findings and limitations to a nontechnical audience.

## Repository Contents

| File or Folder | Description |
|---|---|
| [Hook.pdf](Hook.pdf) | Introduction to the case study and your mission |
| [Rubric.pdf](Rubric.pdf) | Assignment instructions and assessment criteria |
| [DATA](DATA) | Influenza dataset and data documentation |
| [SCRIPTS](SCRIPTS) | Starter Python notebook containing guided exercises |
| [SUPPLEMENTAL_MATERIALS](SUPPLEMENTAL_MATERIALS) | Background readings, technical resources, and references |
| [requirements.txt](requirements.txt) | Required Python packages |
| [LICENSE](LICENSE) | MIT license |

## Dataset

The dataset was obtained from the Centers for Disease Control and Prevention's FluView influenza surveillance system.

It contains 522 weekly observations of influenza activity in Virginia across ten influenza seasons, from 2016–2017 through 2025–2026.

The dataset includes information about:

- Surveillance year and week
- Total specimens tested
- Influenza A positive specimens
- Influenza B positive specimens
- Influenza percent positivity
- Influenza season

The primary outcome variable is `percent_positive`, which represents the percentage of tested specimens that were positive for influenza.

The dataset is available in [DATA/VirginiaFlu.csv](DATA/VirginiaFlu.csv). Additional information about the variables, data source, and limitations can be found in [DATA/README.md](DATA/README.md).

## Supplemental Materials

The supplemental materials folder contains resources to help students understand the public health context and technical methods used in this case study.

| Resource | Description |
|---|---|
| [Background](SUPPLEMENTAL_MATERIALS/Background) | Introduction to seasonal influenza and influenza surveillance |
| [Time Series Forecasting](SUPPLEMENTAL_MATERIALS/Time%20Series%20Forecasting) | Introduction to time-series data, trends, and seasonality |
| [Seasonal Naive Baseline and SARIMA](SUPPLEMENTAL_MATERIALS/Seasonal%20Naive%20Baseline%20and%20SARIMA) | Explanation of the two forecasting methods used in the analysis |
| [Supplemental README](SUPPLEMENTAL_MATERIALS/README.md) | Additional explanations, recommended readings, evaluation metrics, and references |

No previous experience with time-series forecasting is required.

## Getting Started

1. Read the hook document to understand your role and research question.
2. Review the rubric to understand the assignment requirements.
3. Review the supplemental materials.
4. Download or clone this repository.
5. Install the required Python packages.
6. Open the starter notebook in VS Code or Jupyter Notebook.
7. Complete the guided exercises and prepare your final report.

### Installing Dependencies

Open a terminal in the repository's root directory and run:

```bash
python -m pip install -r requirements.txt
```

### Running the Analysis

Open the following notebook:

[SCRIPTS/starter_notebook.ipynb](SCRIPTS/starter_notebook.ipynb)

Run the cells in order and complete the sections labeled **YOUR TASK**.

## Analysis Overview

The analysis is divided into the following stages:

1. Data loading and exploration
2. Visualization of seasonal influenza patterns
3. Chronological training and testing split
4. Seasonal-naive baseline forecasting
5. SARIMA model fitting
6. Model evaluation using MAE and RMSE
7. Visualization of observed and predicted influenza activity
8. Interpretation of results and limitations

The training dataset includes the 2016–2017 through 2023–2024 influenza seasons. The testing dataset includes the 2024–2025 and 2025–2026 seasons.

Students will compare a 52-week seasonal-naive baseline with a SARIMA model. The goal is not necessarily to demonstrate that one model is better, but to determine how well each approach performs on previously unseen data.

## Expected Deliverables

Students should submit:

- A completed Python notebook
- A 2–3 page analytical report
- At least two exploratory data visualizations
- A comparison of forecasting performance
- A visualization of observed and predicted influenza activity
- A discussion of findings and limitations

Refer to Rubric.pdf for the complete assessment criteria.

## Limitations

Influenza percent positivity does not represent the percentage of the entire population infected with influenza. Testing practices, healthcare-seeking behavior, and laboratory participation may influence the reported values.

Additionally, historical influenza patterns may not accurately reflect future influenza seasons. This case study is intended for educational purposes and should not be used as a clinical forecasting tool.

## References and Acknowledgements

This case study was adapted from a DS 4002 group project completed during Fall 2026.

Original project:
https://github.com/emmchung/DS-Project-2

CDC FluView:
https://www.cdc.gov/fluview/

Forecasting: Principles and Practice:
https://otexts.com/fpp3/

Statsmodels Documentation:
https://www.statsmodels.org/

Additional references are available in the SUPPLEMENTAL_MATERIALS folder.
