
# Customer Churn Analysis

A data analysis and machine learning project that identifies which customers are likely to cancel their subscription — and what's driving it — so retention efforts can be targeted before they leave.

## Business Question

The retention team wants to know: what does a customer who's about to churn look like, and can we flag them early enough to do something about it?

## What This Project Does

1. **Cleans raw data** — handles duplicate rows, missing values, inconsistent text formatting, and invalid entries in a 4,000+ row customer export (see [Data Cleaning](#data-cleaning) below).
2. **Explores churn patterns** — overall churn rate, churn by contract type, by tenure, and by support/payment behavior.
3. **Builds a classification model** (Random Forest) to predict churn probability per customer, with feature importance to explain *why*.
4. **Translates findings into action** — concrete retention recommendations, not just a model score.

## Files

| File | Description |
|---|---|
| `churn_analysis.ipynb` | Main analysis notebook — cleaning, EDA, model, findings |
| `raw_customer_data.csv` | Raw input data (intentionally messy, mirrors a real CRM export) |
| `clean_customer_data.csv` | Output of the cleaning step |
| `chart_*.png` | Exported chart images |

## Tools Used

Python · Pandas · NumPy · Matplotlib · Scikit-learn (Random Forest)

## Data Cleaning

The raw data was generated with deliberate, realistic data quality issues:

- 28 exact duplicate rows
- Missing values in `age`, `monthly_charges`, and `has_tech_support`
- Inconsistent text casing/spacing in `contract_type` (e.g. `"MONTH-TO-MONTH"`, `" One Year"`)
- Invalid entries: negative ages, a tenure value of 999 months

Each issue is identified and resolved with a documented reason in the notebook.

## Key Findings

- **Month-to-month customers churn roughly 2x more** than two-year contract holders (32.3% vs. 15.8%).
- **The first 12 months are the highest-risk window** for churn — risk drops noticeably after that.
- **Support tickets and late payments both correlate with churn**, making them useful low-cost early-warning signals.
- The model reaches a **ROC-AUC of ~0.65** — a realistic, honest baseline (not inflated) that meaningfully outperforms guessing and is useful for ranking customers by risk, though there's clear room to improve with richer usage/engagement data.

## Note on the Data

This dataset is synthetically generated for portfolio/practice purposes (not real company data), but is structured to mirror what a real customer/CRM export looks like, including realistic churn rates and messiness — the cleaning, analysis, and modeling techniques are the same ones used on real data.

## Author

Vijayasubramanya H M — [LinkedIn](https://www.linkedin.com/in/vijayasubramanyahm-dataanalyst) · [GitHub](https://github.com/vijayasubramaya21)
