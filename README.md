# Loan Approval Risk Analysis (Indian NBFC Credit EDA)

An end-to-end exploratory data analysis (EDA) project examining the key financial and credit drivers behind loan approval decisions in an Indian NBFC lending context.

---

## Project Overview

Lenders must balance approval volume against default risk. Using cleaned applicant records—covering CIBIL credit scores, annual income, loan amounts, and asset holdings—this project isolates which borrower attributes actually move approval decisions and where underwriting cutoffs occur.

### Key Findings
* **CIBIL Score is the Primary Approval Gate:** Applicants in the **Poor (`<550`)** CIBIL band see only a **10.36%** approval rate, whereas approval jumps above **99%** once applicants reach **Fair (`550–649`: 99.71%)**, **Good (`650–749`: 99.33%)**, or **Prime (`750+`: 99.43%)** tiers.
* **Total Assets Alone Do Not Drive Approval:** Across asset tiers—from **Low (`<=5M`: 64.47%)** and **Moderate (`5M–15M`: 64.42%)** to **High (`>15M`: 62.18%)** and **Very High (`>30M`: 61.27%)**—approval rates remain relatively flat, indicating collateral value does not override weak credit scores.
* **Credit Quality Outweighs Loan-to-Income (LTI) Leverage:** Cross-tabulating CIBIL bands against LTI tiers shows that borrowers with **CIBIL >= 550** maintain **~98.6%–100%** approval across moderate and high LTI brackets, while **Poor (`<550`)** CIBIL applicants remain heavily restricted across LTI levels.

---

## Repository Structure

```text
Loan_approval_risk_analysis/
├── Data/
│   ├── Raw/
│   │   └── loan_approval_dataset.csv
│   └── Processed/
│       └── loan_approval_cleaned.csv
├── Notebooks/
│   ├── 01_data_cleaning.ipynb          # Data inspection, cleaning, and feature engineering
│   ├── 02_eda_credit_risk.ipynb        # Core credit risk & underwriting EDA questions
│   └── 03.eda_visualization.ipynb      # Seaborn/Matplotlib visual analysis & chart exports
├── Outputs/
│   ├── loan_approval_by_cibil_score.png
│   ├── loan_approval_by_assets_tiers.png
│   └── loan_approval_by_cibil_lti.png
└── README.md