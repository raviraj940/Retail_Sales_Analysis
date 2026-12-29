# Retail Sales Data Analysis

An Exploratory Data Analysis (EDA) project built with Python, Pandas, NumPy, Matplotlib, Seaborn, and Jupyter Notebook to uncover retail sales trends, customer demographics, product category performance, numerical correlations, and actionable business insights.

## Project Objective

Analyse genuine retail sales transaction data to:
- Identify monthly and quarterly sales trends.
- Understand customer behaviour across age groups and gender.
- Evaluate revenue and unit performance by product category.
- Examine correlations between numerical variables.
- Provide specific, actionable business recommendations grounded strictly in actual findings.

## Technologies Used

- **Python** (3.14, run inside `.venv`)
- **Pandas** (`3.0.6`)
- **NumPy** (`2.5.3`)
- **Matplotlib** (`3.11.2`)
- **Seaborn** (`0.13.2`)
- **Jupyter Notebook** (`1.1.1`)

*(Note: `numpy==2.5.3` and `pandas==3.0.6` are pinned in `requirements.txt` for compatibility with Windows Application Control policies.)*

## Project Folder Structure

```text
Retail_Sales_Analysis/
│
├── dataset/
│   └── retail_sales_dataset.csv
│
├── notebooks/
│   └── retail_sales_analysis.ipynb
│
├── reference_notebooks/
│   ├── retail-sales-dataset.ipynb
│   └── exercise-trend.ipynb
│
├── visualizations/
│   ├── monthly_sales_trend.png
│   ├── quarterly_sales_trend.png
│   ├── customer_age_distribution.png
│   ├── customer_gender_breakdown.png
│   ├── revenue_by_product_category.png
│   ├── correlation_heatmap.png
│   └── age_group_category_revenue_heatmap.png
│
├── README.md
└── requirements.txt
```

## Dataset Information & Source

- **File:** `dataset/retail_sales_dataset.csv`
- **Source:** Public Kaggle Retail Sales Dataset (mirrored at `https://raw.githubusercontent.com/Oragant/Retail-Sales-Dashboard/main/retail_sales_dataset.csv`)
- **Size:** `1,000 rows × 9 columns` (`1,000` unique transactions, `1,000` unique customers)
- **Date Range:** `2023-01-01` to `2024-01-01` (`998` records in 2023; `2` partial-year records on `2024-01-01` totaling `$1,530`)
- **Columns:** `Transaction ID`, `Date`, `Customer ID`, `Gender`, `Age`, `Product Category`, `Quantity`, `Price per Unit`, `Total Amount`
- **Data Quality:** `0` missing values, `0` duplicate rows, `0` invalid dates, and `Quantity * Price per Unit == Total Amount` holds for all `1,000` rows.

> **Known Limitation (Task 5 — Top 10 Individual Products):** The dataset contains only `Product Category` (`Beauty`, `Clothing`, `Electronics`) and does **not** include individual product names or SKUs. Therefore, Top 10 individual best-selling products cannot be computed without inventing data. Product analysis is performed at the `Product Category` level.

## Analysis Performed

1. **Initial Data Inspection:** First/last 5 rows, shape, data types, missing values, duplicates, date validity, and calculation consistency.
2. **Descriptive Statistics:** Mean, median, mode, standard deviation, min, and max for `Age`, `Quantity`, `Price per Unit`, and `Total Amount`.
3. **Time Series Analysis:** Full-year 2023 monthly revenue trend (with 3-month moving average) and quarterly revenue trend line charts.
4. **Customer Demographics:** Age histogram, age group distribution (`18–25`, `26–35`, `36–45`, `46–55`, `56–64`), and gender count/revenue breakdown.
5. **Product Analysis:** Revenue and units sold by `Product Category` (bar charts) with explicit documentation of the missing SKU/product-name column.
6. **Correlation Heatmap:** Pearson correlation matrix and Seaborn heatmap for numerical variables.
7. **Additional Visualisation:** Age Group × Product Category Revenue Heatmap revealing segment-level category preferences.
8. **Business Insights & Recommendations:** Markdown observations after every chart plus 3 data-backed, actionable business recommendations.

## Visualisations Generated

- `visualizations/monthly_sales_trend.png`
- `visualizations/quarterly_sales_trend.png`
- `visualizations/customer_age_distribution.png`
- `visualizations/customer_gender_breakdown.png`
- `visualizations/revenue_by_product_category.png`
- `visualizations/correlation_heatmap.png`
- `visualizations/age_group_category_revenue_heatmap.png`

## Key Findings (Based on Actual Results)

- **Total Revenue:** `$456,000` across `1,000` transactions (`$454,470` in 2023 across `998` transactions).
- **Pricing vs. Volume:** `Price per Unit` strongly correlates with `Total Amount` (`r = +0.85`), while `Quantity` shows a moderate correlation (`r = +0.37`). Most orders cluster around lower unit prices (mode `$50`, median total `$135` vs. mean `$456`).
- **Seasonality (2023):** Revenue peaked in **May (`$53,150`)** and **Q4 (`$126,190`)**, and dipped in **September (`$23,620`)** and **Q3 (`$96,045`)**. Q4 rebounded by **+31.4%** over Q3.
- **Customer Demographics:** Gender split is balanced (**51.0% Female** / `$232,840`, **49.0% Male** / `$223,160`). Ages **46–55** generate the most total revenue (`$100,690`), while **18–25** has the highest average order value (`$500.30`).
- **Category Performance:** **Electronics** (`$156,905`, `34.4%`), **Clothing** (`$155,580`, `34.1%`), and **Beauty** (`$143,515`, `31.5%`) are close overall, but **26–35** peaks in Clothing (`$39,975`) while **56–64** spends nearly half as much on Beauty (`$17,870`) as **46–55** (`$34,720`).

## How to Run the Project

1. **Create and activate a virtual environment** (Windows PowerShell):
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. **Install dependencies**:
   ```powershell
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook**:
   ```powershell
   jupyter notebook
   ```
   Open `notebooks/retail_sales_analysis.ipynb` and run all cells (`Kernel → Restart & Run All`).

## Conclusion

The project provides a clean, reproducible, beginner-friendly EDA of 1,000 retail transactions with verified calculations, publication-ready charts, and actionable recommendations. Collecting SKU-level product identifiers in future datasets will enable true Top 10 product-level analysis.
