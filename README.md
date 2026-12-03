# Catching the Next Wave: Forecasting Seasonal Influenza Activity in Virginia

**An educational case study for second-year UVA students**  
Prepared by Emma Chung for DS 4002, Fall 2026.

## Your mission
Imagine you are a public-health data analyst. Can you use CDC weekly influenza test positivity to anticipate the next season? Does an advanced seasonal forecasting model actually outperform an easy baseline?

Start with **[Hook.pdf](Hook.pdf)** (your mission), then **[Rubric.pdf](Rubric.pdf)** (requirements). Read the two short guides in **[SUPPLEMENTAL_MATERIALS](SUPPLEMENTAL_MATERIALS)**, then open the starter notebook.

## Repository contents

| Item | Purpose |
|---|---|
| `Hook.pdf` | One-page scenario and mission |
| `Rubric.pdf` | Student-facing assessment rubric |
| `DATA/README.md` | Data dictionary, source, download instructions |
| `DATA/VirginiaFlu.csv` | *Add this CSV from the original project; link provided below* |
| `SCRIPTS/starter_notebook.ipynb` | Guided exercises and partially completed Python |
| `SUPPLEMENTAL_MATERIALS/Influenza_Explainer.pdf` | Accessible public-health explainer; print this |
| `SUPPLEMENTAL_MATERIALS/Forecasting_Technical_Guide.pdf` | Technical guide to baselines, SARIMA, evaluation; print this |
| `SUPPLEMENTAL_MATERIALS/REFERENCES.md` | Sources in IEEE style |
| `requirements.txt` | Python dependencies |
| `LICENSE` | MIT license for original case-study content/code |

## Download the dataset

The source dataset is **`Data/VirginiaFlu.csv`** in the original group project: [download the exact CSV here](https://github.com/emmchung/DS-Project-2/raw/refs/heads/main/Data/VirginiaFlu.csv). Save it as `DATA/VirginiaFlu.csv` in this case-study repository. Alternatively, if the dataset isn't present locally, the notebook can read the source CSV directly from its public URL when internet access is available.

The original data came from [CDC FluView](https://www.cdc.gov/fluview/) and contain 522 weekly Virginia observations across ten flu seasons (2016–17 to 2025–26). The outcome `percent_positive` is reported in **percentage points**.

## How to start

1. Download the whole repo (Code → Download ZIP), or clone it.
2. Open a terminal in its root folder; run `python -m pip install -r requirements.txt`.
3. Open `SCRIPTS/starter_notebook.ipynb` in VS Code or Jupyter.
4. Run the notebook top-to-bottom and complete the sections labelled **YOUR TASK**.
5. Submit a **2–3 page report and completed notebook**, following `Rubric.pdf`.

## Project design

The historical project trained on 2016–17 through 2023–24 and tested on 2024–25 and 2025–26. It compared a 52-week seasonal-naïve baseline with SARIMA (1,0,1) × (0,1,1,52). Students use the **fixed model configuration** for an accessible introduction rather than repeating a full parameter search.

**Original group's reported results:** SARIMA MAE 3.895, RMSE 6.685; seasonal-naïve MAE 2.591, RMSE 4.883 (percentage points). The **simple baseline performed better** over this evaluation period. The case study emphasizes responsible model assessment rather than assuming complexity means higher accuracy.

See the original project: https://github.com/emmchung/DS-Project-2. All models in this exercise are retrospective and are **not** suitable for use as clinical forecasts.
