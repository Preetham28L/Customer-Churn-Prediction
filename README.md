Customer Churn Prediction
Project Overview

Customer churn is a major problem for subscription-based businesses. This project aims to predict whether a customer is likely to leave (churn) based on their demographic, service usage, and billing information.

The goal is to help businesses take proactive actions (offers, discounts, engagement strategies) to retain customers and reduce revenue loss.

Dataset
Telco Customer Churn Dataset (Kaggle)
Contains customer demographics, services, and billing details

Target Variable:
Churn
1 → Customer will leave
0 → Customer will stay

Tech Stack
Programming Language: Python
Libraries: Pandas, NumPy, Scikit-learn, XGBoost
Visualization: Matplotlib, Seaborn
Modeling: Logistic Regression, XGBoost

Project Workflow
1. Data Preprocessing
Handled missing values in TotalCharges
Converted categorical variables into numerical format
Removed irrelevant features (e.g., customerID)
2. Exploratory Data Analysis (EDA)
Analyzed churn distribution
Studied impact of:
Contract type
Monthly charges
Tenure
3. Feature Engineering
Created:
AvgMonthlySpend
TenureGroup
Improved model performance with meaningful features
4. Handling Imbalanced Data
Applied SMOTE to balance churn classes
5. Model Building
Logistic Regression (baseline model)
XGBoost (final model with better performance)
Model Evaluation

The model was evaluated using:

Recall (Important for churn prediction)
F1-Score
ROC-AUC Score

Focus was given to Recall to ensure most churn customers are correctly identified.

Key Insights
Customers with month-to-month contracts have higher churn rates
Higher monthly charges increase churn probability
Customers with longer tenure are less likely to churn

Results
Achieved strong performance using XGBoost
Improved recall using SMOTE for handling class imbalance
Identified key features influencing churn
