# 🛍️ Customer Segmentation using Unsupervised Learning

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0%2B-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview

This project applies **Unsupervised Machine Learning** techniques to segment customers based on their demographics, spending behaviour, and campaign responses. By identifying distinct customer groups, businesses can design targeted marketing strategies for each segment.

---

## 🎯 Problem Statement

Retail businesses serve thousands of customers with very different needs and behaviours. A one-size-fits-all marketing approach is inefficient. The goal of this project is to:

- Discover natural groupings of customers from historical data
- Profile each segment based on income, spending, age, and purchasing habits
- Provide actionable insights to help the marketing team target the right customers

---

## 📂 Project Structure

```
Customer-Segmentation/
│
├── Data/
│   ├── marketing_campaign.csv          # Raw dataset
│   └── Customer_Segmentation_Result.csv  # Final dataset with cluster labels
│
├── Notebooks/
│   └── Unsupervised_Learning_Customer_Segmentation.ipynb
│
├── Charts/
│   ├── 01_Data_Type_Distribution.png
│   ├── 03_Education_Distribution.png
│   ├── 04_Marital_Status.png
│   ├── 05_Total_Spending_Category.png
│   ├── 06_Correlation_Heatmap.png
│   ├── 07_Income_Distribution.png
│   ├── 08_Age_Distribution.png
│   ├── 09_Total_Spending_Distribution.png
│   ├── 10_Income_vs_TotalSpending.png
│   ├── 11_Age_vs_TotalSpending.png
│   ├── 12_Recency_vs_Spending.png
│   ├── 13_Purchase_Channel.png
│   ├── 14_Campaign_Acceptance.png
│   ├── 15_Pairplot.png
│   ├── 16_Explained_Variance.png
│   ├── 17_Cumulative_Variance.png
│   ├── 18_PCA_Projection.png
│   ├── 19_PCA_Loadings.png
│   ├── 20_Elbow_Method.png
│   ├── 21_Silhouette_Score.png
│   ├── 22_Cluster_Distribution.png
│   ├── 23_PCA_KMeans_Clusters.png
│   ├── 24_Cluster_Centroids.png
│   ├── 25_Cluster_Size.png
│   ├── 26_Income_by_Cluster.png
│   ├── 27_Spending_by_Cluster.png
│   ├── 28_Purchases_by_Cluster.png
│   ├── 29_Age_by_Cluster.png
│   └── Cluster_Profile.csv
│
├── Models/
│   ├── kmeans_model.pkl
│   ├── pca_model.pkl
│   └── scaler.pkl
│
└── README.md
```

---

## 📊 Dataset

| Property | Details |
|----------|---------|
| **Source** | IBM Marketing Campaign Dataset |
| **File** | `marketing_campaign.csv` |
| **Rows** | ~2,240 customers |
| **Columns** | 29 features |
| **Separator** | Tab-separated (`.csv` with `\t`) |

### Key Features Used

| Feature | Description |
|---------|-------------|
| `Income` | Annual household income |
| `Age` | Derived from Year_Birth |
| `Total_Spending` | Sum of spending across all product categories |
| `Total_Purchases` | Sum of web, catalog, and store purchases |
| `Children` | Total kids + teenagers at home |
| `Recency` | Days since last purchase |
| `Total_Accepted_Campaigns` | Number of campaigns accepted |
| `Education` | Education level (encoded) |
| `Marital_Status` | Marital status (encoded) |

---

## 🔧 Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` | Data manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Visualizations |
| `seaborn` | Statistical plots |
| `scikit-learn` | PCA, KMeans, StandardScaler, Silhouette Score |
| `joblib` | Model saving |

---

## 🚀 Project Workflow

```
Raw Data
   │
   ▼
Exploratory Data Analysis (EDA)
   │  ├── Distribution plots
   │  ├── Correlation heatmap
   │  └── Spending & campaign analysis
   │
   ▼
Feature Engineering
   │  ├── Age from Year_Birth
   │  ├── Total_Spending
   │  ├── Total_Purchases
   │  ├── Children, Family_Size
   │  └── Total_Accepted_Campaigns
   │
   ▼
Data Preprocessing
   │  ├── Missing value imputation (Income → median)
   │  ├── Outlier removal (Age > 90, IQR for Income)
   │  ├── Label Encoding (Education, Marital_Status)
   │  └── StandardScaler
   │
   ▼
Dimensionality Reduction (PCA)
   │  ├── Explained variance analysis
   │  └── Reduced to 2 components for visualization
   │
   ▼
K-Means Clustering
   │  ├── Elbow Method (K = 2 to 10)
   │  ├── Silhouette Score validation
   │  └── Final model with best K
   │
   ▼
Cluster Profiling & Insights
```

---

## 📈 Key Results

- **Optimal Clusters:** Determined using Elbow Method + Silhouette Score
- **Dimensionality Reduction:** PCA applied before clustering for cleaner separation
- **Cluster Profiles:** Each segment analysed by Income, Spending, Age, Purchases, and Recency

### Cluster Summary (example — actual values from your run)

| Cluster | Avg Income | Avg Spending | Avg Age | Profile |
|---------|-----------|-------------|---------|---------|
| 0 | Low | Low | Mid | Budget-conscious customers |
| 1 | High | High | Older | Premium / loyal customers |
| 2 | Mid | Mid | Younger | Occasional buyers |

> 📝 *Update this table with your actual cluster profile values from `Cluster_Profile.csv`*

---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/customer-segmentation.git
   cd customer-segmentation
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn joblib
   ```

3. **Place the dataset**
   - Add `marketing_campaign.csv` inside the `Data/` folder

4. **Create required folders**
   ```bash
   mkdir Charts Models
   ```

5. **Run the notebook**
   ```bash
   jupyter notebook Notebooks/Unsupervised_Learning_Customer_Segmentation.ipynb
   ```

---

## 💾 Saved Models

After running the notebook, the following files are saved in `Models/`:

| File | Description |
|------|-------------|
| `kmeans_model.pkl` | Trained KMeans clustering model |
| `pca_model.pkl` | Fitted PCA transformer |
| `scaler.pkl` | Fitted StandardScaler |

These can be loaded to predict the cluster for a new customer without retraining.

---

## 🙋 Author

**Divesh**
Internship Project — DecodeLabs
> *Built as part of the Data Science Internship Program*
