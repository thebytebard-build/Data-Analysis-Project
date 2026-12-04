# 💳 Stripe Card Fraud Loss Analysis

## 📸 Dashboard Preview

![Dashboard page 1](images/dashboard_1_problem.png)
![Dashboard page 2](images/dashboard_2_when_fraud_happens.png)
![Dashboard page 3](images/dashboard_3_rules_and_tiers.png)
![Dashboard page 4](images/dashboard_4_patterns_hold.png)

## 📊 Project Overview

This project analyzes 1.85 million card payments (January 2019 to December 2020) to find where fraud money is lost and which simple rules can stop most of it.

It includes a Python notebook, a 15-page PDF report and an interactive Tableau dashboard.

The analysis helps the Head of Risk understand fraud by amount, time of day, spend category and time period, before any fraud check is changed.

## 🎯 Objectives

* Find where the fraud money is lost
* Understand what fraud payments look like
* Test which patterns are real and hold in both time periods
* Build simple rules that stop the most fraud and disturb the fewest genuine customers

## 🛠️ Tools & Technologies

* Python (pandas, numpy, matplotlib, scipy)
* Google Colab
* Tableau Public
* Statistical tests (Chi-square, Cramér's V, Mann-Whitney U, 95% confidence intervals)

## 📌 Key Metrics

* Total Payments: 1,852,394
* Fraud Payments: 9,651 (0.52%)
* Fraud Loss Rate: 3.95% ($5.12M of $129.79M)
* Average Fraud Payment: $530.66 (genuine payment: $67.65)

## 📈 Project Features

* Data quality checks and a cleaning log
* New columns such as night flag, online flag, distance from home and amount bands
* 8 hypotheses (H1 to H8) written before the analysis and tested with statistics
* Simulation of 6 fraud rules (A to F) with the cost to genuine customers
* Three-tier rule recommendation with monthly impact
* 4-page interactive Tableau dashboard with filters
* 15-page PDF report with a one-page summary

## 🔍 Key Insights

* Amount is the strongest signal: payments of $200 and above are 4.71% of payments but hold 98.82% of fraud dollars
* Night is the second signal: payments from 10 pm to 4 am are 23.48% of payments but hold 84.48% of fraud dollars
* Night payments of $200 and above are only 1.36% of payments, but hold 83.49% of fraud dollars
* Four spend categories (shopping_net, misc_net, shopping_pos, grocery_pos) hold 93.4% of fraud dollars from 30.9% of payments
* The patterns hold in both time periods
* Distance from home, age, weekday and month do not help find fraud

## ✅ Recommendation: Three-Tier Rules

| Tier | Rule | Fraud dollars stopped | Genuine payments affected (per month) |
|---|---|---|---|
| 1 | Strict check on night payments of $500 and above | 69.62% | about 156 |
| 2 | Lighter check on night payments of $200 to $499.99 | 13.87% | about 633 |
| 3 | Monitor payments of $200 and above in the four categories (daytime) | 14.48% | about 1,393 |
| All | All three tiers together | 97.98% | about 2,181 (2.84%) |

Start with Tier 1 as a pilot and measure the real customer cost.

## ⚠️ Limitations

* The rules were chosen on the same data they were tested on, although they held in both periods
* The second period is only about 6 months
* The results are a best case, because every flagged fraud payment is assumed stopped
* The results show patterns, not causes

## 🔗 Project Links

* Report (PDF): [report/NL_Stripe.pdf](report/NL_Stripe.pdf)
* Python Notebook: [notebook/NL_Stripe.ipynb](notebook/NL_Stripe.ipynb)
* Google Colab: ADD YOUR COLAB LINK HERE
* Tableau Public Dashboard: ADD YOUR TABLEAU PUBLIC LINK HERE

## 📁 Repository Structure

```
├── README.md
├── notebook/
│   └── NL_Stripe.ipynb
├── report/
│   └── NL_Stripe.pdf
└── images/
    ├── dashboard_1_problem.png
    ├── dashboard_2_when_fraud_happens.png
    ├── dashboard_3_rules_and_tiers.png
    └── dashboard_4_patterns_hold.png
```
