## What predicts next-month credit card default in Taiwan?

Andre Zhang · Joshua Bajowa · Emanuel Ondoy · Walton Kunu  
SDS 326E | Draft presentation

---

## Six months of history, one October outcome

| April–September 2005 | October 2005 |
|---|---|
| 30,000 clients in Taiwan | 6,636 defaulted (22.12%) |
| Monthly repayment status, statement balances, and payments | One binary outcome per client |

We also observe each client's credit limit, age, recorded sex, education, and marital status.

[UCI Default of Credit Card Clients dataset](https://doi.org/10.24432/C55S3H)

---

## 1. If a client fell behind once, did the month matter?

![October default rates by month of the only recorded delay. Labels show client counts and bars show 95% intervals.](report_figures/delay-timing.png)

Among clients with one recorded delay, **18.7%** defaulted after an April delay and **36.0%** after a September delay. The month-by-month pattern was uneven.

---

## The most recent delay still mattered after adjustment

| Comparison | Adjusted odds ratio for October default | 95% interval |
|---|---:|---:|
| One delayed month vs. none, all clients | 3.09 | 2.85–3.34 |
| Last delay in September vs. April, clients with a delay | 2.66 | 2.10–3.37 |

Both models account for credit limit and demographics. The timing model also accounts for the number of delayed months. All 514 clients whose last delay was in April had exactly one delayed month, which limits direct comparisons at higher frequencies.

---

## 2. How much prediction do financial records add?

Three logistic regressions, evaluated on the same five held-out folds.

| Information available | ROC-AUC ↑ | Log loss ↓ | Average precision ↑ |
|---|---:|---:|---:|
| Demographics | 0.556 | 0.525 | 0.253 |
| Financial history | 0.771 | 0.435 | 0.544 |
| Both | 0.774 | 0.434 | 0.547 |

Financial history includes the credit limit and all six months of delays, bills, and payments. Adding this history to demographics raised AUC by **0.218**. Adding demographics to financial history raised it by **0.003**.

---

## The financial models achieved similar precision at a given recall

![Held-out precision-recall curves for the three models. The horizontal dashed line marks the 22.12% default prevalence.](report_figures/precision-recall.png)

At a given recall, higher precision means a larger share of flagged clients actually defaulted. The two financial models achieved similar precision across most of the curve.

---

## 3. Do balance and payment patterns form distinct groups?

![Two k-means groups in a sample of 1,500 clients. Both axes show six-month averages as percentages of the credit limit on transformed scales.](report_figures/balance-profiles.png)

Two groups had the highest mean silhouette (**0.55** across candidates with two to five groups). Refitting on 20 half-samples reproduced **99.87%** of omitted clients' assignments at the median. We formed the groups using balances and payments alone.

---

## Large balance differences corresponded to a small default-rate gap

| Profile | Clients | Median balance / limit | Median payment / limit | October default |
|---|---:|---:|---:|---:|
| Lower balance | 9,927 | 1.17% | 0.63% | 20.63% |
| Higher balance | 20,073 | 55.82% | 3.58% | 22.86% |

The default-rate gap was **2.2 percentage points**. The groups capture substantial differences in how clients used their credit, while roughly one in five clients in either group defaulted.

---

## What can six months of records tell us?

- **Timing:** A September delay was associated with higher October default odds than an April delay, accounting for delay frequency and client characteristics.
- **Prediction:** Financial history supplied most of the predictive gain. Demographics added little once monthly account records were available.
- **Profiles:** Average balances and payments produced stable groups with similar default rates.

All outcomes come from one month in Taiwan. A later cohort would let us test whether the model's probabilities remain accurate over time.
