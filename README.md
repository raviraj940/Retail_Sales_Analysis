# Retail Sales Data Analysis

A beginner-friendly Data Analytics project built with Python, Pandas, NumPy, Matplotlib, Seaborn, and Jupyter Notebook to analyze retail sales data.

## Folder Structure

```text
Retail_Sales_Analysis/
│
├── dataset/            # Place the retail sales CSV dataset here
├── notebooks/          # Jupyter Notebook for the analysis
├── visualizations/     # Saved chart images
├── README.md           # Project overview and setup instructions
└── requirements.txt    # Required Python packages
```

## Project Requirements

1. Load the retail sales dataset and inspect its shape, column data types, and missing values.
2. Calculate descriptive statistics for all numerical columns (mean, median, mode, standard deviation).
3. Perform time series analysis:
   - Monthly sales trends using line charts.
   - Quarterly sales trends using line charts.
4. Perform customer demographics analysis:
   - Customer age group distribution.
   - Gender breakdown.
5. Perform product analysis:
   - Top 10 best-selling products.
   - Revenue by product category using bar charts.
6. Create a correlation heatmap between numerical variables.
7. Create at least one additional useful visualization that reveals a non-obvious insight.
8. Add Markdown explanations and observations after every chart, plus a conclusion with at least 3 specific, actionable business recommendations based on actual findings.

## Setup Instructions

1. **Create and activate a virtual environment** (Windows PowerShell):
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. **Install dependencies**:
   ```powershell
   pip install -r requirements.txt
   ```
3. **Add the dataset**:
   Place your retail sales CSV file inside the `dataset/` folder.
4. **Launch Jupyter Notebook**:
   ```powershell
   jupyter notebook
   ```

## Notes

- All analysis, charts, and recommendations must be generated from the actual dataset in `dataset/`.
- If any required column is missing from the dataset, the limitation is documented instead of inventing data.
