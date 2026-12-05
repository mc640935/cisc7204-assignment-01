# CISC7204 Assignment 01 — Data Analysis and Regression

LIU YUECHI · mc640935

This repository presents my Assignment 01 coursework: a housing-price analysis, an insurance-cost practice analysis, and the preliminary project proposal.

## Questions and methods

- Housing: how are home characteristics associated with sale prices in the King County dataset? The notebook explores missing values, correlations, boxplots, linear regression, polynomial features, and Ridge regression.
- Insurance: how do demographic and smoking variables relate to insurance charges? The practice notebook uses data cleaning, exploratory plots, regression, and held-out evaluation.

## Files

- [Housing analysis](housing_analysis.ipynb)
- [Insurance analysis](insurance_analysis.ipynb)
- [Preliminary project proposal](preliminary_project_proposal.docx)
- [Dependencies](requirements.txt)

## Results shown in the saved notebooks

In the housing notebook, the single-feature living-area model reports training R² of approximately 0.493. The held-out Ridge model reports R² of approximately 0.648; the second-order polynomial Ridge model reports approximately 0.700. These are different evaluation settings: training scores should not be treated as test performance.

In the insurance notebook, held-out Ridge R² is approximately 0.676, increasing to approximately 0.784 with polynomial features in the saved run.

## Selected visualizations

### House prices by waterfront status
![House prices by waterfront status](images/housing_waterfront.png)

### Above-ground floor area and house price
![Above-ground floor area and house price](images/housing_area.png)

These images were extracted from the submitted notebook outputs without recalculating them.

## Run locally

Use Python 3.10 or 3.11. Download this repository using Code → Download ZIP, extract it, and open a terminal in the extracted folder.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

On Windows, use `python -m venv .venv` and `.venv\Scripts\activate` instead. Open either notebook, select the environment's Python kernel, and run cells in order. The notebooks load their data online; the separate supplied housing.csv was not needed by the notebook's existing loading code and is not included.

## Sources

- Housing course data: https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DA0101EN-SkillsNetwork/labs/FinalModule_Coursera/data/kc_house_data_NaN.csv
- Housing dataset reference: https://www.kaggle.com/harlfoxem/housesalesprediction
- Insurance course data: https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DA0101EN-Coursera/medical_insurance_dataset.csv

## Limitations and next improvements

The housing sample covers King County sales in 2014–2015 and does not establish present-day prices or causal effects. Missing-value imputation occurs before the train/test split in the supplied coursework, which can leak information. A future revision should fit preprocessing within a training-only pipeline and validate on a separate sample. The supplied insurance data should not be interpreted as a clinical or insurance decision tool.

## Attribution and data access

The notebooks retain the IBM Skills Network teaching material and attribution supplied with the coursework. This repository presents coursework by LIU YUECHI (mc640935); it does not claim authorship of the teaching templates. Third-party materials remain subject to their original terms. No new license is granted for them.

The notebooks download data from the provider URLs in their code. Internet access is required. Public availability alone does not establish a dataset license; consult the original provider terms before further redistribution.

## Verification status

The supplied notebooks contain saved outputs. The portfolio packaging has been checked for notebook JSON structure, file links, image extraction, and Python script syntax where applicable. The analyses and dashboards have not been rerun during packaging; saved outputs are not evidence of a new test run. Dependency ranges are a suggested environment, not a tested lockfile.

## Portfolio

[My CISC7204 portfolio](https://mc640935.github.io/cisc7204-data-science-portfolio/)
