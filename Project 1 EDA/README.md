# 📊 Advanced EDA & Feature Engineering

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Latest-150458?logo=pandas)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** and **Feature Engineering** on a real-world dataset to uncover patterns, relationships, and insights. The analysis covers data cleaning, statistical summaries, visualisations, and the creation of meaningful new features to prepare data for downstream machine learning tasks.

---

## 🎯 Problem Statement

Raw data is rarely clean or analysis-ready. Before building any model, it is essential to:

- Understand the structure, quality, and distribution of the data
- Identify and handle missing values, duplicates, and outliers
- Discover relationships and correlations between features
- Engineer new features that improve model performance
- Summarise findings in a clear, concise report

---

## 📂 Project Structure

```
Project 1 EDA/
│
├── Data/
│   └── Dataset for Data Analytics.xlsx    # Raw dataset
│
├── Notebooks/
│   └── Advanced EDA & Feature Engineering.ipynb
│
├── Report/
│   ├── One_Page_EDA_Report.pdf            # Concise one-page summary
│   └── Data Science Project 1.pdf         # Full project report
│
└── README.md
```

---

## 📊 Dataset

| Property | Details |
|----------|---------|
| **File** | `Dataset for Data Analytics.xlsx` |
| **Format** | Microsoft Excel (.xlsx) |
| **Location** | `Data/` folder |

---

## 🔧 Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading, cleaning, manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Visualisations |
| `seaborn` | Statistical plots |
| `openpyxl` | Reading Excel files |

---

## 🚀 Project Workflow

```
Raw Dataset (Excel)
        │
        ▼
┌─────────────────────────┐
│  Data Overview          │
│  • Shape & dtypes       │
│  • Missing values       │
│  • Duplicate rows       │
│  • Unique value counts  │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Data Cleaning          │
│  • Handle nulls         │
│  • Fix data types       │
│  • Remove duplicates    │
│  • Outlier detection    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Exploratory Analysis   │
│  • Distributions        │
│  • Correlation heatmap  │
│  • Category breakdown   │
│  • Bivariate analysis   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Feature Engineering    │
│  • New derived features │
│  • Encoding categoricals│
│  • Binning / grouping   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Insights & Report      │
│  • One-page summary     │
│  • Full project PDF     │
└─────────────────────────┘
```

---

## 📈 Key EDA Steps Covered

- ✅ Dataset shape, data types, and basic statistics
- ✅ Missing value analysis with percentage breakdown
- ✅ Duplicate row detection and removal
- ✅ Distribution plots for numerical features (histograms + KDE)
- ✅ Box plots for outlier detection
- ✅ Count plots for categorical features
- ✅ Correlation heatmap across numerical columns
- ✅ Bivariate analysis (scatter plots, group comparisons)
- ✅ Feature engineering — derived columns, encoding, binning
- ✅ Skewness analysis

---

## ▶️ How to Run

**1. Clone the repository**
```bash
git clone https://github.com/your-username/project-1-eda.git
cd project-1-eda
```

**2. Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

**3. Place the dataset**
- Ensure `Dataset for Data Analytics.xlsx` is inside the `Data/` folder

**4. Open and run the notebook**
```bash
jupyter notebook "Notebooks/Advanced EDA & Feature Engineering.ipynb"
```

---

## 📄 Reports

| File | Description |
|------|-------------|
| `Report/One_Page_EDA_Report.pdf` | Quick one-page summary of key findings |
| `Report/Data Science Project 1.pdf` | Full detailed project report |

---

## 🙋 Author

**Divesh**
Data Science Internship — DecodeLabs
> *Project 1 of the Data Science Internship Program*
