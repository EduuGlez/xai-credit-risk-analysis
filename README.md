# 💳 Credit Default Risk Prediction with Explainable AI (XAI)

## 📌 Overview

This project focuses on predicting the probability of credit card default using machine learning models and explaining their decisions through Explainable AI techniques.

Using the **Default of Credit Card Clients** dataset, the goal is not only to build an accurate predictive model but also to ensure interpretability, which is critical in financial decision-making contexts.

---

## 🎯 Objectives

- Predict whether a client will default on their payment next month  
- Compare multiple classification models  
- Evaluate performance using appropriate metrics for imbalanced data  
- Interpret model decisions using SHAP (Explainable AI)  
- Provide insights aligned with real-world financial logic  

---

## 📊 Dataset

- Source: UCI Machine Learning Repository  
- Size: 30,000 clients  

### Target variable:
- `default = 1` → client defaulted  
- `default = 0` → client did not default  

### Features include:
- Demographics (AGE, SEX, EDUCATION, MARRIAGE)  
- Credit limit (LIMIT_BAL)  
- Payment history (PAY_0 to PAY_6)  
- Billing amounts (BILL_AMT1–6)  
- Payment amounts (PAY_AMT1–6)  

---

## ⚙️ Models Implemented

- Random Forest Classifier ✅ (selected model)  
- Gradient Boosting Classifier  
- Logistic Regression  

---

## 📈 Evaluation Metrics

- Accuracy  
- Precision  
- Recall (focus on default class)  
- F1-score  
- ROC-AUC  

### Key Insight:
Random Forest provided the best **balance between precision and recall**, making it the most suitable model for detecting defaults.

---

## 🔍 Explainability (SHAP)

SHAP (SHapley Additive exPlanations) was used to interpret model predictions.

### Global Interpretability
- **PAY_0** (most recent payment delay) is the most important feature  
- Historical delays (PAY_2, PAY_3, PAY_6) strongly increase risk  
- Higher **LIMIT_BAL** reduces default probability  

### Local Interpretability
- Waterfall plots explain individual predictions  
- The model builds predictions from a base value plus feature contributions  

---

## 📉 Key Findings

- Payment behavior is the strongest predictor of default  
- Clients with consistent delays have significantly higher risk  
- Low credit limits are associated with higher default probability  
- The model aligns with financial domain knowledge  

---

## ⚠️ Limitations

- Imbalanced dataset (few default cases)  
- Recall for default class can be improved  
- Default decision threshold (0.5) may not be optimal  

---

## 🚀 Future Improvements

- Apply resampling techniques (SMOTE, undersampling)  
- Optimize decision threshold  
- Hyperparameter tuning  
- Cost-sensitive learning  

---

## 🛠️ Tech Stack

- Python  
- Scikit-learn  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- SHAP  

---

## 📢 Conclusion

This project demonstrates how machine learning models can be combined with explainability techniques to build **transparent and reliable credit risk systems**.

Such approaches are essential in regulated environments like finance, where understanding model decisions is as important as prediction performance.

