# Module 2

**Exploratory data analysis and hypothesis tests: Pima Indians Diabetes dataset**

- Notebook: [`notebooks/assignment-module2.ipynb`](notebooks/assignment-module2.ipynb) ([view on nbviewer](https://nbviewer.org/github/mziesenboeck/CAS-ADS-2026/blob/main/module-2/notebooks/assignment-module2.ipynb)), December 2019, the module 2 submission (Python 3.7, Jupyter, Anaconda)
- Poster: [`reports/cas-ads-m2-poster-2019.pdf`](reports/cas-ads-m2-poster-2019.pdf), September 2019, one page summarising the analysis; made together with Mustafa
- Related: the [module 1 Conceptual Design Report](../module-1/) plans the same project and cites results from this notebook

## What the notebook does

1. Loads the dataset (768 women, 8 attributes, binary class "diabetes yes/no") and labels the columns
2. Descriptive statistics, class balance (500 without, 268 with diabetes), boxplots, histograms and density plots per class, pair plot, correlation heatmap
3. Normality tests (D'Agostino-Pearson) and variance tests (Levene)
4. Mann-Whitney U tests and t-tests per attribute: does it differ between the two classes?
5. Finds that zeros in glucose, blood pressure, skin fold, insulin and BMI are physically impossible (hidden missing values), and repeats the tests and a regression without them (392 rows left)
6. Reflection: what I learned about exploring data

Main finding: all eight attributes differ significantly between the classes (Mann-Whitney, with and without zeros). With the t-test, blood pressure flips from "no difference" to "difference" once the zeros are removed.

## Changes compared to the submitted versions

The notebook and the poster are republished as submitted, with these exceptions:

- Notebook: two warning messages in the outputs of cells 30 and 32 were removed, because they showed a local file path. The plots in these cells are unchanged.
- Notebook: one note in the observations of cell 11 was reworded neutrally.
- Poster: the same observation was reworded ("17 times pregnant: possible outlier"), and the file's metadata was removed.

The original notebook is in the repository [geeshirtCAS](https://github.com/mziesenboeck/geeshirtCAS/blob/master/notebooks/assignment-module2.ipynb).

The portrait photos in the poster's "Context" box come from the original 2019 poster; their source is not stated on it.

## Running the notebook

The notebook is a historical document and does not run cleanly from top to bottom with current packages:

- Cell 10 fails (`pandas.table` no longer exists)
- Cells 40 and 62 contain plain text in code cells

Packages used: numpy, pandas, scipy, matplotlib, seaborn.

## Data

The data file is **not** included in this repository, because its licence is unclear: the UCI Machine Learning Repository has withdrawn the dataset.

To run the notebook, save the data as `notebooks/pima-indians-diabetes-from-archives.csv` (same folder as the notebook):

- 768 rows, 9 columns in this order, **no header row**: preg, plas, pres, skin, insu, mass, pedi, age, class
- A copy is available on [Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database). That copy has a header row; delete the first line.
- The R package [mlbench](https://rdrr.io/cran/mlbench/man/PimaIndiansDiabetes.html) also contains the data (`PimaIndiansDiabetes`).

The original description of the dataset (source, attributes, past usage) is in [`references/pima-indians-diabetes-metadata.txt`](references/pima-indians-diabetes-metadata.txt), with my column labels from 2019 at the end.

Original owner of the data: National Institute of Diabetes and Digestive and Kidney Diseases (NIDDK). Source publication: Smith, J. W., Everhart, J. E., Dickson, W. C., Knowler, W. C., & Johannes, R. S. (1988). Using the ADAP learning algorithm to forecast the onset of diabetes mellitus. *Proceedings of the Symposium on Computer Applications and Medical Care*, 261–265.
