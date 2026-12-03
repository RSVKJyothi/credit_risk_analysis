# Analytical Decisions & Methodology Log

## Decision 1: Resolved Loans & Default Rate Definition
- **Dataset:** 2,260,668 total loans (2007–2018) across 145 columns.
- **Status Mapping:**
  - *Fully Paid:* `'Fully Paid'`, `'Does not meet the credit policy. Status:Fully Paid'` (1,043,940)
  - *Defaulted:* `'Charged Off'`, `'Default'`, `'Does not meet the credit policy. Status:Charged Off'` (262,447)
  - *Excluded (Unresolved):* `'Current'` (919,695) and `'Late / In Grace Period'` (34,586).
- **Default Rate:** Computed on **resolved loans only** (1,306,387 loans -> ~20.1% overall vs. ~11.6% if unresolved loans were wrongly included in the denominator).

## Decision 2: Payment & Recovery Accounting
- Verified on `loans_clean.parquet` that `total_pymnt` ($8,217.44 avg on defaulted loans) **already includes gross `recoveries`** ($7,045.33 principal/interest/fees + $1,172.11 recoveries).
- **Realised Net Profit Formula:** `total_pymnt - funded_amnt - collection_recovery_fee`
- **Exposure at Default (EAD):** `funded_amnt - total_rec_prncp`
- **Loss Given Default (LGD):** `(EAD - (recoveries - collection_recovery_fee)) / EAD`

## Decision 3: Mature Cohort Rule (Vintage Seasoning)
- Vintage analysis showed 36-month loans reach ≥99.9% resolution through **2015**, and 60-month loans reach ≥99.9% resolution through **2013**.
- **Mature Cohort Filter:** `(term_months = 36 AND issue_year <= 2015) OR (term_months = 60 AND issue_year <= 2013)` (676,119 fully seasoned loans), preventing unseasoned 2016–2018 cohorts from distorting segment comparisons.

## Decision 4: Scope & Policy Simulation Caveats
- **Term Separation:** Realised return (`profit / funded_amnt`) is an undiscounted life-of-loan metric; reported separately for 36-month vs. 60-month terms.
- **Credit Quality Proxy:** FICO scores are absent in this extract; `grade` and `sub_grade` serve as the primary credit quality dimensions (`int_rate` is collinear with grade).
- **DTI Scope:** LendingClub's `dti` excludes mortgage payments and the requested loan. DTI policy simulations filter to `application_type = 'Individual'` (`675,880` mature loans) to avoid mixing joint-income applications (`dti_joint`).
- **Reject Inference Limitation:** What-if DTI and Grade cutoffs evaluate historically approved loans only; applicants rejected at origination are absent from the dataset.
