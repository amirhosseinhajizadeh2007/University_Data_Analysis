# University Data Analysis

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white) ![Project](https://img.shields.io/badge/Focus-regression-blue) ![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

An exploratory and predictive notebook project using university-level indicators. It demonstrates loading data with a non-default text encoding, preparing features, fitting a Random Forest regressor, and evaluating predictions.

## Project overview

University.csv is read using cp1252 encoding because it contains characters outside UTF-8. Confirm the target field and its meaning in the notebook before interpreting the analysis.

## Workflow

The notebook inspects the table, prepares features and target, splits records, fits RandomForestRegressor, and evaluates with R². Re-run it before quoting any metric.

## Repository contents

- University_Data_Analysis.ipynb — data inspection, regression, and evaluation.
- University.csv — project dataset.
- requirements.txt — Python dependencies.
- .gitignore — local and generated files.

## Run locally

Create a Python 3 virtual environment, install the project dependencies, and launch Jupyter from the repository directory:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open University_Data_Analysis.ipynb and run the cells in order. 

## Tools

Python, Jupyter, pandas, NumPy, Matplotlib, Seaborn, and scikit-learn.

## Data and limitations

A model score does not establish causal effects or ranking quality. Check dataset source, privacy implications, and reuse terms before redistribution; confirm target meaning before drawing conclusions.

## License

Original code and documentation in this repository are available under the MIT License. Datasets, PDFs, and other third-party material remain subject to their own terms. See [LICENSE](LICENSE).

## Author

AmirHossein HajiZadeh
