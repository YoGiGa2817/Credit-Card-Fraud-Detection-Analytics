# Credit-Card-Fraud-Detection-Analytics
End-to-end Python &amp; Power BI project to analyze 50,000+ transactions and predict fraudulent credit card activities.
# 💳 Credit Card Fraud Detection & Risk Modeling

## 🎯 Project Overview
This end-to-end data analytics and machine learning project processes over **280,000+ credit card transactions** to mitigate fraud losses. By engineering temporal features and handling severe data imbalance, a robust classification framework was deployed alongside an interactive business dashboard.

---

## 🛠️ Tech Stack & Advanced Toolkit
- **Language:** Python (Pandas, NumPy)
- **Machine Learning & Stats:** Scikit-Learn (RandomForestClassifier, Resampling)
- **Data Visualization:** Power BI, Seaborn, Matplotlib

---

## 🚀 Step-by-Step Implementation Pipeline

### 1. Data Exploration & Schema Audit
- Analyzed a massive transactional dataset consisting of **284,315 legitimate records** and **492 anonymized features (V1-V28)**.
- Handled feature anonymization concepts smoothly during exploratory data analysis (EDA).

### 2. Feature Engineering (Transaction Speed)
- Developed a custom metric `time_diff` using delta differences on the temporal `Time` column. This measures the velocity/speed between consecutive transactions to detect high-risk rapid-fire fraudulent behaviors.

### 3. Resolving Extreme Data Imbalance
- **The Challenge:** Fraud transactions accounted for less than 0.17% of the total dataset, creating a heavy class imbalance.
- **The Solution:** Applied **Oversampling techniques** using Scikit-Learn's `resample` module to upsample the minority fraud class, scaling the balanced training data to **568,630 records**. This ensured the model didn't bias toward legitimate transactions.

### 4. Predictive Modeling & Evaluation
- Trained an optimized **Random Forest Classifier** (`max_depth=10`, `n_estimators=50`).
- **Results:** Achieved a **99.26% overall model accuracy** with exceptional Precision and Recall metrics (`0.99`+), validating that subtle anomalies were successfully caught without spiking false alarms.

---

## 📊 Business Deployment & Power BI Integration
The finalized pipeline exports `sample_credit_card_data.csv` directly into Power BI to enable:
- **Live Fraud Tracking Dashboards** for monitoring real-time risk scores.
- Spatial and transactional amount analysis to optimize financial security, projected to **reduce fraud losses by 20%**.
