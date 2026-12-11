# 🛒 Superstore Sales — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

An end-to-end Exploratory Data Analysis (EDA) of retail sales data, uncovering **why certain categories,
regions, and products underperform on profit despite healthy revenue** — and translating that into
concrete, actionable business recommendations.

📓 [View the full notebook](notebook/EDA_Superstore.ipynb) &nbsp;|&nbsp;
📄 [Read the formatted report (PDF)](report/Superstore_EDA_Report.pdf)

---

## ⚡ Highlights

| Finding | Evidence |
|---|---|
| Furniture has a thin margin | ~2.4% vs. ~17% for other categories |
| Central discounts the most | 24% average vs. 11% in West |
| Tables is the largest loss | over $17,000 in losses |
| Deep discounts rarely pay off | profitability becomes rare above 50–60% discount |

---

## 📌 Project Overview

| | |
|---|---|
| **Dataset** | [Superstore Sales Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) — 9,994 retail orders, 2014–2017 |
| **Objective** | Identify the business, product, and regional drivers of profitability (or lack of it) |
| **Tools** | Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook |
| **Techniques** | Data cleaning, univariate/bivariate analysis, time-series trends, correlation analysis, root-cause drill-down |

---

## 🔍 The Core Finding

> **Discounting is quietly eroding profit in specific, identifiable parts of the business** — even
> while overall revenue looks healthy and continues to grow year over year.

This project traces that single insight through four layers of the data — **category → region →
sub-category → individual order** — to find the exact products and decisions responsible for it.

---

## 🧠 Key Insights

### 1. Furniture looks fine on revenue — until you check the profit
Furniture generates sales comparable to Office Supplies and Technology, but returns a profit margin of
just **~2.4%**, versus ~17% for the other two categories. The cause: Furniture carries the **highest
average discount rate (17.4%)** of any category.

<img src="images/01_category_sales_profit.png" width="700">
<img src="images/02_category_discount.png" width="480">

### 2. The exact same pattern repeats at the regional level
**Central region** has the lowest total profit of all four regions, despite moderate sales — and again,
it's tied to discounting: Central's average discount rate (**24%**) is more than double West's (**11%**),
the strongest-performing region.

<img src="images/03_region_sales_profit.png" width="700">
<img src="images/04_region_discount.png" width="480">

### 3. Statistics confirm the pattern isn't a coincidence
| Relationship | Correlation (r) | Interpretation |
|---|---|---|
| Discount ↔ Profit | **-0.22** | Weak-to-moderate negative — higher discount tends to reduce profit |
| Sales ↔ Profit | **+0.48** | Moderate positive — bigger orders tend to be more profitable |
| Quantity ↔ Sales | **+0.20** | Weak — order value is driven by *what's* bought, not how many units |

<img src="images/08_correlation_heatmap.png" width="420">
<img src="images/09_discount_vs_profit.png" width="480">

Order-level data shows profitability becomes rare once discount exceeds roughly **50–60%**.

### 4. The loss traces to two specific products
Drilling down to sub-category level pinpoints **Tables** and **Bookcases** as the *only* sub-categories
operating at a net loss in the entire dataset — **Tables alone accounts for over $17,000 in losses.**

<img src="images/05_subcategory_profit.png" width="650">

### 5. Revenue is geographically concentrated
**California and New York** dominate state-level sales — California alone generates nearly **500x** the
revenue of the lowest-performing state.

<img src="images/10_top_states.png" width="650">

### 6. Growth is real, but seasonality isn't where you'd expect
Total sales grew **~50% from 2014 to 2017**. Contrary to the common assumption of a holiday-driven
(Nov/Dec) peak, calendar-month averages across all four years show **March** as the most consistently
strong month.

<img src="images/07_yearly_seasonality.png" width="700">

### 7. Total vs. average profit tell opposite stories for shipping mode
**Standard Class** wins on *total* profit — purely due to order volume. On a **per-order** basis,
**First Class** is actually the most profitable shipping method.

<img src="images/11_shipmode_comparison.png" width="700">

---

## ✅ Recommendations

1. **Review Furniture's discount policy**, especially for Tables and Bookcases — the only net-loss sub-categories.
2. **Investigate Central region's elevated discounting** (24% vs. West's 11%) and align it closer to top-performing regions.
3. **Protect the California/New York customer base** while investing in mid-tier states (Texas, Washington) to reduce revenue concentration risk.
4. **Study what drives March's strong performance** and evaluate replicating it in other months.
5. **Factor per-order profitability — not just totals — into shipping strategy**, given First Class's higher average margin.

---

## 🗂️ Repository Structure

```
superstore-sales-eda/
├── README.md                          → You are here
├── notebook/
│   └── EDA_Superstore.ipynb           → Full analysis, step by step, with all outputs
├── data/
│   └── Sample_-_Superstore.csv        → Source dataset
├── images/
│   └── *.png                          → All charts used in this README/report
├── report/
│   ├── Superstore_EDA_Report.docx     → Formatted business report (Word)
│   └── Superstore_EDA_Report.pdf      → Same report (PDF)
├── requirements.txt                   → Python dependencies
└── .gitignore
```

---

## ▶️ How to Run This Project

```bash
# 1. Clone the repository
git clone https://github.com/LavitDecoded/superstore-sales-eda.git
cd superstore-sales-eda

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the notebook
jupyter notebook notebook/EDA_Superstore.ipynb
```

---

## 🛠️ Skills Demonstrated

`Data Cleaning` · `Pandas (groupby, aggregation, merging)` · `Data Visualization (Matplotlib, Seaborn)` ·
`Univariate & Bivariate Analysis` · `Time-Series Analysis` · `Correlation Analysis` ·
`Root-Cause / Drill-Down Analysis` · `Business Insight Communication`

---

## 👤 Author

**LavitDecoded**
GitHub: [@LavitDecoded](https://github.com/LavitDecoded)

---

## 📜 License

This project is licensed under the [MIT License](LICENSE) — feel free to use the code and notebook
structure for your own learning or portfolio projects.
