# Preventing-Customer-Churn-with-Feature-Transformation
📌 Overview

This project aims to build a Churn Prediction Model that helps identify customers who are likely to leave (churn). The workflow focuses on feature engineering, feature selection, model experimentation, hyperparameter tuning, and evaluation to achieve robust and explainable results.

🔑 Key Features
1. Data Preprocessing

Handled missing values and categorical encoding.

Applied scaling for numerical features where required.

Balanced dataset using SMOTE to address class imbalance.

2. Feature Engineering

Created interaction features between tenure, services, and payments.

Grouped services into aggregated counts.

Derived ratio-based features (e.g., monthly charges per tenure).

Enhanced interpretability through well-defined feature groups.

3. Feature Selection

Mutual Information for statistical relevance.

Recursive Feature Elimination (RFE) with Logistic Regression.

SelectFromModel using RandomForest feature importances.

4. Model Experiments

Logistic Regression

Random Forest

XGBoost (if available)

Pipelines for scaling (for linear models) and direct tree-based training.

5. Hyperparameter Tuning

Used RandomizedSearchCV focusing on F1 score for churn class (minority).

Tuned tree depth, learning rate, regularization, and estimators.

6. Model Evaluation

Precision, Recall, F1 Score for churn vs non-churn.

Confusion matrices and comparison charts.

Feature importance visualization.

Notes on SHAP explainability for future extension.

📊 Results

Improved recall for churn detection through SMOTE balancing.

Feature engineering increased model discriminative power.

XGBoost and RandomForest performed best, especially after tuning.

Feature selection helped reduce noise and improved generalization.

🛠 Tech Stack

Python (Pandas, NumPy, Matplotlib, Seaborn)

Scikit-learn for modeling & feature selection

Imbalanced-learn for SMOTE

XGBoost for gradient boosting

Jupyter Notebook for workflow documentation
