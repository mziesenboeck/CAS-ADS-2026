# CAS ADS 2026

Projects and exercises for the CAS Applied Data Science 2026.

## Project structure

Folders as in [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/):

```
├── data
│   ├── external     <- data from third-party sources
│   ├── interim      <- intermediate data that has been transformed
│   ├── processed    <- the final data sets for modelling
│   └── raw          <- the original, immutable data
├── docs             <- written documentation (notes, code guides, status)
├── models           <- trained models
├── notebooks        <- Jupyter notebooks
├── references       <- data dictionaries, manuals and other explanatory material
├── reports          <- generated analysis as PDF, HTML etc.
│   └── figures      <- generated graphics and figures
├── src              <- source code (Python scripts)
└── requirements.txt <- packages needed to run the notebooks
```

Data files are not stored in the repository (see `.gitignore`).

## Data sources

- `data/raw/100233_snapshot_2026-10-03.csv`: local snapshot of 3 October 2026 of the dataset
  "Kantonaler Stromverbrauch" ([data.bs.ch, dataset 100233](https://data.bs.ch/explore/dataset/100233/)),
  Kanton Basel-Stadt, licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
  Used by `notebooks/assignment-module3.ipynb`. A snapshot, because the live dataset has had large gaps since 22 October 2026.
- Weather (MeteoSwiss) and calendar (data.bs.ch, dataset 100074) are loaded online by the notebook.
