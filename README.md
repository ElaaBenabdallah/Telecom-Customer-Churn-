# Telecom Customer Churn Prediction

Which customers are about to leave, and what can an operator do about it?

Data Mining course project (2026) by Elaa Benabdallah and Sarra Barghouthi.
Dataset: IBM Telco Customer Churn (7,043 customers, 20 predictors, 26.5% churn).

## Key findings
- Month-to-month contracts churn at 42.7%, against 2.8% for two-year contracts.
- Churners tend to be recent customers with higher monthly charges.
- Fiber optic and electronic-check customers churn more; add-ons such as tech
  support and online security are associated with lower churn.
- Logistic Regression has the best AUC (0.845). Random Forest finds more churners
  (recall 73% vs 56%) and has the best F1 (0.630), so it is the recommended
  model when the goal is a retention campaign.
