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
| Furniture has a thin margin | ~2.5% vs. ~17% for other categories |
| Central discounts the most | 24% average vs. 11% in West |
| Tables is the largest loss | about -$17.7K |
| Deep discounts lose money | every line discounted 50% or more made a loss |

---

## 📌 Project Overview

| | |
|---|---|
| **Dataset** | [Superstore Sales Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) — 9,994 order lines across 5,009 orders, 2014–2017 |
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
just **~2.5%**, versus ~17% for the other two categories. A key factor: Furniture carries the **highest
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

Average profit per order line turns negative at discounts of **30% and above**, and no line discounted 50% or more made a profit.

### 4. Three sub-categories lose money
**Tables** (about -$17.7K), **Bookcases** (-$3.5K) and **Supplies** (-$1.2K) operate at a net loss, with
Tables by far the largest.

<img src="images/05_subcategory_profit.png" width="650">

### 5. Revenue is geographically concentrated
**California and New York** dominate state-level sales — California alone generates nearly **500x** the
revenue of the lowest-performing state.

<img src="images/10_top_states.png" width="650">

### 6. Sales grew, with a late-year peak
Total sales grew **~51% from 2014 to 2017**. Across the four years, **November, December and September**
had the highest total sales. March had the highest *average value per order line*, which is a different measure.

<img src="images/07_yearly_seasonality.png" width="700">

### 7. Total vs. average profit tell opposite stories for shipping mode
**Standard Class** wins on *total* profit — purely due to order volume. On a **per-order** basis,
**First Class** is actually the most profitable shipping method.

<img src="images/11_shipmode_comparison.png" width="700">

---

## ✅ Recommendations

1. **Tighten Furniture discounting**, starting with Tables and Bookcases.
2. **Align Central region's discounting** (24% average) more closely with West (11%).
3. **Require approval for discounts of 30% or more**, and test the effect on sales and profit.
4. **Review Supplies** to understand why it is loss-making.
5. **Plan stock and campaigns for the September, November and December peaks.**
6. **Reduce concentration risk** by developing states such as Texas and Washington.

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
