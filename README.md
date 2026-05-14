# 🏠 House Price Prediction — Machine Learning (Pakistan Real Estate)

> **A complete regression pipeline on Pakistan's real estate market data — featuring robust data cleaning, outlier detection using IQR & Z-Score, feature engineering with area unit conversion, and a Linear Regression model to predict property prices.**

---

## 📌 Project Overview

Accurate property pricing is critical for buyers, sellers, and real estate agencies alike. This project analyzes Pakistan's real estate data (sourced from **Zameen.com**) to uncover what drives house prices — and builds a machine learning model to predict them.

**Analyst:** Jawad Khan — Aspiring Data Analyst  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jawad%20Khan-blue?logo=linkedin)](https://www.linkedin.com/in/jawad-khan-133755408)
[![GitHub](https://img.shields.io/badge/GitHub-jawad--khan710-black?logo=github)](https://github.com/jawad-khan710)

---

## 🎯 Problem Statement

Can we predict a property's price based on its physical features and location? This project answers that using a real-world dataset of Pakistani property listings, applying end-to-end data cleaning, feature engineering, and regression modeling.

---

## 📂 Project Structure

```
house-price-prediction/
│
├── House_price_prediction_with_insights.ipynb  # Full pipeline notebook
├── zameen-updated.csv                           # Dataset (Zameen.com listings)
├── requirements.txt                             # Python dependencies
└── README.md                                    # Project documentation
```

> ⚠️ **Note:** The dataset (`zameen-updated.csv`) is large. Download it from [Kaggle — Zameen.com Pakistan Housing Data](https://www.kaggle.com/datasets/huzzefakhan/zameencom-property-data-pakistan) and place it in the root folder before running the notebook.

---

## 🗃️ Dataset

Real estate listings scraped from **Zameen.com** — Pakistan's largest property portal.

| Feature | Description |
|---------|-------------|
| `price` | Property price (target variable) |
| `bedrooms` | Number of bedrooms |
| `baths` | Number of bathrooms |
| `Area Size` | Property area (in Marla, Kanal, or Sq. Feet) |
| `area` | Converted area in Square Feet (engineered) |
| `city` | City of the property |
| `location` | Specific locality |
| `province_name` | Province |
| `property_type` | Apartment, House, Plot, etc. |
| `latitude / longitude` | Geo-coordinates |
| `Area Type / Area Category` | Area classification |

**Removed columns** (not relevant to price prediction): `property_id`, `location_id`, `page_url`, `agency`, `agent`, `purpose`

---

## 🔧 Tech Stack

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-lightblue?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-1.26-orange?logo=numpy)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-1.4-red?logo=scikit-learn)
![SciPy](https://img.shields.io/badge/SciPy-1.11-blueviolet?logo=scipy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-purple)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-teal)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## 🔄 Project Workflow

```
Raw Data (zameen-updated.csv)
      ↓
1. Data Cleaning
   • Dropped irrelevant columns (6 removed)
   • Replaced 3 zero-price entries with column mean
   • Removed zero-value bedrooms, baths & area rows
   • Dropped duplicate records
      ↓
2. Outlier Detection & Removal
   • Boxplot & scatter plot visualization
   • IQR Method → 8,521 outliers detected & removed from price
   • Z-Score test → residual necessary outliers retained
      ↓
3. Feature Engineering
   • Converted area units:
     Marla → × 272.25 sq ft
     Kanal → × 5,445 sq ft
     Square Feet → kept as-is
   • One-Hot Encoding on 6 categorical columns
     (city, province_name, Area Category, property_type, location, Area Type)
      ↓
4. Model Training
   • Linear Regression
   • Features: baths, bedrooms, latitude, longitude, area
   • 80/20 train-test split
      ↓
5. Evaluation
   • MAE, MSE, RMSE, R² Score
```

---

## 📊 Key Insights

| Insight | Finding |
|---------|---------|
| **Area size** | Strongest predictor — larger area = higher price |
| **Location** | Premium localities significantly increase value |
| **Bedrooms & Baths** | Positive but non-linear relationship with price |
| **Outliers** | 8,521 extreme price entries removed via IQR method |
| **Missing values** | Only `agency` and `agent` columns had nulls (~44K each) — both dropped |

---

## 📈 Model Evaluation Metrics

| Metric | Description |
|--------|-------------|
| **MAE** | Mean Absolute Error — average prediction error |
| **MSE** | Mean Squared Error — penalizes large errors |
| **RMSE** | Root MSE — interpretable in price units |
| **R² Score** | Proportion of variance explained by the model |

---

## 🚀 Future Improvements

- [ ] Try **Random Forest** and **XGBoost** for better accuracy
- [ ] Add **price per square foot** as an engineered feature
- [ ] Apply **cross-validation** for more robust evaluation
- [ ] Build an **interactive price estimator** with Streamlit
- [ ] Incorporate **location ranking** based on average area prices

---

## ⚙️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/jawad-khan710/house-price-prediction.git
cd house-price-prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download the dataset
# Place zameen-updated.csv in the root folder
# Download from: https://www.kaggle.com/datasets/huzzefakhan/zameencom-property-data-pakistan

# 4. Launch the notebook
jupyter notebook House_price_prediction_with_insights.ipynb
```

---

## 📬 Connect with Me

> *This project is part of my Data Analytics & Machine Learning learning journey.*  
> *Open to feedback, collaboration, and opportunities!*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/jawad-khan-133755408)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/jawad-khan710)
