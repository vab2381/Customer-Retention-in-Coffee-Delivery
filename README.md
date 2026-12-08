# Churn prediction for a coffee delivery service

[Русская версия](README_RU.md) · [Full Russian notebook](coffee_delivery_churn_RU.ipynb) · [English overview](coffee_delivery_churn_EN.ipynb)

## Business problem

Prioritize customers for a limited-capacity retention campaign at a coffee delivery service.

## Machine learning formulation

Binary classification at the client level. About 6% of customers have the churn label. Compare models by PR-AUC (Average Precision in code), and use precision and recall to understand the operating point.

## Data and preparation

The feature table covers 10,450 customers with four weeks of order, spending, preference, app usage, and review signals. The notebook checks missing values, skewed amounts, high-cardinality categories, and correlated features. The customer ID is excluded. A pipeline applies preprocessing and feature generation inside an 80/20 stratified evaluation design.

## Experiments

1. DummyClassifier and basic logistic regression achieved cross-validated PR-AUC of 0.0602 and 0.6517 respectively.
2. Four engineered features raised PR-AUC only to 0.6520 with all input fields. Removing selected context and taste features raised it to 0.6582.
3. Tuned C and class weights. The best cross-validated PR-AUC of 0.6748 used C=0.1 and no reweighting. Class weighting improved recall while reducing precision and PR-AUC.
4. Fit the final pipeline on the training split, tested on the holdout, and verified identical metrics after saving and reloading with joblib.

## Results

| Held-out metric | Value |
| --- | ---: |
| PR-AUC | 0.7042 |
| ROC-AUC | 0.9229 |
| Precision | 0.8750 |
| Recall | 0.4444 |
| F1 | 0.5895 |

At the reported cutoff, 88% of flagged customers belong to the positive class, and the model finds 44% of all observed churn cases.

## Practical conclusions and reproduction

Use the risk score to order the contact list. Select a cutoff or list size for the campaign budget and validate it on a more recent cohort. Use a control group to estimate incremental retention. To reproduce, supply the CSV schema described in the notebook and install pandas, scikit-learn, and joblib. The final cells create and reload `coffee_churn_pipeline.joblib`. The input data and trained artifact are excluded.
