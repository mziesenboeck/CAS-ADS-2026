# CAS ADS 2026

Course material and projects from the CAS Applied Data Science 2026.
One folder per module and one folder for the final project. Each folder has its own README.

Author: Michael Ziesenböck

Website with the story behind the modules: <https://mziesenboeck.github.io/CAS-ADS-2026/>

## Repository structure

```
├── module-1/          <- Module 1: Conceptual Design Report (PDF)
├── module-2/          <- Module 2: exploratory data analysis (notebook, poster)
├── module-3/          <- Module 3: Machine Learning, project "Electricity consumption Basel-Stadt"
├── module-4/          <- Module 4
├── module-5/          <- Module 5
├── module-6/          <- Module 6
├── final-project/     <- Final project
├── .gitignore
├── LICENSE
└── README.md
```

## Contents

| Folder | Content | Status |
| :--- | :--- | :--- |
| [module-1](module-1/) | Conceptual Design Report: predicting the onset of diabetes (Pima Indians Diabetes dataset) | submitted December 2019 |
| [module-2](module-2/) | Exploratory data analysis and hypothesis tests on the Pima Indians Diabetes dataset (notebook, poster) | submitted December 2019 |
| [module-3](module-3/) | Day-ahead forecast of the hourly electricity consumption of Basel-Stadt (linear regression, XGBoost, PCA, k-means) | done, presented on 4 Nov 2026 |
| [module-4](module-4/) | – | no material yet |
| [module-5](module-5/) | – | no material yet |
| [module-6](module-6/) | – | no material yet |
| [final-project](final-project/) | – | not started |

## Getting started

Requires Python 3.12 or newer and Git.

```bash
git clone https://github.com/mziesenboeck/CAS-ADS-2026.git
cd CAS-ADS-2026/module-3
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
jupyter notebook notebooks/assignment-module3.ipynb
```

A module folder with code lists its packages in its own `requirements.txt` and explains in its README how to run it.

## Conventions

- Projects with code follow the [Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org/) layout
  (`data/`, `notebooks/`, `docs/`, `reports/`, `src/` …), see [module-3](module-3/).
- Data files are not stored in the repository (see `.gitignore`). Exceptions are listed in the module README together with source and licence.

## Data and licences

Code and texts in this repository are licensed under the [MIT License](LICENSE).

Third-party data keeps its own licence. Data sources and their licences are listed in the README of each module.

## Questions

Please open an [issue](https://github.com/mziesenboeck/CAS-ADS-2026/issues) in this repository.
