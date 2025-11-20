# Driver Risk Scoring Model (Telematics - SafeScore Replica)

A machine learning project that builds a simplified version of a driver behavior risk score.
Inspired by real-world telematics scoring systems used by insurance companies.

## 🎯 Goal
- Process telematics-like data (speed, acceleration, braking, trips)
- Engineer behavioral features
- Build a risk-scoring system
- Train an ML classifier/regressor to assign risk levels

## 📦 Data (synthetic)
Generated dataset representing:
- Speeding events
- Harsh braking
- Acceleration patterns
- Trip duration
- Night driving frequency

## 🧠 Models
- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier

## 🛠 Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## ✨ Features Engineered
- Over-speeding score
- Braking intensity index
- Acceleration harshness factor
- Night-driving ratio
- Trip variability

## 📈 Output
- Final driver score: 0–100
- Risk segmentation: Low / Medium / High
- ROC-AUC performance metric

## 📂 Structure
```
/notebooks
/score_module
README.md
```

## 🧩 Skills Demonstrated
- Feature Engineering
- Scoring System Design
- Classification Models
- Data Transformation
- Explainability
