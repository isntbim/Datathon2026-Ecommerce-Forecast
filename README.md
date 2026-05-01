# Datathon 2026 — Round 1

> Revenue Forecasting & Exploratory Data Analysis for an E-commerce Platform

## 👥 Đội thi: Người Đông Hà
**Đơn vị:** FPT University Ho Chi Minh City

**Thành viên thực hiện:**
* Trần Nguyễn Phương Linh (Leader / Business Analyst)
* Lê Trí Dũng (Data Scientist / Data Analyst)
* Thái Thành Nhân (Data Scientist)

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Dataset](#dataset)
- [Part 2 — EDA & Visualization](#part-2--eda--visualization)
- [Part 3 — Revenue Forecasting](#part-3--revenue-forecasting)
- [How to Reproduce](#how-to-reproduce)
- [Results](#results)

---

## Overview

This repository contains our submission for **Datathon 2026 Round 1**, which consists of two main deliverables:

| Part | Description | Notebook |
|------|-------------|----------|
| **Part 2** | Exploratory Data Analysis & Visualization | `Part2_EDA.ipynb` |
| **Part 3** | Daily Revenue Forecasting (2023-01 → 2024-07) | `Part3_Forecasting.ipynb` |

The project analyzes a multi-table e-commerce dataset spanning **2012–2022** and builds a forecasting model to predict daily revenue for the **2023–2024** test period.

---

## Repository Structure

```
├── Part2_EDA.ipynb            # EDA notebook (Part 2)
├── Part3_Forecasting.ipynb    # Forecasting notebook (Part 3)
├── requirements.txt           # Python dependencies
├── images/                    # Output charts and visualizations
│   ├── cell2_revenue_profit_trend.png
│   ├── cell2_profit_margin_volatility.png
│   ├── cell3_revenue_breakdown_subplots.png
│   ├── cell4_dual_axis_margin_vs_discount.png
│   ├── cell4_margin_discount_by_promo_status.png
│   ├── cell4_net_profit_by_promo_status.png
│   ├── cell4_promo_item_rate_over_time.png
│   ├── cell4_revenue_share_promo_pie.png
│   ├── cell5_return_rate_by_category.png
│   ├── cell5_return_reason_distribution_100pct.png
│   ├── cell6_discount_over_index_by_category.png
│   ├── cell6_discount_over_index_by_segment.png
│   ├── model_evaluation_and_forecast.png
│   ├── forecast_test_period.png
│   ├── actual_vs_pred_last_fold.png
│   ├── shap_summary_plot.png
│   └── shap_dependence_cogs_month.png
└── data/                      # Dataset (not included — see below)
```

---

## Dataset

The dataset is provided by the competition organizer and is **not included** in this repository. To reproduce the results, download the data from the [Kaggle competition page](https://www.kaggle.com/competitions/datathon-2026-round-1) and place the CSV files in a `data/` folder at the project root.

**Required files in `data/`:**

| File | Description |
|------|-------------|
| `sales.csv` | Daily Revenue & COGS (2012–2022, train) |
| `sales_test.csv` | Daily COGS (2023–2024, test) |
| `orders.csv` | Order-level data |
| `order_items.csv` | Line-item details per order |
| `products.csv` | Product catalog (category, segment) |
| `customers.csv` | Customer demographics |
| `geography.csv` | Geographic mapping |
| `promotions.csv` | Promotion campaigns (date ranges, discount values) |
| `returns.csv` | Return records |
| `sample_submission.csv` | Submission template |

---

## Part 2 — EDA & Visualization

**Notebook:** `Part2_EDA.ipynb`

The EDA covers four analytical dimensions across six cells:

| Cell | Analysis | Key Insight |
|------|----------|-------------|
| **Cell 2** | Business Performance Overview | Total Revenue ~16.4B; Avg Profit Margin ~13.8%; ~5.5% of months have negative profit |
| **Cell 3** | Revenue Breakdown by Category & Segment | Streetwear dominates (~80% revenue); Outdoor shows strong seasonal growth in Q4 |
| **Cell 4** | Impact of Discount & Promotion | Dual-axis Profit Margin vs Discount Rate; Promo vs No-Promo revenue split and net margin comparison |
| **Cell 5** | Return Behavior | Return rate by category; Return reason distribution (Wrong size, Defective, Changed mind, etc.) |
| **Cell 6** | Discount Over-Index | Which categories/segments are over- or under-represented in promotional sales relative to their revenue share |

---

## Part 3 — Revenue Forecasting

**Notebook:** `Part3_Forecasting.ipynb`

### Approach

- **Target transformation:** Predict `Markup = Revenue / COGS` instead of raw Revenue to stabilize predictions across varying sales volumes.
- **Ensemble model:** Average of **XGBoost** and **LightGBM** regressors to reduce variance.
- **Validation:** `TimeSeriesSplit(n_splits=5)` to respect temporal ordering.
- **Reproducibility:** `RANDOM_STATE = 42` used throughout.

### Feature Engineering (22 features)

| Group | Features |
|-------|----------|
| **Core** | `COGS` |
| **Time-based** | `year`, `month`, `day_of_week`, `quarter`, `is_weekend`, `day_of_year`, `week_of_year`, `is_month_end`, `month_sin`, `month_cos` |
| **Seasonality flags** | `is_high_discount_month`, `is_mega_sale_month` |
| **Promo mapping** | `is_promo_active`, `max_discount_value`, `num_active_promos` |
| **Historical proxies** | `return_rate_by_month`, `avg_refund_by_month`, `share_casual`, `share_genz`, `share_outdoor`, `share_streetwear` |

> **No data leakage:** All historical proxies are aggregated by month from 2012–2022 data and joined by `month` key — no future Revenue information is used.

### Model Explainability

SHAP values are used to explain feature contributions, highlighting how `COGS`, `month`, and seasonality flags drive Markup predictions.

---

## How to Reproduce

### 1. Prerequisites

- Python 3.10+
- pip

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Prepare data

Download the dataset from [Kaggle](https://www.kaggle.com/competitions/datathon-2026-round-1) and extract all CSV files into a `data/` folder at the project root.

### 4. Run notebooks

Run the notebooks **in order**:

```bash
# Option A: Jupyter Notebook
jupyter notebook Part2_EDA.ipynb
jupyter notebook Part3_Forecasting.ipynb

# Option B: Command line
jupyter nbconvert --to notebook --execute Part2_EDA.ipynb
jupyter nbconvert --to notebook --execute Part3_Forecasting.ipynb
```

The forecasting notebook will produce `data/submission.csv` ready for Kaggle upload.

---

## Results

### Cross-Validation Performance (Part 3)

| Metric | Value |
|--------|-------|
| **MAE** | 107,223 |
| **RMSE** | 166,121 |
| **R²** | 0.9945 |

### Per-Fold Breakdown

| Fold | MAE | RMSE | R² |
|------|-----|------|----|
| 1 | 122,408 | 220,868 | 0.9933 |
| 2 | 129,027 | 211,977 | 0.9955 |
| 3 | 88,910 | 139,459 | 0.9974 |
| 4 | 73,886 | 103,580 | 0.9955 |
| 5 | 121,884 | 154,720 | 0.9910 |
