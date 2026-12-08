# Customer Retention in Coffee Delivery

[Русская версия](README_RU.md) · [**Full analysis in Russian**](coffee_delivery_churn_RU.ipynb) · [English notebook overview](coffee_delivery_churn_EN.ipynb)

## Business objective

The project ranks coffee delivery customers by churn risk to prioritize retention outreach. The model uses activity, spending, and service experience. With relatively few churn cases, both the reliability of the contact list and the share of churners it captures matter. **PR-AUC** is the main model-selection metric.

## Held-out result

The final logistic regression uses a reduced engineered feature set, regularization parameter **C = 0.1**, and uniform class weights in the chosen configuration.

| Metric | Result |
| --- | ---: |
| PR-AUC | **0.7042** |
| ROC-AUC | 0.9229 |
| F1 | 0.5895 |
| Precision | 0.8750 |
| Recall | 0.4444 |

At the notebook's operating point, nearly nine in ten flagged customers belonged to the churn class. The model found fewer than half of all test-set churn cases, an important consideration when planning campaign coverage.

The notebooks include original saved results. Selected outputs that expose individual records or private environment details are omitted.

![Correlations among customer behavior features](results.png)

## Data and evaluation design

Each observation represents one app user. The data describe activity, orders, spending, service ratings, and preferences. EDA covers missing values, distributions and outliers, including unusually active users. The technical user identifier is excluded from the feature set. The split allocates **80% to training** and **20% to the held-out test**. Feature selection and regularization tuning take place during development.

## Experiments

1. **Logistic regression baseline.** A preprocessing pipeline establishes ranking performance with an imbalanced target. Accuracy is reported alongside metrics that describe positive-class performance.
2. **Feature engineering.** Four new variables describe spending dynamics, basket composition, and customer experience. The full set is then compared with a reduced set that omits some preference and technical categories.
3. **Tuning and final check.** Regression parameters are chosen by PR-AUC. The selected pipeline is fitted and assessed on the held-out test. The source notebook also checks that metrics match after loading the serialized pipeline.

## Interpretation

The score supports prioritization. A campaign threshold depends on available contact capacity and cost. Measuring retention value would require a separate intervention with observed outcomes for contacted and comparison groups. Source data and the serialized model are excluded.

**Tools.** pandas, scikit-learn, Matplotlib, seaborn, and joblib.

## Project materials

- [English notebook overview](coffee_delivery_churn_EN.ipynb)
