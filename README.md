# Customer Churn Model

Predicts which telecom customers will cancel, explains why, and shows how a retention team can use the scores. Built on 7,043 customers with a 26.5% churn rate.

**Tools:** Python, pandas, scikit-learn, matplotlib · **Notebook:** [`customer_churn_model.ipynb`](customer_churn_model.ipynb)

## Results

| Model | CV ROC AUC | Test ROC AUC |
|---|---|---|
| **Logistic regression** | **0.846** | **0.842** |
| Gradient boosting | 0.845 | 0.841 |

Logistic regression was chosen: it matches gradient boosting while staying explainable.

- Contacting the **riskiest 30%** of customers reaches **65% of churners**.
- Lowering the decision threshold from 0.5 to 0.35 raises recall from **55% to 70%**, because a retention offer costs less than a lost customer.

![Model performance](images/model_performance.png)

## What drives churn

| Segment | Churn rate |
|---|---|
| Month-to-month contract | 43% |
| One-year contract | 11% |
| Two-year contract | 3% |
| First 6 months of tenure | 53% |
| 4+ years of tenure | 10% |
| Fibre optic internet | 42% |
| Electronic check payment | 45% |

![Churn drivers](images/churn_drivers.png)

## Recommendations

1. Offer month-to-month customers a discount to move to annual contracts.
2. Focus onboarding and check-ins on the first six months.
3. Investigate pricing and service quality on fibre optic plans.
4. Use the model's scores to prioritise a retention call list each month.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook customer_churn_model.ipynb
```

**Data source:** [IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d).
