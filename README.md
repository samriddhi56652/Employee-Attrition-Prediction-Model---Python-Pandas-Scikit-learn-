# Employee-Attrition-Prediction-Model---Python-Pandas-Scikit-learn-

# Project Overview
Built a predictive analytics notebook to identify employees at risk of attrition.
Objective: Predict Attrition (1/0) using employee demographics, role details, managerial factors, performance, and reward indicators.
This Python work complements the Power BI dashboard (Themes 1–4) by adding a predictive layer (Theme 5).

# Dataset Description
Dataset contains 12,596 employee records.
Target variable:
Attrition = 1 → Employee left
Attrition = 0 → Employee retained
Key features used:
Office City, Grade, Role, Vintage (Tenure), Age
Reporting Authority (Manager factor)
Hike, Rating, Education
Dummy indicators (Gender_Male, Staff_Action_Yes, etc.)

# Data Preparation & Cleaning
Standardized column names by removing spaces and special characters.
Converted boolean columns (True/False) into numeric format (0/1).
Ensured all features were converted into machine-learning compatible numeric datatypes.
Verified dataset readiness using df.info() to confirm no object/category errors remained.

# Encoding Strategy (One-Hot + Label Encoding)

Used One-Hot Encoded variables already present in the dataset:
Gender_Male
Staff_Action_Yes
Marital_Status_Single
Business_Unit_Retail_Banking
Applied Label Encoding for multi-category features:
Role
Office City
Reporting Authority
Hike_Band (ordinal feature)

# Feature and Target Definition
Defined:
X = All predictor variables
y = Attrition
Treated the problem as a binary classification task.

# Train-Test Split
Split dataset into:
70% Training
30% Testing
Used stratified sampling to preserve attrition class distribution in both train and test sets.

# Feature Scaling (Only for Logistic Regression)
Applied StandardScaler to normalize numeric features for Logistic Regression.
Scaling was not applied to tree-based models since Decision Trees and Random Forests do not require normalization.

# Baseline Model: Logistic Regression
Trained Logistic Regression as a baseline classifier.
Purpose:
Provide an interpretable benchmark
Compare performance against non-linear models

# Decision Tree Classifier
Trained a Decision Tree model to capture non-linear attrition patterns.
Applied depth control to reduce overfitting.

# Random Forest Classifier (Primary Model)

Built Random Forest as the primary predictive model due to:
Strong performance on classification tasks
Ability to capture feature interactions
Reduced overfitting compared to a single decision tree
Extracted feature importance for interpretation.

11) Model Evaluation
Evaluated models using classification_report, which includes:
Precision
Recall
F1-score
Support
Compared results between Logistic Regression and Random Forest for model selection.

12) Feature Importance & Key Drivers
Extracted Random Forest feature importance to identify major attrition predictors.
Key drivers identified:
Grade
Vintage (Tenure)
Reporting Authority
Role
Age

13) Visualization of Feature Importance
Generated a matplotlib bar chart of the top 10 most important predictors.
Purpose:
Improve interpretability
Present ML results in a report-ready format

14) Business Interpretation (Link to Power BI Findings)
Predictive results indicate attrition is influenced primarily by:
Structural factors (Grade, Tenure)
Managerial influence (Reporting Authority)
Job role pressure (Role)

Performance and reward variables (Rating, Hike) showed lower importance, suggesting attrition is not purely driven by incentives.
