# Disease Prediction System

## Overview

This project implements a Machine Learning-based Disease Prediction
System using structured medical data. The objective is to classify
disease presence using supervised learning algorithms.

## Dataset

-   UCI Breast Cancer Dataset (via sklearn)

## Tech Stack

-   Python
-   Pandas, NumPy
-   Scikit-learn
-   XGBoost
-   Matplotlib, Seaborn

## Models Implemented

-   Logistic Regression
-   Support Vector Machine (SVM)
-   Random Forest
-   XGBoost

## Workflow

1.  Data Loading & Preprocessing
2.  Feature Scaling (StandardScaler)
3.  Stratified Train-Test Split
4.  Model Training & Comparison
5.  Evaluation using Accuracy, Precision, Recall, F1-Score, ROC-AUC
6.  Confusion Matrix & ROC Curve Visualization
7.  Feature Importance Analysis

## Results

Achieved 97--99% accuracy across models with strong ROC-AUC performance,
demonstrating effective classification capability for healthcare
analytics.

## Future Improvements

-   Cross-validation
-   Hyperparameter tuning
-   Deployment using Flask/Streamlit
