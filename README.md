# Predicting Customer Churn in the Telecom Industry

Data Mining course project (2026) by **Elaa Benabdallah** and **Sarra Barghouthi**.

We predict which telecom customers will churn (leave) using the IBM Watson **Telco Customer Churn** dataset
(7,043 customers, 20 predictors, 26.5% churn) and compare four classifiers: Logistic Regression, Decision Tree,
Random Forest and Naive Bayes.

## Research questions
1. Can we predict churn before it happens?
2. Which features are the most predictive?
3. Which algorithm performs best?
4. What actionable patterns exist among churners?

## Results (30% stratified hold-out, 2,113 customers, seed 42)

| Model | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.808 | 0.665 | 0.560 | 0.608 | **0.845** |
| Decision Tree (depth 5) | 0.792 | 0.610 | 0.604 | 0.607 | 0.829 |
| Random Forest (200 trees) | 0.772 | 0.553 | 0.731 | **0.630** | 0.840 |
| Naive Bayes | 0.725 | 0.489 | **0.800** | 0.607 | 0.817 |

* Logistic Regression has the best AUC and accuracy; Random Forest has the best F1 and a much higher recall
  (it finds 73% of churners vs 56%), so it is the recommended model for a retention campaign.
* Top drivers: contract type, tenure, internet service (fiber optic), payment method (electronic check), and
  add-ons such as tech support / online security.
* Month-to-month contracts churn at 42.7% vs 2.8% for two-year contracts.

See `figures/` for all plots and `results/` for the raw numbers.

## Project structure
```
data/        Telco-Customer-Churn.csv (IBM sample data)
src/         data_prep.py, eda.py, models.py, train_evaluate.py
figures/     EDA, ROC, comparison and feature-importance plots
results/     model_comparison.csv, summary.json, importances, threshold trade-off
presentation/  slides (PDF/PPTX)
```

## Run it
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python src/train_evaluate.py
```

## Method
1. `TotalCharges` has 11 blanks, all customers with tenure 0 -> set to 0 (no rows dropped).
2. Dropped `customerID`; `SeniorCitizen` relabelled Yes/No; `Churn` -> 0/1.
3. Boxplots show no extreme outliers, so none are removed.
4. Stratified 70/30 split. Scaling (z-score) and one-hot encoding are fitted on the training set only (inside
   scikit-learn pipelines), which avoids leakage.
5. Models evaluated at a 0.5 threshold; `results/rf_threshold_tradeoff.csv` shows how to trade precision for recall.

## Limitations
Cross-sectional data (no time dimension); no cost-sensitive tuning or cross-validation; gradient boosting or
neural nets could improve results. Findings are associations, not proof that changing a contract causes less churn.

## Data source and references
* IBM Watson Analytics, *Telco Customer Churn* (Kaggle / IBM sample data).
* Breiman, L. (2001). Random Forests. *Machine Learning*, 45(1), 5-32.
* Hosmer, D.W. & Lemeshow, S. (2000). *Applied Logistic Regression*. Wiley.
* Verbeke, W. et al. (2012). New insights into churn prediction in the telecommunication sector. *EJOR*, 218(1), 211-229.
