# Retail Sales Data Analysis (EDA)

An end-to-end **Exploratory Data Analysis (EDA)** project built with Python, Pandas, NumPy, Matplotlib, Seaborn, and Jupyter Notebook to analyse retail sales transactions, customer demographics, product category performance, numerical correlations, and actionable business insights.

![Executive Summary Dashboard](visualizations/executive_summary_dashboard.png)

---

## Key Metrics Snapshot

| Metric | Value |
| :--- | :--- |
| **Total Transactions** | `1,000` (`1,000` unique customers) |
| **Total Revenue** | `$456,000` (`$454,470` in 2023 + `$1,530` on `2024-01-01`) |
| **Average Order Value** | `$456.00` (Median: `$135.00`, Mode: `$50`) |
| **Total Units Sold** | `2,514` |
| **Date Range** | `2023-01-01` to `2024-01-01` |
| **Data Quality** | `0` missing values · `0` duplicates · `0` invalid dates |

---

## Project Objective

Analyse real retail sales transaction data to:
- Identify monthly and quarterly sales trends.
- Understand customer behaviour across age groups and gender.
- Compare revenue and unit sales across product categories.
- Measure correlations between numerical variables.
- Deliver specific, actionable business recommendations grounded in actual data.

---

## Technologies Used

- **Python** (`3.14` in `.venv`)
- **Pandas** (`3.0.6`)
- **NumPy** (`2.5.3`)
- **Matplotlib** (`3.11.2`)
- **Seaborn** (`0.13.2`)
- **Jupyter Notebook** (`1.1.1`)

*(Note: `numpy==2.5.3` and `pandas==3.0.6` are pinned in `requirements.txt` for compatibility with Windows Application Control policies.)*

---

## Project Structure

```text
Retail_Sales_Analysis/
│
├── dataset/
│   ├── retail_sales_dataset.csv
│   └── superstore_sales.csv
│
├── notebooks/
│   └── retail_sales_analysis.ipynb
│
├── reference_notebooks/
│   ├── retail-sales-dataset.ipynb
│   └── exercise-trend.ipynb
│
├── visualizations/
│   ├── executive_summary_dashboard.png
│   ├── monthly_sales_trend.png
│   ├── quarterly_sales_trend.png
│   ├── customer_age_distribution.png
│   ├── customer_gender_breakdown.png
│   ├── revenue_by_product_category.png
│   ├── top_10_best_selling_products.png
│   ├── correlation_heatmap.png
│   └── age_group_category_revenue_heatmap.png
│
├── README.md
└── requirements.txt
```

---

## Dataset Information & Source

- **File:** `dataset/retail_sales_dataset.csv`
- **Source:** Public Kaggle Retail Sales Dataset (mirrored at `https://raw.githubusercontent.com/Oragant/Retail-Sales-Dashboard/main/retail_sales_dataset.csv`)
- **Shape:** `1,000 rows × 9 columns`
- **Columns:** `Transaction ID`, `Date`, `Customer ID`, `Gender`, `Age`, `Product Category`, `Quantity`, `Price per Unit`, `Total Amount`
- **Consistency Check:** `Quantity * Price per Unit == Total Amount` holds for `100%` of rows (`1,000 / 1,000`).

### Supplementary Dataset (Top 10 Individual Products)
- **File:** `dataset/superstore_sales.csv`
- **Source:** Public Sample Superstore dataset (mirrored at `https://huggingface.co/s-a-n-08/superstoredataset1/resolve/main/Sample%20-%20Superstore.csv`)
- **Shape:** `9,994 rows × 21 columns` (`1,850` unique individual products)
- **Why used:** Because `retail_sales_dataset.csv` records only `Product Category` (`Beauty`, `Clothing`, `Electronics`) without individual product names or SKUs, `superstore_sales.csv` is used transparently in **Section 8** to fulfil the **Top 10 best-selling individual products** requirement using genuine SKU-level data.

---

## Analysis Summary & Visualisations

### 1. Time Series Analysis (2023 Full Year)
- **Peak Month:** **May 2023** (`$53,150`, `105` orders)
- **Lowest Month:** **September 2023** (`$23,620`, `65` orders)
- **Peak Quarter:** **Q4 2023** (`$126,190`), rebounding **+31.4%** from **Q3 2023** (`$96,045`)
- *(Note: The 2 partial-year records on `2024-01-01` totaling `$1,530` are excluded from the full-year 2023 trend charts.)*

![Monthly Sales Trend](visualizations/monthly_sales_trend.png)
![Quarterly Sales Trend](visualizations/quarterly_sales_trend.png)

### 2. Customer Demographics
- **Gender:** Balanced split — **Female: `510` (`51.0%`, `$232,840`)** vs. **Male: `490` (`49.0%`, `$223,160`)**, with nearly identical average order value (`$456.55` vs. `$455.43`).
- **Age Groups:** **46–55** generates the highest total revenue (`$100,690`, `229` customers), while **18–25** has the highest average spend per transaction (`$500.30`).

![Customer Age Distribution](visualizations/customer_age_distribution.png)
![Customer Gender Breakdown](visualizations/customer_gender_breakdown.png)

### 3. Product Category Performance

| Product Category | Transactions | Units Sold | Total Revenue | Share | Avg Order Value |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Electronics** | `342` | `849` | `$156,905` | `34.4%` | `$458.79` |
| **Clothing** | `351` | `894` | `$155,580` | `34.1%` | `$443.25` |
| **Beauty** | `307` | `771` | `$143,515` | `31.5%` | `$467.48` |

![Revenue by Product Category](visualizations/revenue_by_product_category.png)

#### Top 10 Best-Selling Individual Products (`superstore_sales.csv`)
- **#1 Product:** `Canon imageCLASS 2200 Advanced Copier` (**`$61,599.82`**, `20` units sold) — more than **double** #2 (`Fellowes PB500 Electric Punch Plastic Comb Binding Machine`, **`$27,453.38`**).
- High-value office technology and binding equipment dominate the Top 10 revenue list.

![Top 10 Best-Selling Individual Products](visualizations/top_10_best_selling_products.png)

### 4. Correlation Heatmap
- **`Price per Unit` vs. `Total Amount` (`r = +0.85`):** Strong positive correlation — unit price is the primary revenue driver.
- **`Quantity` vs. `Total Amount` (`r = +0.37`):** Moderate positive correlation.
- **`Age` vs. spend/quantity (`r = -0.02` to `-0.06`):** Virtually zero linear correlation.

![Correlation Heatmap](visualizations/correlation_heatmap.png)

### 5. Additional Insight — Age Group × Product Category Revenue
- **26–35** generates the highest single segment cell: **`$39,975` in Clothing** (`40.6%` of their spending).
- **46–55** leads in **Beauty (`$34,720`)** and **Electronics (`$35,485`)**.
- **56–64** spends heavily on **Electronics (`$33,480`)**, but nearly half as much on **Beauty (`$17,870`)** compared to 46–55.

![Age Group vs Product Category Revenue Heatmap](visualizations/age_group_category_revenue_heatmap.png)

---

## Actionable Business Recommendations

1. **Run Targeted Q3 / September Recovery Promotions:** Launch limited-time September vouchers and seasonal bundles to lift order volume during the annual trough (`$23,620` in September / `$96,045` in Q3 vs. `$126,190` in Q4).
2. **Segment Category Marketing by Age Group:** Target **Clothing** campaigns to ages **26–35**, **Beauty** skincare lines to **46–55** (and entry-level offers to **56–64**), and high-ticket **Electronics** bundles to **18–25** and **36–55**.
3. **Upsell Higher-Value Items & Capture SKU-Level Data:** Offer checkout upsells from the `$50` mode price tier to `$300–$500` items to raise median order value (`$135`), and record individual `Product ID` / `Product Name` in future POS exports to enable true Top 10 product analysis.

---

## How to Run the Project

### Option 1: Jupyter Notebook (PowerShell)

```powershell
# 1. Open the project folder
cd "c:\Users\HP\OneDrive\Desktop\Retail_Sales_Analysis"

# 2. Create and activate virtual environment (first time only if .venv does not exist)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter Notebook
jupyter notebook
```

Open `notebooks/retail_sales_analysis.ipynb` and select **`Kernel → Restart & Run All`**.

### Option 2: VS Code
1. Open `Retail_Sales_Analysis/` in VS Code.
2. Open `notebooks/retail_sales_analysis.ipynb`.
3. Select the `.venv` Python interpreter in the top-right corner.
4. Click **Run All**.

---

## Conclusion

This project delivers a clean, fully executed, beginner-friendly EDA fulfilling **all 9/9 items** in the Task 1 EDA checklist using genuine datasets (`retail_sales_dataset.csv` and supplementary `superstore_sales.csv`), verified statistics, **8 saved charts**, Markdown observations after every visual, and **3 data-backed business recommendations**.
