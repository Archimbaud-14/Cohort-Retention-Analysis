# 📝 Note: Cohort Retention Analysis on Brazilian E-Commerce Data

## Methodology

### 1. Multi-Table Merge
- **orders** (99K) → merged with **customers** (customer_unique_id)
- → merged with **order_items** (product_id, price, freight)
- → merged with **reviews** (review_score, deduplicated per order)
- → merged with **products** + **category_translation** (English category names)
- Filtered to `order_status = 'delivered'` only (~96.5K rows)

### 2. Feature Engineering
- Converted `order_purchase_timestamp` to datetime
- Extracted `order_month` (YearMonth period)
- Calculated `delivery_days` = delivered_date − purchase_date

### 3. Cohort Construction
- **CohortMonth**: Each customer's first purchase month
- **CohortIndex**: Months elapsed since first purchase (0, 1, 2, ...)
- Built pivot table: CohortMonth × CohortIndex → unique customer count

### 4. Retention Rate
- Normalized: each row divided by cohort size (CohortIndex = 0)
- Converted to percentage for heatmap visualization

### 5. Delivery Time vs Review Score
- Created delivery buckets: 0-7d, 8-14d, 15-21d, 22-30d, 31-60d, 60+d
- Computed average review score per bucket
- Calculated correlation coefficient

### 6. Visualizations

| # | Chart | File |
|---|-------|------|
| 1 | Heatmap | Cohort retention rates | `chart1_cohort_retention_heatmap.png` |
| 2 | Bar Chart | Cohort sizes | `chart2_cohort_sizes.png` |
| 3 | Bar Chart | Review score by delivery time | `chart3_review_by_delivery.png` |
| 4 | Line Chart ⭐ | Retention curve top 3 cohorts | `chart4_retention_curve_top3.png` |

---

## Key Findings

| Metric | Value |
|--------|-------|
| Delivered Orders | ~96.5K |
| Unique Customers | ~93K |
| Avg Month-1 Retention | ~3.2% |
| Avg Delivery Time | ~12 days |
| Avg Review Score | 4.09 |
| Delivery-Review Correlation | Negative (~-0.2) |

### Cohort Insights
- First cohort (2016-10): smallest (231 customers)
- Largest cohorts: 2017-08 to 2018-01 (5K+ each)
- Retention drops drastically after Month 0 → customers mostly buy once
- Brazil e-commerce = high churn market

---

## 💡 Business Insights

### 1. Ultra-Low Retention (~3% Month-1)
Most customers buy only once. Implement loyalty programs, post-purchase emails, personalized recommendations.

### 2. Delivery Speed = Customer Satisfaction
7-day delivery → 4.4★ review; 60+ days → <3.0★. Prioritize logistics improvements.

### 3. 2017 Q3–Q4 = Growth Period
Largest cohorts (5K+) but retention still low. Focus on quality acquisition, not just volume.

### 4. Category Retention Differences Are Marginal
Electronics and Fashion show similar low retention. Focus on consumable/subscription categories.

---

## Technical Stack
- **Python 3.13**: pandas, matplotlib, seaborn, numpy
- **Dataset**: Olist Brazilian E-Commerce (9 CSV files)
- **Source**: [Kaggle — Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

*Analysis completed April 2026*
