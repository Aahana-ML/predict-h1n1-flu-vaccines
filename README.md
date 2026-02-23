# Predict H1N1 and Seasonal Flu Vaccination

## 📌 Problem Overview
This project predicts whether individuals received the H1N1 and seasonal flu vaccines using demographic, behavioral, and opinion-based survey data.

Evaluation metric: ROC-AUC  
Platform: DrivenData

---

## 📊 Dataset
- ~26,700 training samples
- 36 features (categorical + numerical)
- Two binary targets:
  - h1n1_vaccine
  - seasonal_vaccine

---

## 🧠 Modeling Approach
- Stratified 5-Fold Cross Validation
- Out-of-Fold (OOF) predictions
- Compared Logistic Regression, XGBoost, CatBoost
- Selected CatBoost as final model

---

## 📈 Results

CatBoost CV AUC (H1N1): ~0.871  
Public Leaderboard Score: 0.8572  
Public Rank: 754 / 8669 

---

## 🔍 Key Insights
- Native categorical handling significantly improved performance.
- Proper cross-validation ensured reliable evaluation.
- Behavioral features were stronger predictors than demographic features.
- Simpler strong model outperformed stacking complexity.

---

## 🛠 Tech Stack
Python, Pandas, Scikit-learn, XGBoost, CatBoost, Matplotlib

