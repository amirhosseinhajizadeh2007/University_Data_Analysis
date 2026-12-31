# University Data Analysis

## Overview
Exploratory and predictive analysis of university-level indicators. The notebook includes a regression workflow using `RandomForestRegressor` and R² evaluation. Check its data dictionary to confirm the target field and interpretation before comparing results.

## Data and workflow
`University.csv` is read using `cp1252` encoding because it contains characters outside UTF-8. The notebook loads and inspects the table, prepares features and target, splits data, fits a random-forest regressor, and evaluates predictions. Model association does not establish ranking quality or causal effects by itself.

## Files and use
`University_Data_Analysis.ipynb`, `University.csv`, and `requirements.txt`. Install dependencies and open the notebook in Jupyter; retain `cp1252` when loading the CSV.

## Timeline
Notebook first local date: **2026-02-27**; CSV timestamp: **2026-01-07**. Notebook preparation edits were made **2026-12-31**. Verify data provenance and license before publishing.
