<div align="center">

# 📊 Sales Insights — Data Analysis Practice Project

### Python • SQL • Pandas • Data Visualisation • Business Insights

![Practice Project](https://img.shields.io/badge/Practice_Project-Synthetic_Data-10b981?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)

**By Poorvi Chauhan** — MSc Data Science for Business Analytics (EM Normandie)

> ⚠️ **Practice project:** All data is synthetic, generated for learning. This is not client work.

</div>

---

## 🎯 Business Problem
A retail business wants to know: **where does revenue come from, which categories/regions/channels perform best, and where is profit leaking?**

## 📈 Key Results (5,000 synthetic orders, 2025)

| KPI | Value |
|---|---:|
| Total Sales | **$1,588,658** |
| Total Profit | **$416,935** |
| Orders | **5,000** |
| Average Order Value | **$317.73** |
| Best Category | **Electronics** |
| Best Region | **South** |
| Best Channel | **Retail Store** |

## 🖼️ Dashboard Preview
![Monthly Sales Trend](images/monthly-sales-trend.png)
![Sales by Category](images/sales-by-category.png)
![Sales by Region](images/sales-by-region.png)
![Sales by Channel](images/sales-by-channel.png)

👉 **Interactive dashboard:** open [`dashboard.html`](dashboard.html)

## 🔍 Insights
1. **Electronics drives revenue** — highest sales, but thinner margins than Beauty/Fashion.
2. **South is the strongest region** — replicate its channel mix in weaker regions.
3. **Retail Store still beats Online** in this dataset — omnichannel matters.
4. **Discounts above 15%** erode profit quickly; cap blanket discounts, use targeted offers.
5. **Beauty has the best margin %** — small revenue, high profitability: a growth lever.

## 🛠️ Skills Demonstrated
- Data cleaning & KPI calculation with **Pandas**
- **SQL** aggregations, joins-ready schema, window-style ranking queries (`sql/analysis_queries.sql`)
- Visualisation with **Matplotlib** + interactive HTML dashboard
- Translating numbers into **business recommendations**

## 📁 Project Structure
```
data-analysis-sales-insights/
├── README.md
├── dashboard.html          # Interactive KPI dashboard
├── analysis.py             # End-to-end Python analysis
├── data/
│   ├── sales_data.csv      # 5,000 synthetic orders
│   ├── sales.db            # SQLite database
│   └── summary.json        # KPI summary
├── sql/analysis_queries.sql
├── notebooks/sales_analysis.ipynb
└── images/                 # Charts
```

## ▶️ Run It
```bash
pip install pandas matplotlib
python analysis.py
```

## 🚀 Next Steps
- Add cohort / RFM customer segmentation
- Forecast next-quarter sales (time-series)
- Publish as Power BI / Tableau dashboard

---
<div align="center"><b>Poorvi Chauhan</b> • Business Development • Data Science • Business Analysis<br>Practice project — synthetic data, made for learning & portfolio.</div>
