# OTT Subscription Churn Analysis (SQL + Python)

Finding **who** is cancelling an OTT streaming subscription, **why**, and **which active customers to save first**, using SQL on a SQLite database and Python (Pandas, Matplotlib, Seaborn).

📓 **Notebook:** [`ott_churn_analysis.ipynb`](ott_churn_analysis.ipynb) &nbsp;|&nbsp; 📄 **Report:** [`Churn_Analysis_Report.pdf`](report/Churn_Analysis_Report.pdf)

---

## Key results

| KPI | Value |
|---|---|
| Churn rate | **28.6%** (6 of 21 customers) |
| Retention rate | **71.4%** |
| Customers with an escalated complaint | **23.8%** (5 of 21) |
| Churn among customers with an escalation | **100%** (5 of 5), vs 6% for the rest |
| ARPU (average monthly charge) | 18.85 (median 13.99) |
| Average tenure | 1,355 days |
| Monthly revenue lost to churn | 73.94 |
| Monthly revenue at risk (active, medium/high churn score) | 34.98 |

## Key findings

1. **Complaints are the clearest warning sign.** All 6 churned customers had complained; all 5 with an escalated complaint left, a median of **17.5 days** after their last complaint.
2. **Referral and monthly-contract customers churn most.** Referral: 83% vs 0% for organic sign-ups. Monthly contracts: 56% vs 8% for annual.
3. **Basic-plan customers churn about 4x more than Premium** (60% vs 14%).
4. **September** had the most cancellations; the top reason was switching to a competitor.

![Escalation vs churn](images/escalation_vs_churn.png)

![Churn by contract and channel](images/churn_by_contract_and_channel.png)

![Churn by plan](images/churn_by_plan.png)

![Monthly churn trend](images/monthly_churn_trend.png)

## Recommendations

- Treat an escalated complaint as a churn alert: resolve it within two weeks and follow up with a retention offer.
- Move monthly customers to annual plans with a first-renewal discount.
- Review the referral programme (onboarding, or rewards only after a few paid months).
- Contact the two medium-risk active customers now.

## Approach

1. **Inspect in SQL.** Found that joining support tickets directly duplicated customers (21 rows → 23).
2. **Fix in SQL.** A CTE with the `ROW_NUMBER()` window function rolls tickets up to one row per customer; `CASE` builds the churn flag and risk tier.
3. **Clean in Pandas.** Standardised gender and channel labels, filled missing countries from the state, converted dates.
4. **Feature engineering.** Tenure (with a fixed as-of date for reproducibility), age group, revenue to date, lost revenue.
5. **Analyse.** KPIs, churn by plan, contract, channel, state and age group, escalation vs churn, and a watchlist of at-risk active customers.
6. **Visualise.** Six charts saved to `images/`.

## Repository contents

```
├── ott_churn_analysis.ipynb        Full analysis, with outputs
├── data/
│   ├── customer_churn.db           SQLite database (3 tables)
│   ├── customers.csv               Same tables exported as CSV
│   ├── subscriptions.csv
│   └── support_tickets.csv
├── output/
│   └── churn_customer_level.csv    Cleaned, one row per customer
├── images/                         Charts
├── report/
│   └── Churn_Analysis_Report.pdf   2-page summary report
└── requirements.txt
```

## How to run

**Google Colab:** open the notebook in Colab, upload `data/customer_churn.db` using the file panel, then click **Runtime → Run all**.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook ott_churn_analysis.ipynb
```

## Limitations

- Only 21 customers, so the findings are directions to test rather than proof.
- Channel, contract and plan overlap, so their separate effects can't be told apart with this data.
- The churn score in the data separates churned and active customers perfectly, which suggests it was assigned after the fact.
- Revenue is in the dataset's own currency units.

## Data source

The dataset comes from Rishabh Mishra's public churn-analysis tutorial. The SQL, cleaning, analysis, charts and report in this repository are my own.
