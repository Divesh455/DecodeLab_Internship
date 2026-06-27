# 🔍 Credit Card Fraud Detection using Machine Learning

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Latest-orange)
![Random Forest](https://img.shields.io/badge/Model-Random%20Forest-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project builds a **Credit Card Fraud Detection** system using supervised machine learning. The model is trained on real anonymised transaction data to classify each transaction as **fraudulent** or **legitimate**. The focus is on handling severe class imbalance and maximising detection of rare fraud cases.

---

## 🎯 Problem Statement

Credit card fraud causes billions of dollars in losses every year. Detecting fraud is challenging because:

- Fraudulent transactions are extremely rare (highly imbalanced dataset)
- False negatives (missed fraud) are far more costly than false positives
- The model must generalise well to unseen transaction patterns

The goal is to build a reliable classifier that detects fraud with high **Recall** and **Precision**, minimising missed fraud cases.

---

## 📂 Project Structure

```
Project 2 fraud_detection/
│
├── Data/
│   └── creditcard.csv                      # Raw transaction dataset
│
├── Models/
│   └── fraud_detection_rf.pkl              # Trained Random Forest model
│
├── Notebooks/
│   └── fraud_detection.ipynb               # Full project notebook
│
├── Report/
│   ├── Fraud_Detection_One_Page_Report.pdf # Concise one-page summary
│   └── Data Science Project 2.pdf          # Full project report
│
└── README.md
```

---

## 📊 Dataset

| Property | Details |
|----------|---------|
| **File** | `creditcard.csv` |
| **Format** | CSV |
| **Source** | Anonymised European credit card transactions |
| **Features** | 30 (V1–V28 PCA components + Time + Amount) |
| **Target** | `Class` — 0 = Legitimate, 1 = Fraud |
| **Class Imbalance** | ~0.17% fraud cases |

### Features

| Feature | Description |
|---------|-------------|
| `V1` – `V28` | PCA-transformed anonymised features |
| `Time` | Seconds elapsed since first transaction |
| `Amount` | Transaction amount |
| `Class` | Target — 0 (legitimate), 1 (fraud) |

---

## 🔧 Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Visualisations |
| `seaborn` | Statistical plots |
| `scikit-learn` | Model training, evaluation, preprocessing |
| `joblib` | Saving and loading the trained model |

---

## 🚀 Project Workflow

```
Raw Dataset (creditcard.csv)
        │
        ▼
┌─────────────────────────┐
│  Data Overview & EDA    │
│  • Shape & dtypes       │
│  • Class distribution   │
│  • Amount & Time plots  │
│  • Correlation heatmap  │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Data Preprocessing     │
│  • Check missing values │
│  • Scale Amount & Time  │
│  • Handle imbalance     │
│    (SMOTE / undersampl) │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Model Training         │
│  • Random Forest        │
│  • Train/Test Split     │
│  • Cross-validation     │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Model Evaluation       │
│  • Confusion Matrix     │
│  • Precision & Recall   │
│  • F1 Score             │
│  • ROC-AUC Curve        │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│  Save Model & Report    │
│  • fraud_detection_rf   │
│    .pkl saved           │
│  • PDF reports written  │
└─────────────────────────┘
```

---

## 📈 Key Results

- **Model:** Random Forest Classifier
- **Evaluation Focus:** Recall (minimise missed fraud) + Precision + ROC-AUC
- **Class Imbalance Handling:** Applied to ensure fraud cases are not ignored

> 📝 *Fill in your actual metric values below after running the notebook*

| Metric | Score |
|--------|-------|
| Accuracy | — |
| Precision | — |
| Recall | — |
| F1 Score | — |
| ROC-AUC | — |

---

## ▶️ How to Run

**1. Clone the repository**
```bash
git clone https://github.com/your-username/fraud-detection.git
cd fraud-detection
```

**2. Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib imbalanced-learn
```

**3. Place the dataset**
- Add `creditcard.csv` inside the `Data/` folder

**4. Open and run the notebook**
```bash
jupyter notebook Notebooks/fraud_detection.ipynb
```

---

## 💾 Saved Model

| File | Description |
|------|-------------|
| `Models/fraud_detection_rf.pkl` | Trained Random Forest classifier |

**Load and use for inference:**
```python
import joblib
import pandas as pd

model = joblib.load("Models/fraud_detection_rf.pkl")

# Predict on new transaction data
predictions = model.predict(new_transaction_data)
# 0 = Legitimate, 1 = Fraud
```

---

## 📄 Reports

| File | Description |
|------|-------------|
| `Report/Fraud_Detection_One_Page_Report.pdf` | Quick one-page summary of findings |
| `Report/Data Science Project 2.pdf` | Full detailed project report |

---

## 🙋 Author

**Divesh**
Data Science Internship — DecodeLabs
> *Project 2 of the Data Science Internship Program*
