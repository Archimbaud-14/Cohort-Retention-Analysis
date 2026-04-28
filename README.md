# 🔄 Cohort Retention Analysis on Brazilian E-Commerce Data

> Merge multiple transaction tables, build monthly cohort analysis and track customer retention over time.

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.3-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Level](https://img.shields.io/badge/Level-Advanced-red)

---

## 📖 About
Cohort retention analysis on **96.5K delivered orders** from Brazilian e-commerce platform Olist. Merges 6 tables, builds cohort retention matrix, analyzes delivery impact on reviews, and segments by product category.

## 📊 Datasets Used
| Table | Rows | Key Columns |
|-------|------|-------------|
| `olist_orders_dataset.csv` | 99K | order_id, customer_id, timestamps |
| `olist_order_items_dataset.csv` | 113K | order_id, product_id, price |
| `olist_order_reviews_dataset.csv` | 100K | order_id, review_score |
| `olist_customers_dataset.csv` | 99K | customer_unique_id |
| `olist_products_dataset.csv` | 33K | product_id, category |
| `product_category_name_translation.csv` | 71 | PT → EN translation |

> 📥 **Download:** [Brazilian E-Commerce — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
> Place all `olist_*.csv` files and `product_category_name_translation.csv` in this folder

## 📁 Structure
```
├── 📓 Cohort_Retention_Analysis.ipynb
├── 📝 note.md · 📄 README.md
├── 📊 olist_*.csv (6 datasets)
├── 🖼️ chart1_cohort_retention_heatmap.png   # Retention heatmap
├── 🖼️ chart2_cohort_sizes.png              # Cohort size bar
├── 🖼️ chart3_review_by_delivery.png        # Review vs delivery
└── 🖼️ chart4_retention_curve_top3.png      # ⭐ Retention curves
```

## 🔍 Key Findings
| Metric | Value |
|--------|-------|
| 📉 Month-1 Retention | ~3.2% |
| 🚚 Avg Delivery | ~12 days |
| ⭐ Avg Review | 4.09/5 |
| 📦 Delivered Orders | ~96.5K |

## ✅ Deliverables
- [x] Multi-table merge pipeline
- [x] Cohort retention heatmap
- [x] Cohort size bar chart
- [x] Review score by delivery time
- [x] note.md with retention findings
- [x] ⭐ Category segmentation (Electronics vs Fashion)
- [x] ⭐ Retention curve for top 3 cohorts

---
<p align="center"><i>Built with 🐍 Python | 📊 pandas | 🎨 matplotlib + seaborn</i></p>
