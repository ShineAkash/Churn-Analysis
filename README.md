# 📊 You Learn – Churn Analysis & Customer Intelligence

Portfolio-ready project applicable to **E-commerce, SaaS, Fintech, Adtech**, and **Streaming/OTT** industries.

A business-focused customer churn analysis built in Python. The goal: identify high-risk subscribers using a multi-dimensional dataset (customer demographics, subscription tiers, and support escalations) and translate the findings into **billion-dollar business insights**, not just charts.

---

## 🧠 The Business Challenge

In the hyper-competitive OTT landscape (Netflix, Hotstar, Prime), **retention is the only way to survive**. As a Data Analyst, the mission is to figure out **who is leaving, why they're leaving, and when they're leaving** — so the business can intervene before it's too late.

### Churn Definition by Business

| Business Type | Churn Definition |
|---|---|
| SaaS | Subscription canceled |
| E-commerce | No purchase in 90 days |
| Adtech | Using service/app in 90–120 days |
| Streaming | Membership inactive |
| Telecom | Account terminated |
| Banking | No transactions for X months |

For any churn analysis, we only need to look at three things:
- **"Who"** – Identifying which customers left (or will leave)
- **"Why"** – Analyzing their behavior before they left
- **"When"** – Finding the *danger zone* — the point when a user leaves

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Libraries:** `numpy`, `pandas`, `sqlite3`, `matplotlib`, `seaborn`
- **Skills:** SQL & Python integration, performance engineering (data cleaning, feature engineering, analytics), behavioral visualization, writing actionable insights

---

## 📁 Project Structure

```
churn analysis/
├── churn_analysis.ipynb         # Main analysis notebook (step-by-step)
├── customer_churn_data_raw.xlsx # Raw input data (Excel)
├── customer_churn.db            # SQLite database (created from raw data)
├── exported churn data as csv   # Final cleaned & merged dataset
└── README.md
```

---

## 🗺️ Roadmap

1. **Relational Data Extraction** – Connect SQL database to Python (`pandas` + `sqlite3`); import data using SQL queries.
2. **Data Cleaning** – `numpy` + `pandas`: fix data types, rename columns, drop sparse columns, QC, handle missing/null values.
3. **Advanced Feature Engineering** – Create calculated columns, transform data, apply filters (tenure, churn risk buckets).
4. **Data Analysis** – EDA with aggregation, `group by`, and pivot tables.
5. **Data Visualization** – `matplotlib` + `seaborn` for behavioral charts.
6. **Executive Reporting** – Translate technical findings into billion-dollar business insights + action items.

---

## 🗄️ Database Schema (DB: `customer_churn`)

### `db_customer`
`customerid`, `name`, `country`, `state`, `gender`, `dob`, `interests`, `pincode`

### `db_subscription`
`customerid`, `subscription_start_date`, `subscription_type`, `renewal_date`, `plan_type`, `contract_type`, `cancellation_date`, `cancellation_reason`, `monthly_charges`, `cltv`, `churn_score`

### `db_support`
`customerid`, `complaint_date`, `escalations`, `csat_score`, `col_1`, `comment`

---

## 📐 Calculated Metrics & Formulas

| KPI | Formula |
|---|---|
| Churn Rate | `churned customers / total customers` |
| Churn by Plan Type | `churn rate GROUP BY plan_type (Basic/Standard/Premium)` |
| Churn by State | `churn rate GROUP BY country, state` |
| Retention Rate | `1 − churn rate` |
| ARPU | `SUM(monthly_charges) / COUNT(active customerid)` |
| Avg Customer Tenure | `AVG(DATEDIFF(cancellation_date OR NOW(), subscription_start_date))` |
| Revenue at Risk | `SUM(monthly_charges) WHERE churn_score > 70` |
| Escalation Rate | `SUM(escalations) / COUNT(complaints) × 100` |
| Avg Complaints / Customer | `COUNT(complaints) / COUNT(DISTINCT customerid)` |
| Correlation: Escalations → Churn | `churn rate WHERE escalations ≥ 1 vs 0` |

---

## ⚙️ Setup & Run

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd "churn analysis"
   ```

2. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate        # macOS/Linux
   venv\Scripts\activate           # Windows
   ```

3. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

4. Launch the notebook:
   ```bash
   jupyter notebook churn_analysis.ipynb
   ```

> The notebook auto-creates `customer_churn.db` from `customer_churn_data_raw.xlsx` on first run.

---

## 🔍 Workflow Overview

### 1. Data Ingestion
- Connect Python to the SQLite database using `sqlite3` + `pandas`.
- Pull three tables: `db_customer`, `db_subscription`, `db_support`.

### 2. Data Cleaning
- **Customer table:** rename `name` → `customer_name`, drop sparse `interests`/`pincode`, convert `dob` to `datetime`, standardize `gender` (`Men`→`Male`, `Women`→`Female`), impute missing `country` via state→country mapping.
- **Subscription table:** convert all date columns to `datetime`; build `churn_flag` (1 if cancellation date exists, else 0).
- **Support table:** convert `complaint_date` to `datetime`; derive `complaint_count` per customer; deduplicate, keeping the latest complaint per customer.

### 3. Feature Engineering
- `tenure_days` — days from subscription start → cancellation (or today).
- `churn_risk` — bucket based on `churn_score` (`low` / `medium` / `high`).
- `cancellation_month` — period(M) for monthly trend analysis.

### 4. Data Merging
- Left-join all 3 tables on `customerid` → single unified `df` (21 rows × 23 columns).
- Export to `exported churn data as csv` for downstream use.

### 5. EDA & KPI Computation
Pivot tables, group-by aggregations, and correlation analysis on encoded features.

### 6. Visualization
- **Line chart** — Monthly churn trend.
- **Bar charts** — Churn by plan type, churn by state.
- **Heatmap** — Correlation matrix across encoded features.
- **Pairplot** — Bivariate feature relationships.
- **Catplot** — Monthly charges by contract type × gender × churn risk.

---

## 📌 Key Insights

| Metric | Value |
|---|---|
| **Churn Rate** | **28.6 %** |
| **Retention Rate** | **71.4 %** |
| **Average Tenure (Days)** | **1,451** |
| **ARPU** | **Rs 18.8** |
| **Total Revenue** | **395** |
| **Revenue Loss due to Churn** | **74** |
| **CLTV Lost** | **2,047** |
| **% Revenue Loss** | **18 %** |
| **Monthly vs Annual Churn** | **55.6 % vs 8.3 %** |

### What the Numbers Tell Us

- ✅ **Most churn is from Basic plan** — limited immediate revenue impact, but a *funnel* concern for upsell.
- 📅 **Most churn happened in Sep 2024**, and the most affected state is **Karnataka** — investigate a localized event (price hike, tech issue, campaign).
- 💰 **Revenue at risk = 74** and **18% revenue loss** — meaningful for a small base; the absolute number grows linearly with subscriber count.
- 🧾 **"Switched to competitor"** and **"Too expensive"** are the top cancellation reasons.
- 📈 **Escalations strongly correlate with churn (r ≈ 0.65)** — unresolved support tickets are a leading indicator.
- 📅 **Monthly contract churn (55.6%) is 6.7× higher than annual (8.3%)** — push annual plans aggressively.

---

## ✅ Action Items (Recommended Next Steps)

1. **Investigate Karnataka** — Was there a price increase, a regional campaign, a competitor launch, or a tech outage? Pull the September incident log.
2. **Audit Basic-plan changes** — Did pricing, content, or features change recently (especially around Sep 2024)? Review A/B test history.
3. **Competitive benchmarking** — At least one user explicitly cited a competitor; do a teardown of pricing/content/UX vs. top 3 competitors.
4. **Prioritize High & Medium churn-risk customers** — Sort by LTV → build a priority list. Reach out via email/SMS/calls; resolve their open complaints first.
5. **Convert Monthly → Annual** — Offer an annual discount or bundled perks; 55.6% monthly churn vs 8.3% annual is the single biggest retention lever.
6. **Reduce escalation-to-churn lag** — Set an SLA on escalated tickets; track time-to-resolution as a leading KPI.

---

## 🚀 Future Improvements

- Replace the small sample dataset with a larger, real-world churn dataset (e.g., Telco, IBM).
- Build a predictive churn model (Logistic Regression, Random Forest, XGBoost).
- Add a churn probability score for at-risk customers.
- Build an interactive dashboard (Streamlit / Power BI / Tableau).
- Schedule monthly automated retraining on new data.
- Add cohort analysis to track retention by signup month.

---

## 📝 License

This project is for educational and portfolio purposes. Feel free to fork, learn, and adapt.

---

## 👤 Author

**Akash**
- Project: You Learn – Churn Analysis & Customer Intelligence
- Course: Data Analytics Project
- Tools: Python · Pandas · NumPy · Seaborn · SQLite
