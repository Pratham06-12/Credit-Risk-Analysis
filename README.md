<div align="center">

# 🏦 Credit Risk Analysis for Retail Loans
### A Comprehensive Power BI Dashboard for Bank Loan Portfolio Management

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-FF6F00?style=for-the-badge&logo=databricks&logoColor=white)

---

*Transforming raw loan data into actionable insights — empowering lenders to make smarter, data-driven credit decisions.*

</div>

---

## 📌 Project Overview

This project delivers an end-to-end **credit risk analysis** of a retail bank's loan portfolio using **Power BI**. By exploring **38,600+ loan applications** totalling over **$435 Million in funded loans**, this dashboard uncovers patterns in loan performance, borrower behavior, and risk distribution across three interactive report pages.

The analysis distinguishes between **Good Loans** (Fully Paid, Current) and **Bad Loans** (Charged Off) to give lenders a clear picture of portfolio health and default risk.

---

## 📊 Dashboard Pages

The report is organized into **3 interactive pages** — each designed to answer a specific set of business questions.

---

### 1️⃣ Overview Page — *Macro Trends & Geographic Analysis*

> Get the big picture: How is the loan portfolio performing over time and across the country?

| Metric | Value |
|---|---|
| 📋 Total Loan Applications | **38,600+** |
| 💵 Total Funded Amount | **$435.8 Million** |
| 💰 Total Amount Received | **$473.1 Million** |
| 📈 Average Interest Rate | **12.0%** |
| ⚖️ Average Debt-to-Income (DTI) | **13.3%** |

**Visuals Included:**
- 📅 **Monthly Trend Line Chart** — Tracks application volume from Jan–Dec
- 🗺️ **US Regional Heat Map** — Loan distribution by state
- 🍩 **Loan Term Donut Chart** — 36-month vs. 60-month split
- 📊 **Employment Length Bar Chart** — Default risk by work experience
- 🌲 **Home Ownership Tree Map** — Mortgage vs. Rent vs. Own

![Overview Dashboard](Images/Credit_Loan_Report_Overview.png)

---

### 2️⃣ Summary Page — *Good Loans vs. Bad Loans*

> Classify and quantify portfolio risk. Who's paying back, and who's defaulting?

| Loan Category | % of Portfolio | Applications | Funded | Received |
|---|---|---|---|---|
| ✅ **Good Loans** | **84.4%** | 309 | $4.1M | $4.7M |
| ❌ **Bad Loans** | **15.6%** | 57 | $725.5K | $457.3K |

**Loan Status Breakdown:**

| Status | Applications | Funded Amt | Received Amt | Avg Interest Rate | Avg DTI |
|---|---|---|---|---|---|
| ✅ Fully Paid | High | — | — | — | — |
| 🔄 Current | Moderate | — | — | — | — |
| ❌ Charged Off | Low | — | — | — | — |

**Visuals Included:**
- 🔵 **Good vs. Bad Loan Donut Charts** — At-a-glance portfolio health gauge
- 📋 **Loan Status Comparison Grid** — Funded, received, MoM, rate, DTI by status

![Summary Dashboard](Images/Credit_loan_Report_Summary.png)

---

### 3️⃣ Details Page — *Granular Loan-Level Exploration*

> Drill down into individual records. Filter, sort, and explore raw loan data.

**Features:**
- 🔍 Row-level table with Loan ID, Purpose, Grade, Sub-Grade, Issue Date
- 💲 Funded Amount, Interest Rate, Installment, Total Payment per loan
- 🔎 Dynamic filtering by State, Grade, Purpose, and Loan Status

![Details Dashboard](Images/Credit_Loan_Report_Details.png)

---

## 🗂️ Dataset — `Bank_Loan_Data.csv`

The dataset contains **38,600+ rows** of retail loan records with the following key fields:

| Column | Description |
|---|---|
| `id` | Unique loan identifier |
| `loan_status` | Fully Paid / Current / Charged Off |
| `loan_amount` | Requested loan principal |
| `int_rate` | Annual interest rate |
| `installment` | Monthly EMI amount |
| `grade` / `sub_grade` | Credit grade assigned (A–G, A1–G5) |
| `annual_income` | Borrower's annual income |
| `dti` | Debt-to-Income ratio |
| `emp_length` | Employment duration |
| `home_ownership` | RENT / OWN / MORTGAGE |
| `purpose` | Loan purpose (car, debt consolidation, etc.) |
| `term` | 36 months / 60 months |
| `verification_status` | Income verification level |
| `issue_date` | Loan origination date |
| `address_state` | Borrower's state |
| `total_acc` | Total credit accounts |
| `total_payment` | Total amount paid to date |

---

## ⚙️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Dashboard creation & DAX measures |
| **Microsoft Excel / CSV** | Raw data storage & cleaning |
| **DAX (Data Analysis Expressions)** | KPI calculations, MoM growth, MTD metrics |
| **Power Query** | Data transformation & type casting |

---

## 🧠 Key Insights

- 📈 **Loan applications grew steadily** through the year with notable spikes in Q4
- 🌍 **California, New York, and Texas** dominate loan volumes by state
- 📅 **60-month term loans** carry a higher proportion of Charged Off status vs. 36-month
- 💼 Borrowers with **10+ years employment** show significantly lower default rates
- 🏠 **RENT** category borrowers exhibit the highest default risk vs. MORTGAGE
- 💳 **Debt consolidation** is the #1 loan purpose — accounting for the majority of applications
- 📉 **Bad Loan rate of 15.6%** represents a significant risk exposure of $725K+ in defaults

---

## 📁 Folder Structure

```
Credit Risk Analysis for Retail Loans/
│
├── 📂 Data/
│   └── Bank_Loan_Data.csv          # Raw loan dataset (38.6K records)
│
├── 📂 Images/
│   ├── Credit_Loan_Report_Overview.png    # Dashboard - Overview page
│   ├── Credit_loan_Report_Summary.png     # Dashboard - Summary page
│   └── Credit_Loan_Report_Details.png     # Dashboard - Details page
│
└── README.md                              # Project documentation (this file)
```

---

## 🚀 How to Use

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/credit-risk-analysis-retail-loans.git
   ```

2. **Open Power BI Desktop** and load `Data/Bank_Loan_Data.csv`

3. **Build or explore** the dashboard using the provided screenshots as reference

4. **Apply filters** (State, Grade, Purpose) to drill into specific segments

---

## 📌 Use Cases

- 🏦 **Bank Risk Management Teams** — Monitor portfolio-wide credit exposure
- 📊 **Financial Analysts** — Identify high-risk borrower segments
- 🎓 **Data Analytics Portfolio** — Demonstrate Power BI & credit analytics skills
- 📉 **Loan Officers** — Benchmark applicant profiles against historical performance

---

## 🤝 Let's Connect

If you found this project useful or have suggestions, feel free to connect:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/yourprofile)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yourusername)

---

<div align="center">

⭐ **If you find this project helpful, please give it a star!** ⭐

*Made with ❤️ using Power BI and Data Analytics*

</div>
