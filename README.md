# Project Overview

This project focuses on predicting employee attrition using machine learning techniques and deriving actionable HR insights. The objective is to identify employees who are likely to leave the organization and understand the key factors driving attrition.

The project goes beyond basic prediction by incorporating risk segmentation, enabling proactive decision-making for employee retention.

# Objectives

Predict employee attrition using machine learning models

Compare model performance to select the most suitable approach

Segment employees into risk categories based on attrition probability

Identify key drivers influencing employee attrition

Generate actionable business insights for HR decision-making

# Dataset Description

The dataset contains employee-level information, including:

Demographics: Age, Gender, Marital Status

Job-related factors: Role, Grade, Business Unit, Reporting Authority

Performance indicators: Rating, Hike, Hike Band

Experience: Vintage (tenure)

HR signals: Staff actions

Target variable: Attrition (0/1)

# Tools and Technologies

Python

Pandas and NumPy

Matplotlib and Seaborn

Scikit-learn

Machine Learning Models:

Linear Regression (baseline comparison)

Random Forest Classifier (final model)

# Methodology
Data Preprocessing

Cleaned and prepared dataset

Converted categorical variables using encoding

Split dataset into training and testing sets

Model Development
Linear Regression (Baseline)

Used as an initial benchmark

Not ideal due to continuous output for a classification problem

Random Forest Classifier

Selected as the final model

Handles non-linear relationships and feature interactions

Provides better classification performance and robustness

# Model Evaluation

Compared models using accuracy and classification metrics

Random Forest showed superior performance in predicting attrition

Evaluated predictions using confusion matrix and classification report

# Risk Segmentation

Predicted probabilities from the Random Forest model were used to classify employees into three categories:

Low Risk (0 – 0.3)

Medium Risk (0.3 – 0.7)

High Risk (0.7 – 1.0)

This allows HR teams to prioritize interventions effectively.

# Feature Analysis

Compared features across risk groups

Analyzed how salary hikes, ratings, tenure, and job characteristics influence attrition

# Key Insights
1. Compensation and Growth Factors

Employees with lower salary hikes are more likely to fall into the high-risk category

Lower performance ratings are associated with higher attrition probability

2. Experience and Tenure

Employees with lower tenure (Vintage) show higher attrition risk

Early-stage employees are more likely to leave

3. Workload and HR Signals

Employees with prior staff actions are more likely to be high-risk

Indicates dissatisfaction or performance-related issues

4. Role and Organizational Structure

Certain roles and grades show higher concentration of high-risk employees

Suggests structural or workload-related challenges

5. Business Unit Impact

Attrition risk varies across business units

Some units may experience higher pressure or lower engagement

6. Demographic Factors

Single employees tend to have slightly higher attrition risk

Gender differences may exist depending on role and workload

7. Location-Based Trends

Attrition risk differs across office cities

Could be influenced by external job opportunities or cost of living

8. Model Effectiveness

High-risk group shows significantly higher actual attrition rate

Confirms that the model effectively identifies at-risk employees

# Business Impact

The model enables organizations to:

Identify high-risk employees before they leave

Design targeted retention strategies

Optimize compensation and performance policies

# Skills Demonstrated

Machine Learning (Classification Models)

Feature Engineering and Data Preprocessing

Model Evaluation and Selection

Risk Segmentation

Business Insight Generation

HR Analytics

This project demonstrates how machine learning can be used not only to predict employee attrition but also to generate actionable insights that support strategic HR decision-making.

Reduce hiring and training costs associated with attrition
