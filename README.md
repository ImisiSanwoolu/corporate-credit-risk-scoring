# Corporate Credit & Fundamental Risk Scoring Model

A transparent, rule-based fundamental credit-risk screening framework applied to **4,668 BSE/NSE-listed Indian equities** (isolating **4,039 non-financial corporates**). The model combines solvency, cash-flow quality, distress, governance, and fundamental momentum signals into an interpretable **0–5 risk score** and **3-tier credit rating** to flag balance-sheet distress before capital is deployed. Every modeling choice, edge-case fix, and data-quality limitation is audited and reproducible inside a single end-to-end Jupyter notebook.

---

## Key Findings (Executive Summary)

Higher Risk Consistently Means Lower Returns: Typical future returns drop steadily as a company's risk tier rises—from +0.06% for Low Risk firms (3,095 companies) to -2.42% for Moderate Risk (677), down to -5.98% for High Risk (267). That is a statistically reliable 6.04 percentage-point gap between the safest and riskiest groups.

Works Across Every Company Size: The same pattern holds whether you look at tiny, mid-sized, or large companies—Low Risk firms outperform High Risk firms in every bracket:






- **Monotonic Risk Separation:** Forward median returns decline steadily across tiers: **+0.06%** (`Low Risk 0–1`, n = 3,095) → **-2.42%** (`Moderate Risk 2`, n = 677) → **-5.98%** (`High Risk 3–5`, n = 267) — a **6.04 percentage-point** Low-vs-High spread (Mann-Whitney *p* = 4.73 × 10⁻⁴¹).
- **Consistent Across Company Sizes:** Risk separation holds strictly monotonically within every market-cap bucket:
  - **Micro-cap (`under ₹100 Cr`):** `-2.61%` (n = 964) → `-3.03%` (n = 379) → `-6.23%` (n = 180)
  - **Small-cap (`₹100–1,000 Cr`):** `-0.45%` (n = 994) → `-1.28%` (n = 204) → `-5.28%` (n = 70)
  - **Mid/Large-cap (`₹1,000 Cr+`):** `+2.68%` (n = 1,137) → `+0.10%` (n = 94) → `-6.95%` (n = 17)
- **Every Individual Warning Sign Adds Value: On its own, avoiding each of the 5 risk flags led to better typical returns:** (`flag = 0` minus `flag = 1` median forward return):
  - **Heavy Debt / Insolvency & Weak Coverage:** **+5.68 pp** (`11.34%` triggered, n = 458)
  - **Distress Zone (`Altman Z < 1.8`):** **+5.47 pp** (`9.58%` triggered, n = 387)
  - **Pledged Shares (`> 25%`):** **+3.17 pp** (`5.57%` triggered, n = 225)
  - **Weak Fundamentals (`Piotroski ≤ 3`):** **+2.34 pp** (`20.20%` triggered, n = 816)
  - **Negative Operating Cash Flow (`CFO < 0`):** **+1.02 pp** (`33.40%` triggered, n = 1,349)
- **Highest-Risk Industries (30+ companies, vs. 23.4% universe average):** **Textiles - Cotton/Blended (`41.4%`)**, **Construction (`36.8%`)**, and **Entertainment / Electronic Media Software (`36.3%`)**.

---

## Visual Highlights

![Corporate Credit Risk Tier vs. Median Forward Return](charts/01_risk_tier_returns.png)
*Median forward returns step down monotonically from Low Risk (+0.06%) to High Risk (-5.98%), a 6.04 percentage-point spread across 4,039 non-financial corporates.*

![Prevalence of Individual Credit & Fundamental Risk Flags](charts/02_risk_flag_prevalence.png)
*One in three non-financial corporates reports negative operating cash flow, while high-leverage/insolvency and Altman Z distress affect ~10–11% of the universe.*

![Top 10 Riskiest Industries (30+ Companies)](charts/03_top_risky_industries.png)
*Capital-intensive and working-capital-heavy industries show the highest share of companies triggering 2+ risk flags compared to the 23.4% corporate universe average.*

---

## Methodology & Data Integrity Decisions

1. **7-File One-to-One Merge (`4,668` exact keys):** Merged `Annual_P_L_1_final.csv`, `Balance_Sheet_final.csv`, `cash_flow_statments_final.csv`, `ratios_1_final.csv`, `other_metrics_final.csv`, `price_final.csv`, and `t1_prices.csv` using `how="inner"` and `validate="one_to_one"` on `join_key` (100% overlap, zero duplicates, 17 purposeful columns; see [dataset/DATASET_README.md](dataset/DATASET_README.md) for source documentation).
2. **Separating Bank & Finance Firms:** Excluded **628 Bank & Finance companies** (`13.45%` of the dataset) because interest is core operating revenue for financial institutions and Altman Z-Score is not designed for bank/NBFC balance sheets. One additional mining stock (`Divine Power`) with missing prices was dropped, leaving **4,039 non-financial corporates**.
3. **Investigating Missing Values Before Filling or Dropping:**
   - **Missing `Price to Earning` (`1,041` rows):** **95.0%** (989 firms) have `Net profit <= 0`. P/E is economically undefined for loss-makers, not missing at random, so all rows were retained.
   - **Missing `Debt to equity` (`333` non-financial rows):** Cross-checking `Balance_Sheet_final.csv` and `other_metrics_final.csv` revealed **295 balance-sheet-insolvent firms (`88.6%`)** with `Net worth < 0` and `Debt > 0`. Upgrading `flag_heavy_debt` to include `(Net worth < 0) & (Debt > 0)` prevents insolvent firms from silently passing as "low risk".
   - **Cash-Flow Flag Upgrade:** Replaced the initial `flag_paper_profits` (`Net profit > 0 & CFO < 0`) with `flag_negative_cfo` (`CFO < 0`) after standalone testing showed loss-making cash burners (`-5.36%` median return) were being grouped into `flag = 0` (i.e safe).

### Risk Scoring Framework (0–5 Points)

| Binary Risk Flag | Trigger Condition | Dimension |
| :--- | :--- | :--- |
| `flag_negative_cfo` | `Cash from operations last year < 0` | Cash-Flow Quality |
| `flag_heavy_debt` | `((Debt to equity > 2.0) \| (Net worth < 0 & Debt > 0)) & (ICR < 2.0 \| ICR is NaN)` | Leverage & Solvency |
| `flag_distress_zone` | `Altman Z Score < 1.8` | Bankruptcy Distress |
| `flag_pledged_shares` | `Pledged percentage > 25` | Promoter Governance |
| `flag_weak_fundamentals` | `Piotroski score <= 3` | Financial Strength |

Companies are summed across the 5 flags into `risk_score` (`0–5`) and assigned to three tiers: **Low Risk (`0–1`)**, **Moderate Risk (`2`)**, and **High Risk (`3–5`)**.

---

## Data Forensics & Validation Transparency

> [!IMPORTANT]
> **Data Quality Check:** Three red flags strongly suggest that the "future stock prices, t_1" in this public dataset were artificially generated from the companies' starting financials, rather than pulled from actual NSE/BSE stock market closing prices:
> 1. **Tick-Size Anomaly:** Real Indian stocks trade in ₹0.05 increments (prices end in .00 or .05). While 73.1% of the starting prices follow this rule, only 19.3% of the future prices do which is almost exactly what you would expect from random number generation (20%).
> 2. **Missing Fat Tails:** Real stock markets are unpredictable, with occasional sharp crashes and breakout rallies. In this dataset, price changes follow a neat, textbook Gaussian bell curve with unusually tight limits (-24.6% to +27.4%) and none of the extreme outliers seen in live trading.
> 3.  **Unusually High Factor Correlation:** The future returns line up far too closely with basic financial health scores (such as Interest Coverage Ratio and Altman Z-Score), much more tightly than ever happens in the messy real-world stock market.
>
> **Interpretation:** The T₀ → T₁ backtest validates **internal scoring alignment and monotonic risk separation**, *not* live-market trading alpha.

---

## Extreme High-Risk Watchlist (`risk_score == 5`)

All **6 companies** triggering every single risk flag (5 of 6 have negative net worth and blank Debt/Equity — caught directly by our balance-sheet insolvency fix):

| Name | Industry | Market Cap (₹ Cr) | Altman Z | Debt / Equity | Net Worth (₹ Cr) | Piotroski | Forward Return |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Mac Charles(I) | Power Generation And Supply | 596.05 | 1.61 | 4.72 | 175.30 | 2.0 | -12.57% |
| Nitco | Trading | 574.80 | 0.54 | *N/A* | **-512.17** | 2.0 | -6.61% |
| Winsome Yarns | Textiles - Cotton/Blended | 26.73 | -2.69 | *N/A* | **-414.85** | 2.0 | -5.93% |
| SMVD Poly Pack | Plastics Products | 12.14 | -2.16 | *N/A* | **-30.45** | 1.0 | -4.38% |
| Gangotri Textile | Textiles - Cotton/Blended | 4.70 | -20.61 | *N/A* | **-236.70** | 3.0 | +4.17% |
| Tricom Fruit | Food - Processing - Indian | 2.76 | -1,012.37 | *N/A* | **-86.40** | 1.0 | 0.00% |

**Notable large-cap `risk_score >= 4` names (83 companies total):** `Godrej Industrie` (parent holding-company consolidated leverage), `Gensol Engineer.`, `Essar Shipping`, `Simplex Infra`, and `Aban Offshore` (full scored dataset exported to [outputs/corporate_credit_risk_scores.csv](outputs/corporate_credit_risk_scores.csv)).

---

## Methodological Caveats & Next Steps

- **Value Trap Sample Size:** Among "cheap" profitable stocks (`0 < P/E ≤ 15`, n = 424), Low Risk (`-2.32%`, n = 367) outperformed High Risk (`-4.01%`, n = 4) by **+1.69 pp**. However, because financially distressed companies are rarely profitable, only 4 High Risk firms qualified for this group, making the result a helpful illustration rather than statistically conclusive proof.
- **Altman Z Scope & Non-Operating Income:** The standard Altman Z-Score cutoff (below 1.8) is built for manufacturers (non-manufacturers use below 1.1), one-off income can occasionally inflate Interest Coverage (e.g., SKIL Infrastructure), and a handful of missing fields defaulted to zero (38 Altman Z, 15 CFO, 14 Pledged %).

---


## How to Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Launch Jupyter:**
   ```bash
   jupyter notebook
   ```
3. **Run all cells** in `notebooks/01_credit_fundamental_risk_model.ipynb` to reproduce the full audit, forensic checks, 3 charts in `charts/`, and the final scored export in `outputs/corporate_credit_risk_scores.csv`.
