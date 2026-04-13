# Star Digital: Measuring Display Advertising Effectiveness

> **Causal inference applied to A/B test data to quantify ROI of online display advertising**

---

## Overview

Star Digital is a multichannel video service provider spending over $100M annually on advertising. As the company shifted its budget toward digital channels, it needed a reliable way to measure whether online display ads *causally* increase subscription purchases — not just correlate with them.

This project analyzes data from Star Digital's **randomized controlled experiment** (2012), in which ~45 million users were randomly assigned to either see Star Digital banner ads or charity placeholder ads across 6 websites. Using causal analytics and logistic regression, the analysis answers four business questions that inform budget allocation decisions.

---

## Business Questions

| # | Question |
|---|---|
| 1 | Is online advertising effective for Star Digital? |
| 2 | Does advertising frequency (more impressions) increase purchase probability? |
| 3 | Which channel drives better conversion — Sites 1–5 or Site 6? |
| 4 | Where should Star Digital allocate its advertising budget? |

---

## Key Findings

- **Advertising works:** Users exposed to ads are ~8% more likely to purchase (relative lift). The effect is positive and marginally significant (p ≈ 0.06).
- **Frequency matters:** More impressions increase conversion odds. Sites 1–5 show a ~3.5% increase in purchase odds per additional impression; Site 6 shows ~1.7%.
- **Sites 1–5 convert better per impression:** Site 6 produces only ~51% of the conversion impact of Sites 1–5, falling below the 80% cost-parity threshold.
- **Site 6 is more profitable:** Despite lower conversion impact, Site 6's lower CPM ($20 vs $25) makes it the higher-ROI channel. Recommended allocation: prioritize Site 6, use Sites 1–5 for reach and conversion reinforcement.

---

## Methods

- **Experimental design validation** — balance check via t-tests across impression variables to confirm proper randomization
- **Choice-based sample correction** — observation weights applied to recover true population-level conversion rates (0.153%)
- **Logistic regression** — multiple models estimating the effect of treatment assignment, impression frequency, and interaction terms
- **Marginal effects analysis** — regression coefficients converted to probability changes and then to revenue/profit per 1,000 impressions
- **ROI comparison** — profitability calculated using a $1,200 lifetime subscriber value and channel-specific CPM costs

---

## Repository Structure

```
star-digital-ad-effectiveness/
│
├── star_digital_analysis.ipynb   # Main analysis notebook (clean, documented)
├── star_digital.csv              # Dataset (user-level experiment data)
└── README.md
```

---

## Dataset

User-level data from Star Digital's 2012 display advertising RCT.

| Variable | Description |
|---|---|
| `purchase` | 1 = purchased subscription, 0 = did not |
| `test` | 1 = saw Star Digital ads, 0 = saw charity ads |
| `imp_1` – `imp_5` | Impressions per user on Sites 1–5 ($25 / 1k impressions) |
| `imp_6` | Impressions per user on Site 6 ($20 / 1k impressions) |

> The dataset is a **choice-based sample**: purchasers are oversampled to ~50% to improve model estimation. Observation weights are used throughout to reflect the true 0.153% population purchase rate.

*Data source: Stanford GSB Case M-347 — Star Digital (disguised)*

---

## Tech Stack

- **Python 3** — pandas, NumPy, statsmodels, matplotlib, seaborn, scipy

---

## How to Run

```bash
git clone https://github.com/<your-username>/star-digital-ad-effectiveness.git
cd star-digital-ad-effectiveness
pip install pandas numpy statsmodels matplotlib seaborn scipy
jupyter notebook star_digital_analysis.ipynb
```

---

## Context

This was a Causal Analytics capstone project completed as part of **BANA 277 – Customer & Social Analytics** at the **UC Irvine Paul Merage School of Business** (Winter 2026).

**Team:** Prathamesh Lande · Darin Lum · Audrey Luo · Vanessa Rodriguez · Heta Shah · Leo Yu
