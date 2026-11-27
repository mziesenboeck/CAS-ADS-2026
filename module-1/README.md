# Module 1

**Conceptual Design Report (CDR): "Using data science to improve healthcare: Predicting the onset of diabetes in Pima Indians females"**

- Document: [`reports/cas-ads-m1-conceptual-design-report-2019.pdf`](reports/cas-ads-m1-conceptual-design-report-2019.pdf) (20 pages)
- Written: 22 December 2019, as the module 1 project submission
- Republished here unchanged, except that the contact details on the cover page were removed

## Summary

The report plans a data science project before the analysis starts. The goal is to predict whether a woman develops diabetes within the next five years, using the Pima Indians Diabetes dataset (768 women, 8 risk factors such as glucose, BMI and age, originally from NIDDK, via the UCI Machine Learning Repository). A second, optional goal is a simple risk-assessment website as a proof of concept.

## Contents of the report

| Chapter | What it covers |
| :--- | :--- |
| Objective | Background on diabetes, why the Pima dataset, three sub-objectives |
| Methods | Infrastructure (laptop, cloud if needed), Python tools, statistical methods |
| Data, metadata | The 8 attributes and the class variable, first look at the data |
| Data quality | Quality requirements, zeros that are physically impossible (hidden missing values) |
| Data flow | Three phases from loading to the final model, website architecture, Cookiecutter folder structure |
| Data models | Conceptual, logical and physical data model |
| Risks | Risk register with measures (domain knowledge, class imbalance, small dataset, data loss …) |
| Preliminary studies | Descriptive statistics, Mann-Whitney tests, baseline logistic regression (77 % accuracy) |
| Conclusions | Open questions: choice of metric, thresholds, dataset size |

The preliminary results in the report were computed on the data *with* the hidden missing values (zeros). The report says so itself.

## Data

The report contains no data files, only figures and tables from the analysis. The Pima Indians Diabetes dataset is publicly available and anonymised.
