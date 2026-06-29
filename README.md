<div align="center">

# Loan Portfolio Risk Analysis

### Exploratory analysis of loan applications, borrower credit risk, and default concentration using Python

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

</div>

---

# 📖 Project Overview

This project presents a complete exploratory analysis of a realistic synthetic loan portfolio dataset modeled on common functions in a financial organization.

The goal was to study approval patterns, borrower risk, and default concentration, then identify the main portfolio risk problem and provide practical recommendations.

---

# 🎯 Business Problem

**Why are defaults concentrated in a relatively small number of approved loans, and which borrower characteristics should be prioritized in underwriting and monitoring?**

---

# 📈 Project Statistics

# 📈 Project Statistics

📄 Raw Records: 5,050

🧹 Cleaned Records: 5,000

🗑 Duplicate Rows Removed: 50

⚠️ Missing Cells in Raw Data: 1,667

✅ Approval Rate: 76.78%

📉 Default Rate (Approved Loans): 11.20%

💳 Average Credit Score: 679.7

💰 Average Annual Income: $72,372.15

🏦 Average Loan Amount: $23,716.44

📅 Years Covered: 2021–2024

🌍 Regions: 4

🎯 Loan Purposes: 7

⚠️ High-Risk Share of Approved Loans: 13.88%

🚨 High-Risk Share of Defaults: 37.67%

---

# 🔄 Analysis Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Risk Concentration Analysis
6. Problem Identification
7. Root Cause Analysis
8. Recommendations
9. Report Generation

---

# 📂 Dataset

This project uses a realistic synthetic loan portfolio dataset designed to simulate financial-organization lending functions such as origination, underwriting, and portfolio monitoring.

### Key Variables

- Application Date
- Region
- Branch
- Applicant Age
- Employment Status
- Employment Years
- Annual Income
- Credit Score
- Existing Debt
- Debt-to-Income
- Loan Purpose
- Loan Amount
- Loan Term
- Collateral
- Interest Rate
- Approved
- Defaulted

The CSV is included in the **data/** folder so the analysis is fully reproducible.

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- HTML
- Microsoft Word
- Git
- GitHub

---

# 📁 Project Structure

```text
loan-portfolio-risk-analysis
│
├── data
├── images
├── notebooks
├── reports
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 📓 Analysis Notebook

➡️ **[Open the Jupyter Notebook](notebooks/Loan_Portfolio_Risk_Analysis.ipynb)**

---

# 📊 Visualizations

## Loan Applications and Total Loan Amount by Year

![Yearly Trend](images/loan_applications_by_year.png)

## Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

## Default Rate by Credit Score Band

![Default Rate by Credit Band](images/default_rate_by_credit_band.png)

## Default Rate by Debt-to-Income Quintile

![Default Rate by DTI](images/default_rate_by_dti_quintile.png)

## Default Rate by Loan Purpose

![Default Rate by Purpose](images/default_rate_by_purpose.png)

## Default Rate by Region

![Default Rate by Region](images/default_rate_by_region.png)

---

# 🔍 Key Findings

- Approval rate is **76.78%**.
- Default rate among approved loans is **11.2%**.
- The high-risk segment represents **13.88%** of approved loans but **37.67%** of defaults.
- Loans with credit scores below 620 show the highest default rates.
- Business and debt-consolidation loans carry elevated risk.
- The South region has the highest default rate in the portfolio.

---

# 🚨 Problem Identified

The analysis revealed that credit risk is concentrated in a small subset of loans with low credit scores and high debt-to-income ratios. These loans contribute a disproportionate share of defaults and require targeted monitoring.

---

# 🔎 Root Cause Analysis

- Lower credit scores are strongly linked to higher default rates.
- High debt-to-income borrowers are more likely to default.
- Business and debt-consolidation loans carry more risk than other purposes.
- The South region shows elevated default risk compared with other regions.

---

# 💡 Recommendations

- Tighten underwriting thresholds for low-score, high-DTI borrowers.
- Apply risk-based pricing to offset expected losses.
- Require collateral or extra verification for higher-risk purposes.
- Monitor high-risk regions more closely.
- Use a high-risk dashboard metric for early-warning monitoring.

---

# ✅ Conclusion

This project shows that default exposure is not evenly distributed across the portfolio. Targeted underwriting, pricing, and monitoring will improve portfolio quality and support better lending decisions.

---

# 📄 Reports

- 📓 Jupyter Notebook
- 🌐 HTML Report
- 📄 Microsoft Word Report
- 📈 Charts and visualizations

---

# 👨‍💻 Author

**Princetova Toby-Diala**

If you found this project useful, feel free to ⭐ the repository.
