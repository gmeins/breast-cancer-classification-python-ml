<<<<<<< HEAD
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
=======
# 🏠 Airbnb Listing Price Prediction

A supervised machine learning project that predicts Airbnb listing prices using structured property data. The pipeline covers end-to-end data processing, feature engineering, and a Multiple Linear Regression model.
>>>>>>> ce882a0b2c91f2588495795d64324aab76d48091

---

## 📁 Project Structure

```
<<<<<<< HEAD
breast-cancer-classification/
│
├── German_Meins_Assignment_2.ipynb                  # Main notebook (full pipeline)
├── Cleaned_WDBC_Dataset_final.csv                   # Cleaned & scaled dataset
├── DAMO510_Winter_2026_Assignment_2_Metadata.names  # Dataset metadata
└── README.md                                        # Project documentation
=======
├── Pruject_aranb_German_Meins.ipynb   # Main notebook (full pipeline)
├── listings.csv                        # Raw Airbnb dataset (79 features)
├── df_model_clean.csv                  # Cleaned dataset exported after preprocessing
└── README.md
>>>>>>> ce882a0b2c91f2588495795d64324aab76d48091
```

---

<<<<<<< HEAD
## 🚀 How to Run

1. Clone this repository:
```bash
git clone https://gitlab.com/gmeins/breast-cancer-classification-ml.git
cd breast-cancer-classification-ml
```

2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

3. Launch the notebook:
```bash
jupyter notebook "German_Meins_Assignment_2.ipynb"
```

---

## 📂 Dataset

- **Source:** Wisconsin Diagnostic Breast Cancer (WDBC)
- **Samples:** 569 patients
- **Features:** 30 numeric features (mean, SE and worst values of radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, fractal dimension)
- **Target:** Diagnosis — Malignant (M) = 1, Benign (B) = 0
- **Class distribution:** ~63% Benign, ~37% Malignant

---

## 👨‍💻 Author

**German Meins**  
Data Analyst | Machine Learning | Python  
[GitLab Profile](https://gitlab.com/gmeins)  
Course: DAMO510 — Winter 2026
=======
## 📋 Dataset

The dataset (`listings.csv`) contains **79 columns** of Airbnb listing information, including:

- **Listing details**: property type, room type, accommodates, bedrooms, beds, bathrooms, amenities
- **Host information**: host response time, acceptance rate, superhost status
- **Location**: neighbourhood, latitude, longitude
- **Pricing & availability**: price, minimum/maximum nights, availability windows
- **Reviews**: rating scores (accuracy, cleanliness, check-in, communication, location, value)

> Source: Inside Airbnb scrape format.

---

## 🔄 Pipeline Overview

### 1. Data Loading
- Load `listings.csv` with error handling for missing file.
- Inspect dtypes, shape, and initial structure.

### 2. Data Cleaning
- Detect and report duplicate rows.
- Identify missing values per column.
- Drop rows with missing `price` values.
- Drop columns with excessive missingness (`neighbourhood_group_cleansed`, `calendar_updated`).
- Parse and clean the `price` column (remove `$` and `,`, convert to numeric).

### 3. Outlier Detection & Treatment
- Compute skewness of `price_clean`.
- Visualize distribution using boxplot + histogram.
- Apply **Winsorization** (1st–99th percentile) to cap extreme prices while retaining all rows.

### 4. Feature Engineering & Preprocessing
- Select relevant modeling features:
  `property_type`, `room_type`, `accommodates`, `bedrooms`, `beds`, `bathrooms`, `amenities`, `neighbourhood_cleansed`
- Create interaction features: `interaction_beds_accommodates`, `interaction_bathrooms_bedrooms`.
- Parse `amenities` from string format into a numeric count.
- Standardize categorical labels (lowercase + strip).

### 5. Transformation, Split & Pipeline Configuration
- Apply **log transformation** (`np.log1p`) to the target `price_winsorized` to reduce skewness.
- Split data **80/20** (train/test) with `random_state=42`.
- Build a `sklearn` Pipeline with:
  - **Numerical features**: Median imputation → Yeo-Johnson transformation → Standard scaling
  - **Categorical features**: Most-frequent imputation → One-Hot Encoding

### 6. Training & Evaluation
- Train a **Multiple Linear Regression** model via the full pipeline.
- Evaluate on both train and test sets using:
  - RMSE (Root Mean Squared Error)
  - MAE (Mean Absolute Error)
  - R² (Coefficient of Determination)

### 7. Interpretation
- Extract and visualize feature importances (coefficients).
- Inverse-transform predictions from log-scale back to USD for interpretability.

---

## 📊 Results

| Metric | Test Set |
|--------|----------|
| R²     | **0.62** |

> Explaining 62% of price variance with a linear model on Airbnb data — where human subjectivity plays a significant role — is considered a strong baseline result.

---

## 🛠 Requirements

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

| Library      | Purpose                              |
|--------------|--------------------------------------|
| `pandas`     | Data loading and manipulation        |
| `numpy`      | Numerical operations                 |
| `matplotlib` | Plotting                             |
| `seaborn`    | Statistical visualizations           |
| `scipy`      | Statistical utilities                |
| `scikit-learn` | ML pipeline, preprocessing, modeling |

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://gitlab.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Make sure `listings.csv` is in the root directory.

4. Open and run the notebook:
   ```bash
   jupyter notebook Pruject_aranb_German_Meins.ipynb
   ```

---

## 👥 Authors

- **German Meins**

---

## 📄 License

This project is for educational purposes only.
>>>>>>> ce882a0b2c91f2588495795d64324aab76d48091
