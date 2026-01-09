# Hotel Booking Cancellation Prediction — Capstone Project
#### Project Overview

This project focuses on predicting hotel booking cancellations using historical booking data. The aim is to analyse customer and booking behaviour, identify key drivers of cancellations, and build classification models to predict booking status. The work covers the full data science workflow, from data cleaning and exploratory analysis through to modelling and evaluation.

#### Dataset

The dataset contains hotel booking records with features related to:

Customer composition (adults, children)

Length of stay (weeknights, weekend nights)

Lead time

Special requests

Pricing information

Booking status (target variable)

The target variable represents whether a booking was cancelled or not cancelled.

## Approach
#### 1. Data Understanding & Cleaning

Removed irrelevant and duplicate records

Checked for and handled missing values

Clipped outliers in numerical features to reduce skew and noise

Verified distributions after cleaning

#### 2. Exploratory Data Analysis (EDA)

Analysed feature distributions

Examined class imbalance in booking status

Explored relationships between booking behaviour and cancellations

#### 3. Feature Preparation

Selected relevant numerical features

Applied feature scaling using StandardScaler

Prepared training and test datasets

#### 4. Modelling

Trained and evaluated multiple classification models:

Logistic Regression (baseline model)

Random Forest Classifier

Hyperparameter tuning was performed using Grid Search for the Random Forest model.

#### 5. Model Evaluation

Models were evaluated using:

Accuracy

Precision, Recall, F1-score

Confusion Matrix

ROC Curve and AUC score

The Random Forest model achieved the strongest overall performance, with an accuracy of approximately 86% and an AUC score of 0.94.

## Tools & Technologies

Python

pandas, NumPy

matplotlib, seaborn

scikit-learn

## Key Learnings

Importance of data cleaning and outlier handling in classification tasks

Managing class imbalance in real-world datasets

Comparing baseline and ensemble models

Interpreting evaluation metrics beyond accuracy

Building an end-to-end, reproducible ML workflow

## Future Improvements

Address class imbalance using resampling techniques

Experiment with gradient boosting models

Add feature importance and explainability analysis

Package the workflow into a reusable pipeline

## Author

This project was completed as part of a data science capstone, demonstrating practical skills in data analysis, machine learning, and model evaluation.

