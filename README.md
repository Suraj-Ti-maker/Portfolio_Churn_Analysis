# Churn Analysis & Customer Intelligence

End-to-end churn analytics project for an OTT (streaming) subscription platform — built with **SQL + Python** to identify high-risk subscribers, quantify revenue impact, and turn technical findings into actionable business recommendations.

---

## 📌 Business Challenge

In the hyper-competitive OTT landscape (Netflix, Hotstar, Prime), retention is the only way to survive. This project simulates a Data Analyst role tasked with identifying high-risk subscribers using a multi-dimensional dataset spanning customer demographics, subscription tiers, and support escalations.

Churn analysis boils down to three questions:
- **Who** — which customers left, or are likely to leave
- **Why** — what behavior/signals preceded their churn
- **When** — the "danger zone," i.e. the point at which a user is likely to leave

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Data extraction | SQL, `sqlite3`, `pandas` |
| Data manipulation | `numpy`, `pandas` |
| Visualization | `matplotlib`, `seaborn` |
| Reporting | PowerPoint / executive summary |

---

## 🗂️ Database Schema

Database: `customer_churn` (3 relational tables joined on `customerid`)

**db_customer**
`customerid, name, country, state, gender, dob, interests, pincode`

**db_subscription**
`customerid, subscription_start_date, subscription_type, renewal_date, plan_type, contract_type, cancellation_date, cancellation_reason, monthly_charges, cltv, churn_score`

**db_support**
`customerid, complaint_date, escalations, csat_score, comment`

---

## 🚀 Project Roadmap

1. **Connect** SQL database to Python (`pandas`, `sqlite3`)
2. **Import** data via SQL queries
3. **Clean** data — fix data types, rename/select columns, QC checks, handle nulls
4. **Engineer features** — calculated columns, transformations, filters (e.g. tenure, churn flags)
5. **Analyze** — EDA via aggregation, group-by, pivot tables
6. **Visualize** — churn trends and drivers with `matplotlib` / `seaborn`
7. **Report** — translate findings into key insights and next steps

---

## 📊 Key Metrics (KPI Formulas)

| KPI | Formula |
|---|---|
| Churn rate | churned customers / total customers |
| Churn by plan type | churn rate `GROUP BY` plan_type |
| Churn by state | churn rate `GROUP BY` country, state |
| Retention rate | 1 − churn rate |
| ARPU | `SUM(monthly_charges) / COUNT(active customerid)` |
| Average customer tenure | `AVG(DATEDIFF(cancellation_date OR NOW(), subscription_start_date))` |
| Revenue at risk | `SUM(monthly_charges) WHERE churn_score > 70` |
| Escalation rate | `SUM(escalations) / COUNT(complaints) × 100` |
| Avg complaints per customer | `COUNT(complaints) / COUNT(DISTINCT customerid)` |
| Escalations → churn correlation | churn rate where escalations ≥ 1 vs. 0 |

---

## 💡 Key Insights

- **Churn rate: 28.6%** | **Retention rate: 71.4%**
- Churn is concentrated in the **Basic** plan — limited revenue risk in isolation
- Highest churn month: **September 2024**; most affected state: **Karnataka**
- Average tenure: **1,451 days** | ARPU: **₹18.8**
- Total revenue: **395** | Revenue lost to churn: **74** (≈ **18%**) | CLTV lost: **2,047**
- **Monthly vs. annual contract churn: 55.6% vs. 8.3%** — monthly churns at ~6.7x the annual rate

## ✅ Recommended Actions

- Investigate the Karnataka spike — pricing changes, complaints, or technical issues
- Review whether the Basic plan pricing changed, especially around September
- Monitor competitor activity — at least one user was confirmed to have switched
- Prioritize outreach (email, SMS, calls) to customers flagged **High/Medium** churn risk, ranked by CLTV

---

## 📈 Portfolio Summary

Engineered an end-to-end churn analytics pipeline for an OTT subscription dataset (20+ KPIs), identifying a **28.6% overall churn rate** and surfacing that **monthly-contract subscribers churned at 55.6%** — 6.7x the 8.3% annual-contract rate — directly attributing **$73.94/mo in MRR leakage** and **$2,047 in CLTV erosion** to at-risk customers, enabling a targeted contract-migration retention strategy.

**Applicable industries:** E-commerce, SaaS, Fintech, Adtech

---

## 📁 Suggested Repo Structure

```
churn-analysis/
├── data/                  # raw & cleaned datasets (or SQLite db)
├── notebooks/             # EDA, feature engineering, analysis notebooks
├── sql/                   # SQL queries for extraction & KPIs
├── visuals/               # charts and exported plots
├── report/                # final slide deck / executive summary
└── README.md
```

---

## ▶️ How to Run

```bash
# 1. Clone the repo
git clone <repo-url>
cd churn-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn

# 3. Run the analysis notebook / script
jupyter notebook notebooks/churn_analysis.ipynb
```
