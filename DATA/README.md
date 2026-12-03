# Virginia influenza data

**Source:** CDC FluView clinical laboratory influenza surveillance, Virginia, 2016–17 through 2025–26, obtained and prepared in [the original DS 4002 project](https://github.com/emmchung/DS-Project-2). Data is aggregate laboratory surveillance data, without person-level identifiers.

**Dataset:** [Download VirginiaFlu.csv](https://github.com/emmchung/DS-Project-2/raw/refs/heads/main/Data/VirginiaFlu.csv). Place it in this folder as `VirginiaFlu.csv`, or allow the starter notebook to read the identical CSV from the original repository over the internet.

**Columns in the source CSV**

| Column | Meaning |
|---|---|
| year, week | Calendar surveillance year and week |
| total_specimens | Count of clinical specimens tested |
| total_a, total_b | Counts testing positive for influenza A and B |
| percent_positive | Percent of tested specimens positive for influenza (outcome) |
| percent_a, percent_b | Influenza A and B positivity percentages |
| season | Influenza season, e.g., 2016-2017 |
| week_start | Start date of surveillance week (Sunday) |
| year_week | Year/week label |
| week_index | Sequence number across all weeks |
| season_week | Week sequence within the influenza season |

Data contain 522 weekly rows, from 2016-10-02 to 2026-09-27, covering 10 seasons; the original analysis used the first 417 rows for training and final 105 for testing. The `percent_positive` values are percentages (e.g. 12.45 means 12.45%, **not** 0.1245). There can be seasonal irregularities (53-week years). The exercise approximates yearly seasonality as 52 weeks.

**Limitations:** Changes in laboratory participation, testing behavior, and specimen selection can alter positivity independently of underlying community disease levels. These are not clinical diagnoses or population prevalence estimates. CDC is not responsible for the adaptation or its interpretation.
