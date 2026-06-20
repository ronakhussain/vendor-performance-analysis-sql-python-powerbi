# Vendor Performance Analysis using Python and Power BI

Analyzing vendor efficiency and profitability to support strategic purchasing and inventory decisions using SQL, Python , and Power BI.

## 📑 Table of Contents

- [📌 Overview](#-overview)
- [📂 Project Structure](#-project-structure)
- [🛠️ Tech Stack](#️-tech-stack)
- [💡 Key Features](#-key-features)
- [📊 Exploratory Data Analysis](#-exploratory-data-analysis)
- [📈 Dashboard Highlights](#-dashboard-highlights)
- [🚀 How to Run](#-how-to-run)
- [📁 Outputs](#-outputs)
- [📌 Key Insights](#-key-insights)
- [📬 Contact](#-contact)

---

## 📌 Overview

This project focuses on analyzing vendor performance using sales and purchase data to uncover key business insights. It includes end-to-end data processing, from data ingestion and cleaning to exploratory data analysis (EDA) and automated summary generation.

Interactive dashboards were developed using Power BI to visualize vendor metrics and performance trends. The project culminates in a comprehensive report containing actionable insights to support data-driven decision-making and optimize vendor management.

---

## 📂 Project Structure

```text
vendor-performance-analysis-sql-python-powerbi/
│
├── data/
│   └── vendor_sales_summary.csv
│
├── notebooks/
│   ├── Exploratory Data Analysis.ipynb
│   └── Vendor Performance Analysis.ipynb
│
├── scripts/
│   ├── get_vendor_summary.py
│   └── ingestion_db.py
│
├── dashboard/
│   └── vendor_performance_dashboard.pbix
│
├── reports/
│   └── Vendor Performance Report.pdf
│
└── README.md
```

---

## 🛠️ Tech Stack

### Programming
- Python

### Libraries
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

### Database
- SQLite
- SQL

### Visualization
- Power BI

### Environment
- Jupyter Notebook

---

## 💡 Key Features

- Automated data ingestion from SQLite database.
- Data cleaning and preprocessing using Pandas.
- Vendor summary generation using SQL and Python.
- Exploratory Data Analysis (EDA) with statistical techniques.
- Vendor contribution and Pareto analysis.
- Inventory and profit margin analysis.
- Confidence Interval and Hypothesis Testing.
- Interactive Power BI dashboard.
- Professional report generation.

---

## 📊 Exploratory Data Analysis

The analysis includes:

- Sales vs Purchase analysis.
- Profit Margin analysis.
- Gross Profit calculation.
- Inventory turnover analysis.
- Unsold inventory valuation.
- Top vendor contribution analysis.
- Pareto chart visualization.
- Distribution plots and box plots.
- Statistical analysis using confidence intervals and t-tests.

---

## 📈 Dashboard Highlights

The Power BI dashboard provides:

- Total Sales and Purchase KPIs.
- Gross Profit and Profit Margin metrics.
- Vendor-wise sales analysis.
- Purchase contribution analysis.
- Inventory performance metrics.
- Dynamic filtering and interactive visualizations.
- Business insights for vendor optimization.

---

## 🚀 How to Run

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/vendor-performance-analysis-sql-python-powerbi.git
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy
```

### 3. Run Python Scripts

```bash
python scripts/get_vendor_summary.py
```

### 4. Execute Jupyter Notebooks

Open:

- `Exploratory Data Analysis.ipynb`
- `Vendor Performance Analysis.ipynb`

### 5. Open Dashboard

Open:

```text
dashboard/vendor_performance_dashboard.pbix
```

using Microsoft Power BI Desktop.

---

## 📁 Outputs

- ✅ Vendor Sales Summary Table
- ✅ Cleaned Dataset
- ✅ Exploratory Data Analysis
- ✅ Statistical Analysis
- ✅ Power BI Dashboard
- ✅ Final Business Report

---

## 📌 Key Insights

- A small number of vendors contribute a major portion of total purchases (Pareto Principle).
- High-performing vendors show significantly different profit margins compared to low-performing vendors.
- Several vendors have high unsold inventory, indicating locked capital.
- Inventory turnover and sales-to-purchase ratio provide insights into operational efficiency.
- Statistical analysis validates performance differences among vendor groups.

---

## 📬 Contact

For queries, suggestions, or collaboration, feel free to connect:

- **LinkedIn:** [linkedin.com/in/ironak1010](https://www.linkedin.com/in/ironak1010)
- **GitHub:** [github.com/ironak1010](https://github.com/ironak1010)

---

⭐ If you found this project useful, consider giving it a star!