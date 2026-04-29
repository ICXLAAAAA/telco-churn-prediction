# Telco Customer Churn Prediction

## Project Overview
Built a binary classification model to predict telecom customer churn 
using a dataset of 7,032 customers with 19 features.

## Dataset
- Source: Kaggle - Telco Customer Churn
- 7,032 rows × 19 features
- Target variable: Churn (Yes/No)

## Workflow
1. Data Cleaning (missing values, data type fixing)
2. Feature Engineering (Label Encoding, One-Hot Encoding)
3. Train/Test Split (80/20)
4. StandardScaler normalization
5. Model Training & Evaluation

## Models & Results
| Model | Accuracy | ROC-AUC |
|---|---|---|
| Logistic Regression | 0.79 | 0.832 |
| Random Forest | 0.79 | 0.817 |

## Key Findings
- Top 3 most important features: TotalCharges, MonthlyCharges, tenure
- Logistic Regression outperformed Random Forest on ROC-AUC
- Class imbalance noted: 73% non-churn vs 27% churn

## Technologies
Python, pandas, scikit-learn, numpy