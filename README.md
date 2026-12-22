# Subscription LTV Analysis

Cohort LTV analysis for a subscription-based online-courses product: data exploration, gross and net
actual LTV by monthly cohorts, and an evaluation of whether the product should stop offering trials.

Completed as a Data Analyst test assignment.

## Key results

- **3-month net LTV** of the Jan–Mar 2025 cohorts: **34.4 / 37.3 / 37.0** per subscription.
  About **90%** of it is earned in the first month.
- **Net ≈ 92% of gross.** The main losses are provider fees (~2.2 per subscription) and refunds (~1).
- **Trials:** switching them off pays off only if **≥ 87%** of trial buyers would still buy at full price
  (95% bootstrap CI 65–123%). The upside is capped at +1.4% of cohort revenue, while the downside is larger.
  **Recommendation:** don't switch trials off blindly; run an A/B test on the affected plan.

## Repository structure

```
.
├── subscription_ltv_analysis.ipynb   # full analysis: code, outputs, findings
├── dataset.csv                       # raw payment transactions
└── README.md
```

## The task

Each row of the dataset is a raw payment transaction (charge, refund or dispute), enriched with subscription,
pricing, card and attribution details. The assignment had three parts:

1. **Data exploration:** understand how payments relate to subscriptions, which payment types exist,
   the role of one-time payments, and what "net" revenue means in this data.
2. **Actual LTV:** calculate gross and net LTV for monthly cohorts (Jan–Mar 2025) at 1-, 2- and 3-month horizons,
   including all relevant revenue streams, and justify the methodology.
3. **Bonus:** estimate how removing trials would affect the 3-month net LTV of a new cohort, and state what
   the data can and cannot tell.

## Approach

### Part 1. Data exploration
- Each row is either a **subscription payment** or a **one-time order**, never both.
- A subscription is a chain of charges: the first at `sale_price` on the start date, then renewals at
  `renewal_price`. 75% of subscriptions have a single charge, largely because long plans are paid upfront.
- **Refunds** and **disputes** are linked to their charge via `uuid`. They arrive with a delay
  (median 2 and 6 days), and disputes can be **positive** when a chargeback is reversed.
- **One-time orders** are checkout upsells (99.8% of buyers have a subscription; most buy on the start day),
  ~6% of total revenue.
- **Provider fee** is a rate, not an amount: 5.5% for cards and PayPal, 30% for App Store / Play Store.
- Data quality checks: mixed timestamp formats (fixed with `format='ISO8601'`), repeated dispute pairs,
  renewals of 2024 subscriptions, partially filled UTM fields.

### Part 2. Actual LTV
- **Cohort** = month of `date_started`; Jan–Mar 2025 (599 / 651 / 593 subscriptions).
- **Horizon** = calendar months from each subscription's start. Fixed 30/60/90-day windows were rejected:
  with monthly billing they give February an extra renewal at 1m (+1.09) and January an extra one at 3m (+2.53).
- **Gross** = all charges (subscriptions + one-time orders). Orders are attributed to the user's latest
  subscription started before the order (`merge_asof`).
- **Net** = gross + refunds + disputes (with their sign) − provider fees, computed per charge.
  Assumption: fees are not returned on refunds (impact < 0.2% of net LTV).
- **Checks:** manual recalculation of a refunded and a renewing subscription; sensitivity to the horizon
  definition and to refund/dispute dating (< 1% difference).

**Gross actual LTV**

| Cohort | 1m | 2m | 3m |
|---|---|---|---|
| 01-2025 | 34.69 | 36.49 | 37.57 |
| 02-2025 | 36.71 | 39.04 | 40.67 |
| 03-2025 | 36.41 | 38.22 | 39.99 |

**Net actual LTV**

| Cohort | 1m | 2m | 3m |
|---|---|---|---|
| 01-2025 | 31.78 | 33.45 | 34.43 |
| 02-2025 | 33.66 | 35.80 | 37.34 |
| 03-2025 | 33.72 | 35.34 | 36.97 |

### Part 3. Should we turn off trials?
- Trials are offered on **one plan only** (`week x4`, ~12% of new subscriptions), so a naive trial vs no-trial
  comparison mostly reflects plan mix. The like-for-like comparison is done **within that plan**.
- A trial subscription brings **33.19** in 3m net revenue vs **38.17** without a trial.
  **Break-even:** 33.19 / 38.17 = **87%** of trial buyers must still buy at full price.
- The no-trial group is small (n = 34), so the break-even was bootstrapped: **95% CI 65–123%**.
- Cohort impact: **+1.4%** if every trial buyer converts, **−1.9%** at 70% conversion, **−4.1%** at 50%.
- **What the data cannot tell:** conversion of visitors (only buyers are recorded), selection between groups,
  long-term behaviour. **Proposed A/B test:** randomise checkout visitors of the plan into trial vs no trial;
  primary metric is 3m net revenue **per visitor**.

## Limitations

- The fee-on-refund assumption and the missing chargeback fees are not observable in the data.
- The trial comparison relies on a small control group and is not a randomised experiment.
- LTV is calculated per subscription; per-user LTV would differ slightly for users with several subscriptions.
- A 3-month horizon understates the value of long plans and of customers who keep renewing.

## How to run

Requirements: Python 3, `pandas`, `numpy`, `matplotlib`, Jupyter.

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook subscription_ltv_analysis.ipynb
```

Keep `dataset.csv` next to the notebook and run all cells (Kernel → Restart & Run All).

## Tools

Python · pandas · NumPy · Matplotlib · Jupyter
