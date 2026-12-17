# Predicting Solar PV Installation Cost in New York

Dataset: NYSERDA *Solar Electric Programs Reported: Beginning 2000* (data.ny.gov)

## Notebooks (run in this order)
| # | Notebook | Input | Output |
|---|---|---|---|
| 1 | `notebooks/01_data_understanding.ipynb` | raw CSV | `reports/data_dictionary.csv`, list of issues |
| 2 | `notebooks/02_data_cleaning_preprocessing.ipynb` | raw CSV | `data/processed/solar_clean.csv`, `reports/outlier_report.csv` |
| 3 | `notebooks/03_eda.ipynb` | `solar_clean.csv` | figures in `reports/figures/` |

## Setup
```bash
pip install -r requirements.txt
```
Download the CSV into `data/raw/` (keep the default file name):
https://data.ny.gov/api/views/3x8r-34rs/rows.csv?accessType=DOWNLOAD

Notebooks 1 and 2 only need the raw CSV, so they can be worked on at the same time. Notebook 3 needs the file created by notebook 2: run notebook 2 once on your machine first.

## Git rules
- One notebook per person: only edit your own file.
- Branch name `feature/<name>-<notebook>`, then open a Pull Request into `main`.
- Data, outputs and figures are generated locally; the CSV files are not committed.
