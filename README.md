# Olist E-Commerce Analytics

End-to-end data analytics project on the Brazilian Olist 
e-commerce dataset (100K+ orders, 2016–2018).

**Tech Stack:** Python · SQL · PostgreSQL · Power BI · 
Pandas · SciPy · Statsmodels · Matplotlib · Seaborn

---

## Project Structure

| Analysis | File | Key Finding |
|----------|------|-------------|
| A/B Test | `olist_ab_test_analysis.ipynb` | Credit card AOV 67% higher than voucher (p < 0.0001) |
| RFM Segmentation | `olist_rfm_analysis.ipynb` | 96.5% single-order rate — retention is #1 business problem |
| Revenue Forecast | `olist_revenue_forecast.ipynb` | ARIMA forecast ~R$1M/month, revenue plateau detected |

---

## Analysis 1: A/B Test — Payment Type vs Order Value

**Objective:** Test whether voucher orders have significantly 
different order values vs credit card orders.

**Method:** Shapiro-Wilk normality check → Mann-Whitney U test

| Metric | Credit Card | Voucher |
|--------|------------|---------|
| Sample Size | 76,505 | 3,866 |
| Mean AOV | R$163.94 | R$98.15 |
| Median AOV | R$107.08 | R$64.81 |

- p-value: < 0.0001 (statistically significant)
- Effect size: 0.34 (moderate)
- Credit card AOV is **67% higher** than voucher AOV

**Recommendations:**
1. Avoid blanket voucher discounts — restrict to high-AOV categories
2. Prioritize credit card checkout optimization and EMI options
3. Set minimum order value floor for voucher eligibility

![A/B Test Results](ab_test_results.png)

---

## Analysis 2: RFM Customer Segmentation

**Objective:** Segment 96K+ customers by recency and monetary 
behavior to identify retention opportunities.

| Segment | Count | Avg Recency (days) | Avg Spend (R$) |
|---------|-------|--------------------|----------------|
| At-Risk High Value | 15,039 | 397 | R$300 |
| Champions | 15,991 | 93 | R$295 |
| Loyal Customers | 19,287 | 170 | R$171 |
| Needs Attention | 15,299 | 308 | R$79 |
| Lost Cheap | 15,941 | 398 | R$55 |
| New Customers | 14,920 | 92 | R$54 |

**Key Finding:** 96.5% of customers ordered only once.

**Recommendations:**
1. Win-back campaign for At-Risk High Value (15K customers, R$300 avg spend)
2. Loyalty program for Champions to convert repeat purchases
3. Discontinue broad discounts — Lost Cheap segment shows low LTV

![RFM Analysis](rfm_analysis.png)

---

## Analysis 3: Revenue Forecasting (ARIMA)

**Objective:** Forecast next 6 months of revenue using 
23 months of historical data.

**Model:** ARIMA(1,1,1)  
**Training:** Oct 2016 – Aug 2018  
**Forecast:** Sep 2018 – Feb 2019

| Month | Forecast |
|-------|----------|
| Sep 2018 | R$1,012,311 |
| Oct 2018 | R$990,797 |
| Nov 2018 | R$1,008,005 |
| Dec 2018 | R$994,241 |

**Key Finding:** Revenue has plateaued at ~R$1M/month after 
strong 2016-2017 growth. New customer acquisition strategy 
needed to resume growth.

![Revenue Forecast](revenue_forecast.png)

---

## Power BI Dashboard

2-page interactive dashboard built on PostgreSQL views:

**Page 1 — Executive Overview**
- Total orders, revenue, avg rating KPIs
- Monthly revenue trend
- Regional customer distribution

**Page 2 — Operational Insights**
- Customer retention by cohort
- Late delivery % by month
- Top 10 sellers by revenue

---

## Dataset

Brazilian E-Commerce Public Dataset by Olist  
Source: [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)  
Size: 100K+ orders · 9 tables · 2016–2018
