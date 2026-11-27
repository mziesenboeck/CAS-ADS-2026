# Module 3: Machine Learning

Project: **day-ahead forecast of the hourly electricity consumption of Kanton Basel-Stadt.**

Question: how well can the consumption of the next day be predicted hour by hour from calendar, weather and the consumption of the previous week?

- Notebook: [`notebooks/assignment-module3.ipynb`](notebooks/assignment-module3.ipynb)
  (presentation section first, then the full analysis)
- View with working table of contents links:
  [nbviewer](https://nbviewer.org/github/mziesenboeck/CAS-ADS-2026/blob/main/module-3/notebooks/assignment-module3.ipynb)
- Presented on 4 November 2026

## Methods

- Data cleaning: quarter-hours to hours, weather to the hourly grid, local time vs UTC
- Exploration: descriptive statistics, PCA of the daily profiles, k-means clustering of the days
- Models: naive baseline (same hour last week), linear regression, XGBoost
- Split: training 2015–2023, validation 2024, test 1 Jan 2025 – 29 Sep 2026 (test used once)

## Results (test period)

| Model | MAE (MWh) | RMSE (MWh) |
| :--- | ---: | ---: |
| Naive baseline | 7.2 | 10.8 |
| Linear regression | 7.3 | 8.8 |
| XGBoost | 3.6 | 4.9 |

Details, limitations and lessons learned are in chapter 5 of the notebook.

## How to run

```bash
cd module-3
pip install -r requirements.txt jupyter
jupyter notebook notebooks/assignment-module3.ipynb
```

- Run the notebook from the `notebooks/` folder; it reads `../data/raw/…` and `../requirements.txt`.
- Weather and calendar are loaded online, so an internet connection is needed.
- Packages and tested versions: [`requirements.txt`](requirements.txt).

## Folder structure

Folders as in [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/):

```
module-3/
├── data
│   ├── external     <- data from third-party sources
│   ├── interim      <- intermediate data that has been transformed
│   ├── processed    <- the final data sets for modelling
│   └── raw          <- the original, immutable data
├── docs             <- written documentation (notes, code guides)
├── models           <- trained models
├── notebooks        <- Jupyter notebooks
├── references       <- data dictionaries, manuals and other explanatory material
├── reports          <- generated analysis as PDF, HTML etc.
│   └── figures      <- generated graphics and figures
├── src              <- source code (Python scripts)
└── requirements.txt <- packages needed to run the notebook
```

Empty folders are kept with a `.gitkeep` file.

## Data sources

- Consumption: `data/raw/100233_snapshot_2026-10-03.csv`, snapshot of 3 October 2026 of the dataset
  "Kantonaler Stromverbrauch" ([data.bs.ch, dataset 100233](https://data.bs.ch/explore/dataset/100233/)),
  Kanton Basel-Stadt, licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
  A snapshot, because the live dataset has had large gaps since 22 October 2026.
- Weather: MeteoSwiss open data, station Basel-Binningen, loaded online by the notebook.
- Public holidays: [data.bs.ch, dataset 100074](https://data.bs.ch/explore/dataset/100074/), loaded online by the notebook.
