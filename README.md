# Customer Churn & Retention Diagnostics (Python & Power BI)

An end-to-end exploratory data analysis and interactive Power BI dashboard built to understand why telecom subscribers cancel their service, which customer cohorts are most vulnerable, and how targeted retention offers can reduce revenue churn.

---

## Project Overview
* **Dataset:** IBM Telco Customer Churn dataset (7,043 customer records across billing, contract terms, tenure, and service usage).
* **Goal:** Clean raw billing records, engineer lifecycle tenure cohorts, quantify monthly recurring revenue (MRR) lost to churn, and build an interactive Power BI report for non-technical stakeholders.
* **Tools Used:** Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`), Google Colab, and Power BI Desktop.

---

## Interactive Dashboard Demo
https://github.com/user-attachments/assets/193a6f12-9029-4251-817e-134f55844c1e
---

## What I Did & Learned
1. **Data Cleaning & Type Handling:** Discovered that `TotalCharges` was stored as text due to blank strings for brand-new (`tenure = 0`) customers. Converted the column to numeric using `pd.to_numeric(..., errors='coerce')` and imputed missing values using `MonthlyCharges * tenure` instead of dropping valid rows.
2. **Cohort Feature Engineering:** Grouped subscribers into four lifecycle stages (`0-6 Months`, `7-12 Months`, `1-2 Years`, `2+ Years`) to observe where drop-off happens fastest.
3. **BI Storytelling & Sorting:** Built KPI cards (`Total Customers`, `Avg Monthly Bill`, `Total Billed Revenue`) paired with contract and cohort breakdowns, applying custom DAX column sorting (`Tenure_Group`) so lifecycle stages display chronologically.

---

## Key Analytical Findings
* **Overall Churn Rate:** **26.54%** (1,869 out of 7,043 customers), representing **$139,130.85** in lost monthly recurring revenue.
* **Contract Type is the Biggest Driver:** Month-to-month subscribers churn at **42.71%**, compared to **11.27%** for one-year contracts and **2.83%** for two-year contracts.
* **First 6 Months Are Critical:** Churn spikes heavily in the **0–6 Months** cohort and drops sharply once customers stay past their first year.

---

## Actionable Business Recommendations
* **Incentivize Early Contract Upgrades:** Offer a 10–15% bill credit or free add-on around Month 3 to encourage month-to-month subscribers to switch to a 1-year plan.
* **Targeted Onboarding Support:** Focus proactive customer success check-ins on new subscribers using Electronic Check payments, which show noticeably higher churn rates in the dashboard slicer.

---

## Python Exploratory Analysis
![Churn Diagnostics](churn_diagnostics.png)

---

## Repository Structure
* `churn_funnel_eda.ipynb` — Google Colab notebook for data cleaning, cohort creation, KPI calculation, and Seaborn visualizations.
* `churn_dashboard.pbix` — Interactive Power BI Desktop report file.
* `churn_diagnostics.png` — Exported Python visualizations comparing contract and tenure churn curves.



