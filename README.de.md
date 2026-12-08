# Loan Default Modeling

[English](README.md) · **Deutsch**

Vorhersage von Kreditausfällen mit Modellvergleich und Interpretation über SHAP.

## Aufbau

```text
data/        Rohdaten plus modellfertige Feature-Matrizen, Zielvariablen und Metadaten
notebooks/   Analyse- und Modellierungsschritte
outputs/     erzeugte Abbildungen, Modelle, Metriken, Tabellen und Erklärungsartefakte
```

Die erzeugten Dateien sind nach Art sortiert:

```text
data/logistic/            Feature-Matrizen für die logistische Regression
data/xgboost/             Feature-Matrizen für XGBoost
data/targets/             Zielvektoren für Training und Test
data/metadata/            Metadaten der Vorverarbeitung
outputs/metrics/          CV-Ergebnisse, Schwellenwerte und Auswertungen
outputs/tables/           Übersichtstabellen der Analyse
outputs/models/           trainierte Modelldateien
outputs/figures/          Abbildungen zu EDA, Modellen, Vergleich, SHAP und Robustheit
outputs/explainability/   SHAP-Tabellen und Erklärungsartefakte
```

Das finale Training nutzt die vorverarbeiteten Feature-Matrizen für Training und Test in `data/logistic/` und `data/xgboost/`, zusammen mit den passenden Zielvektoren in `data/targets/`.

## Reihenfolge

In dieser Reihenfolge ausführen:

1. `notebooks/eda_loan_default.ipynb`
2. `notebooks/preprocessing_loan_default.ipynb`
3. `notebooks/logistic_regression_loan_default.ipynb`
4. `notebooks/xgboost_loan_default.ipynb`
5. `notebooks/results_figures_model_performance.ipynb`
6. `notebooks/shap_xgboost_loan_default.ipynb`
7. `notebooks/shap_stability_analysis.ipynb`
8. `notebooks/robustness_loan_default.ipynb`

## Einrichtung

```bash
python -m venv .venv
pip install -r requirements.txt
jupyter lab
```

Den Rohdatensatz hier ablegen:

```text
data/Loan_Default.csv
```

Quelle des Datensatzes:

[Loan Default Dataset auf Kaggle](https://www.kaggle.com/datasets/yasserh/loan-default-dataset)
