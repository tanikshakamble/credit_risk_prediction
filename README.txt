# 🏦 Credit Risk / Loan Default Prediction — *Give Me Some Credit Dataset*

## 📌 Project Overview
This project predicts the likelihood of a borrower defaulting within the next two years.  
The dataset is from the **Give Me Some Credit (GMSC)** competition and includes historical borrower credit information.

The goal is to help financial institutions reduce lending risk by spotting high-risk applicants early.

## 🧰 Skills & Tools Demonstrated
- **Python**: pandas, numpy, matplotlib, seaborn, scikit-learn
- **EDA & Data Preparation**:
  - Missing value analysis & handling
  - Replacing infinite values
  - Feature selection and basic transformations
  - Train/test split and imbalance inspection
- **Machine Learning Models**:
  - Logistic Regression
  - Random Forest
  - Gradient Boosting
  - Support Vector Machine (SVM)
- **Evaluation**:
  - ROC-AUC, precision/recall, confusion matrix
  - Class imbalance analysis (defaults ~6-7% only)
- **Explainability**:
  - Feature impact (logistic coefficients / feature importances)
  - Top risk drivers like `NumberOfTimes90DaysLate` and `RevolvingUtilizationOfUnsecuredLines`

## 📊 Key Findings
- The dataset is **highly imbalanced** (defaults ~6–7% of cases).  
- Payment history and credit utilization are the strongest predictors of default.  
- **Gradient Boosting and Random Forest** performed best among tested models (higher ROC-AUC than Logistic Regression baseline).  
- Logistic Regression remains useful for interpretability.

