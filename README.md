# Loan Default Modeling

Loan-default prediction with model comparison and SHAP interpretation.

## Project Layout

```text
data/        local raw datasets, ignored by git
notebooks/   analysis and modeling steps
outputs/     generated figures, models, and processed data
```

Generated outputs are grouped by artifact type:

```text
outputs/data/             processed feature matrices and targets
outputs/metrics/          CV results, thresholds, and evaluation summaries
outputs/tables/           analysis summary tables
outputs/models/           trained model files
outputs/figures/          EDA, model, comparison, SHAP, and robustness plots
outputs/metadata/         preprocessing metadata
outputs/explainability/   SHAP tables and explanation artifacts
```

## Run Order

Run in this order:

1. `notebooks/eda_loan_default.ipynb`
2. `notebooks/preprocessing_loan_default.ipynb`
3. `notebooks/logistic_regression_loan_default.ipynb`
4. `notebooks/xgboost_loan_default.ipynb`
5. `notebooks/results_figures_model_performance.ipynb`
6. `notebooks/shap_xgboost_loan_default.ipynb`
7. `notebooks/shap_stability_analysis.ipynb`
8. `notebooks/robustness_loan_default.ipynb`

## Setup

```bash
python -m venv .venv
pip install -r requirements.txt
jupyter lab
```

Place the raw dataset at:

```text
data/Loan_Default.csv
```

Dataset source:

[Loan Default Dataset on Kaggle](https://www.kaggle.com/datasets/yasserh/loan-default-dataset)
