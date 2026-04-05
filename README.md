# 🔬 Breast Cancer Classification — Wisconsin Diagnostic Dataset (WDBC)

A complete Machine Learning pipeline for classifying breast cancer tumors as **Malignant** or **Benign** using the Wisconsin Diagnostic Breast Cancer (WDBC) dataset. This project was developed as part of the DAMO510 course (Winter 2026) and covers the full data science workflow: EDA, preprocessing, model training, hyperparameter tuning, and evaluation.

---

## 📌 Overview

Breast cancer is one of the most common cancers worldwide. Early and accurate diagnosis is critical. This project builds and compares four classification models to predict whether a tumor is malignant (M) or benign (B) based on 30 numeric features extracted from digitized images of fine needle aspirate (FNA) of breast masses.

---

## ✨ Project Highlights

- 📊 **Exploratory Data Analysis (EDA)** — class distribution, outlier analysis, descriptive statistics
- 🔄 **Preprocessing Pipeline** — Label Encoding, Stratified Train/Test Split (80/20), StandardScaler
- 🤖 **4 Classification Models** trained and optimized with GridSearchCV
- 📈 **ROC Curve Comparison** across all models
- 🏆 **Key metric: Recall** — minimizing false negatives is critical in medical diagnosis
- 📁 **Clean dataset exported** as `Cleaned_WDBC_Dataset_final.csv`

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `Python 3.x` | Core language |
| `pandas` | Data manipulation |
| `numpy` | Numerical computing |
| `matplotlib` & `seaborn` | Data visualization |
| `scikit-learn` | ML models, preprocessing, evaluation |
| `xgboost` | Gradient boosting classifier |
| `Jupyter Notebook` | Interactive development |

---

## 🤖 Models Trained

| Model | Tuning Method |
|-------|-------------|
| Baseline (Dummy Classifier) | — |
| Logistic Regression | GridSearchCV (C, penalty, solver) |
| Decision Tree | GridSearchCV (max_depth, criterion, min_samples_split) |
| Random Forest | GridSearchCV (n_estimators, max_depth, min_samples_split) |
| XGBoost | GridSearchCV (n_estimators, learning_rate, max_depth) |

---

## 📊 Evaluation Metrics

Each model was evaluated using:
- **Accuracy** — overall correctness
- **Precision** — how many predicted positives are actually positive
- **Recall** ⭐ — critical metric: how many actual malignant cases were detected
- **F1-Score** — harmonic mean of precision and recall
- **ROC-AUC** — overall discriminating power of the model

> ⚠️ **Recall is the priority metric** in this project. A false negative (predicting benign when it's malignant) is far more dangerous than a false positive in a medical context.


This project is for educational purposes only.

