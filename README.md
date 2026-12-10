# 🏦 Loan Portfolio & Collections Analytics Dashboard

An end-to-end data analytics project focused on analyzing loan portfolio performance, customer repayment behaviour, overdue instalments, credit risk, and collections team performance using **Microsoft Excel, SQL, Python, and Power BI**.

The project transforms raw loan and repayment data into meaningful business insights to support data-driven decision-making in financial services.

---

## 📌 Project Overview

The **Loan Portfolio & Collections Analytics Dashboard** aims to understand how a lending organization can monitor its loan portfolio, track repayment performance, identify overdue accounts, and evaluate collection efficiency.

The project uses a synthetic financial dataset containing **1,500 instalment-level records across 300 unique loans**, with five instalment records per loan.

The analysis follows an end-to-end analytics workflow:

- Data understanding, cleaning, and validation using Excel.
- Exploratory Data Analysis (EDA) using Python.
- Business analysis and data querying using SQL.
- KPI development and interactive dashboard creation using Power BI.

The overall project idea, business problem, and analytical approach are my own. I also used AI as a supporting tool to explore suitable business KPIs, chart selections, and dashboard layout/design ideas. The project direction, data analysis, implementation, and learning process are driven by my own work.

> **Dataset Disclaimer:** This project uses synthetic data created for educational and portfolio purposes. It does not contain real customer information or actual financial institution records.

---

## 🎯 Project Objectives

1. Analyze the overall loan portfolio and customer distribution.
2. Understand loan distribution across loan products, cities, and employment types.
3. Monitor instalment repayment behaviour and collection efficiency.
4. Identify overdue instalments and analyze Days Past Due (DPD) patterns.
5. Evaluate collections team performance.
6. Analyze relationships between customer income, credit scores, loan amounts, and repayment behaviour.
7. Develop interactive Power BI dashboards to communicate business insights.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data inspection, cleaning, validation, and initial analysis |
| SQL / MySQL | Data querying, aggregation, filtering, and business analysis |
| Python | Exploratory Data Analysis and data quality checks |
| Pandas & NumPy | Data manipulation and numerical analysis |
| Matplotlib & Seaborn | Exploratory data visualization |
| Power BI | Interactive dashboards, KPIs, and business reporting |
| Git & GitHub | Version control and project documentation |

---

## 📂 Dataset Description

The dataset contains 1,500 instalment-level records representing 300 unique loans.

| Dataset Attribute | Details |
|---|---|
| Total Records | 1,500 |
| Unique Loans | 300 |
| Unique Customers | 300 |
| Records per Loan | 5 Instalments |
| Data Type | Synthetic Financial Dataset |
| Reporting Date | November 1, 2026 |

### Important Dataset Columns

| Column | Description |
|---|---|
| `loan_id` | Unique loan identifier |
| `customer_id` | Customer identifier |
| `loan_type` | Type of loan |
| `city` | Customer's city |
| `employment_type` | Customer employment category |
| `monthly_income_inr` | Monthly customer income |
| `credit_score` | Customer credit score |
| `loan_amount_inr` | Original loan amount |
| `annual_interest_rate_pct` | Annual interest rate |
| `tenure_months` | Loan repayment tenure |
| `disbursement_date` | Loan disbursement date |
| `installment_number` | Instalment sequence number |
| `due_date` | Scheduled payment date |
| `payment_date` | Recorded payment date |
| `amount_due_inr` | Instalment amount due |
| `amount_paid_inr` | Amount recorded as paid |
| `payment_status` | Instalment repayment status |
| `days_past_due` | Number of days past due |
| `outstanding_principal_est_inr` | Estimated remaining principal |
| `payment_channel` | Payment method |
| `collections_team` | Assigned collection team |
| `dpd_bucket` | Delinquency category |
| `loan_account_status` | Overall loan account status |

---

## 📊 Power BI Dashboard

The dashboard is designed around three major analytical areas.

### 1. Loan Portfolio Overview

Provides an overview of the lending portfolio and customer distribution.

**Key KPIs:**
- Total Unique Loans
- Total Unique Customers
- Total Loan Disbursed
- Average Loan Amount
- Estimated Outstanding Principal

**Visualizations:**
- Loan Distribution by Loan Type
- Loan Distribution by City
- Customer Distribution by Employment Type
- Average Loan Amount by Loan Product
- Credit Score Distribution
- Monthly Loan Disbursement Trends

**Business Questions:**
- Which loan products account for the highest number of loans?
- Which cities have the highest loan distribution?
- How does loan distribution vary by employment type?
- How much principal is still outstanding in the portfolio?

### 2. Repayment & Delinquency Analysis

Focuses on instalment repayment behaviour and overdue payments.

**Key KPIs:**
- Total Instalments Due
- On-Time Payment Rate
- Overdue Instalments
- Overdue Payment Rate
- Total Recorded Collections
- Collection Efficiency

**Visualizations:**
- Instalments by Payment Status
- Instalments by DPD Bucket
- Amount Due vs Amount Paid
- Overdue Rate by Loan Type
- Overdue Rate by City
- Overdue Rate by Employment Type
- Monthly Repayment Trends

**Business Questions:**
- What percentage of instalments are paid on time?
- Which loan products have higher overdue rates?
- How does delinquency vary across different cities?
- What is the difference between scheduled dues and recorded collections?

### 3. Collections Team Performance

Evaluates collection activities and overdue workload across different teams.

**Key KPIs:**
- Total Recorded Collections
- Overdue Instalments
- Average Days Past Due
- Loans with Overdue Instalments
- Collection Rate

**Visualizations:**
- Recorded Collections by Collection Team
- Overdue Instalments by Team
- Collection Rate by Team
- Average DPD by Team
- Collections by Payment Channel
- Detailed Overdue Instalment Table

**Business Questions:**
- Which collection teams have the highest recorded collections?
- Which teams handle the largest overdue workload?
- How does average DPD vary across collection teams?
- Which payment channels account for the highest recorded payment amounts?

---

## 🧮 SQL Analysis

SQL is used to analyze the loan and repayment dataset and answer business-related questions.

**Analysis Performed:**

- Counting total instalments and unique loans.
- Analyzing loan distribution by product type.
- Calculating average loan amounts.
- Analyzing payment status distribution.
- Identifying overdue instalments.
- Analyzing DPD buckets.
- Calculating overdue rates by city and loan type.
- Comparing collections across teams.
- Analyzing payment channel usage.
- Identifying missing payment dates.
- Comparing amounts due and amounts paid.

**Example SQL Query: Payment Status Distribution**

```sql
SELECT
    payment_status,
    COUNT(*) AS total_installments
FROM loan_payments
GROUP BY payment_status
ORDER BY total_installments DESC;
```

**Example SQL Query: Loans with Overdue Instalments**

```sql
SELECT
    COUNT(DISTINCT loan_id)
    AS loans_with_overdue_installments
FROM loan_payments
WHERE days_past_due > 0;
```

---

## 🐍 Python – Exploratory Data Analysis

Python is used for exploring the dataset, checking data quality, and identifying patterns before dashboard development.

**Analysis Areas:**

- Dataset structure and data types.
- Missing value identification.
- Duplicate record checks.
- Unique loan and customer counts.
- Loan amount distribution.
- Customer income analysis.
- Credit score distribution.
- Payment status analysis.
- DPD and delinquency patterns.
- Collections team performance.
- Payment channel analysis.
- Exploratory data visualizations.

**Libraries Used:**

- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 📈 Key Business Metrics

| KPI | Business Meaning |
|---|---|
| Total Loans | Number of unique loans |
| Total Customers | Number of unique customers |
| Total Disbursed Amount | Original loan amount across unique loans |
| Outstanding Principal | Estimated principal remaining across unique loans |
| Total Amount Collected | Total recorded instalment payments |
| On-Time Payment Rate | On-time instalments divided by eligible due instalments |
| Overdue Rate | Overdue instalments divided by eligible due instalments |
| Average DPD | Average days past due |
| Loans with Overdue Instalments | Unique loans having one or more overdue instalments |
| Collection Efficiency | Recorded amount collected compared with the corresponding amount due |

**Important Data Consideration:** Since each loan appears across five instalment records, loan-level values such as original loan amount and outstanding principal must be aggregated carefully to avoid double counting.

---

## 📁 Project Structure

```text
Loan-Portfolio-Collections-Analytics-Dashboard/
│
├── Analysis with SQL/
│   └── SQL analysis files
│
├── Dashboard with Power BI/
│   └── Power BI dashboard files
│
├── Dataset Cleaning, Validation, EDA with Excel and Python/
│   └── Excel and Python analysis files
│
├── Raw data/
│   └── Original dataset
│
└── README.md
```

---

## 🧠 My Contribution & Use of AI

This is an individual learning and portfolio project.

- Identified the project idea and business problem independently.
- Defined the overall project concept and analytical objectives.
- Worked on data inspection, cleaning, and validation using Excel.
- Performed data analysis and exploratory analysis using Python.
- Practiced SQL queries to extract business insights.
- Worked on identifying relevant financial and repayment KPIs.
- Used AI assistance as a supporting resource for KPI selection, chart recommendations, and dashboard layout/design guidance.
- Worked on developing the analytical workflow and Power BI dashboard.

**Transparency Note:** AI was used for guidance and brainstorming, not as a replacement for my own project idea, understanding, or hands-on learning.

---

## 🎓 Skills Demonstrated

- Data Cleaning & Data Validation
- Exploratory Data Analysis (EDA)
- SQL & MySQL
- Microsoft Excel
- Python & Pandas
- Power BI
- KPI Development
- Financial Data Analysis
- Data Visualization
- Business Analytics
- Problem Solving
- Analytical Thinking

---

## 🚀 Learning Outcomes

Through this project, I am developing practical experience in:

- Working with structured financial datasets.
- Understanding loan portfolio and repayment metrics.
- Translating business problems into analytical questions.
- Using SQL and Python for data analysis.
- Designing meaningful KPIs and interactive dashboards.
- Communicating business insights through data visualization.

---

## 🔮 Future Improvements

- Add more advanced credit risk analysis.
- Develop customer-level repayment segmentation.
- Introduce more detailed monthly collection trends.
- Improve dashboard interactivity and drill-through analysis.
- Explore predictive analytics for identifying potential loan defaults.

---

## 👨‍💻 Author

**Shivam Arya**

B.Tech Student | Aspiring Data Analyst | Business Analytics Enthusiast

**GitHub:** [shivamarya-67531](https://github.com/shivamarya-67531)

**Project Repository:** [Loan Portfolio & Collections Analytics Dashboard](https://github.com/shivamarya-67531/Loan-Portfolio-Collections-Analytics-Dashboard)

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.

**Thank you for visiting!**
