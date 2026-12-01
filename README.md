# LendingClub Credit Risk & Loan Portfolio Analysis (DuckDB + Power BI)

## Executive Summary
Analyzed **2.26 million LendingClub loans (2007–2018)** using **DuckDB (SQL/Python)** and built an interactive **Power BI Credit Policy Simulator** to evaluate default drivers, loss severity (LGD), risk-adjusted returns, and underwriting cutoff trade-offs.

### Key Findings (Mature Cohort: 676,119 Fully Seasoned Loans)
1. **Vintage Seasoning Matters:** Including unresolved `Current`/`Late` loans understates overall default rates (11.6% vs. 20.1% resolved). Filtering to mature cohorts (`36m ≤ 2015`, `60m ≤ 2013`) eliminates early-default distortion in recent vintages.
2. **Segment Risk Gradients:** Default rates rise monotonically from **11.54%** (`<10%` DTI) to **20.61%** (`30%+` DTI), and drop from **19.33%** (`<40k` income) to **10.37%** (`150k+`). By purpose, `small_business` carries the highest risk (**24.75%** default rate) vs. `car` (**11.90%**) and `credit_card` (**12.25%**).
3. **High & Flat Loss Severity (LGD):** Because loans are unsecured, Loss Given Default averages **89.29%** across the portfolio (ranging tightly between **88.25% and 90.21%** across grades A–G).
4. **Risk-Based Pricing & Underwriting Cutoffs:** On an undiscounted life-of-loan basis, 36-month returns peak in **Grade B (8.87%)** and **Grade C (8.42%)**. Tightening the DTI cutoff from `40%` to `20%` lowers the default rate from **14.86% to 13.00%**, but reduces total undiscounted net profit by **$283.79M** (from `$825.21M` to `$541.41M`)—highlighting the classic underwriting trade-off between volume, default rate, and capital/servicing costs.

## Tech Stack
- **Data Engineering & Analytics:** DuckDB, Python, Parquet
- **BI & Simulation:** Power BI Desktop, DAX (`CALCULATE`, `VAR`, What-If Numeric Parameters)
