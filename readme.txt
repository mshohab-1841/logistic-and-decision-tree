# Credit Card Default Prediction Using Machine Learning

## Project Overview

This project uses Machine Learning to predict whether a credit card customer is likely to default on their next payment.

The objective is to train a classification model using historical customer data, evaluate its performance, and use the trained model to predict outcomes for new customer records.

The project also explores how class imbalance affects model performance and how balancing classes changes prediction results.

## Dataset

**Dataset:** Default of Credit Card Clients

**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

- 30,000 customer records
- Customer demographic and financial information
- Payment history and billing information
- Target variable: `default payment next month`

### Target Variable

| Value | Meaning |
|---|---|
| 0 | No default |
| 1 | Default |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Exploration

- Loaded the dataset using Pandas.
- Examined dataset dimensions, columns and data types.
- Analysed descriptive statistics and target distribution.
- Identified missing values and duplicate records.

### 2. Data Preprocessing

- Removed the customer ID column.
- Separated input features (X) and target variable (y).
- Checked missing values and data consistency.
- Split the dataset into training and testing sets.
- Used stratified splitting to preserve the target class distribution.

### 3. Model Training

Implemented Logistic Regression as the initial classification algorithm.

Two configurations were evaluated:

- Normal Logistic Regression
- Logistic Regression with `class_weight="balanced"`

### 4. Model Evaluation

Evaluated the models using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 5. Model Comparison

| Metric | Normal Model | Balanced Model |
|---|---:|---:|
| Accuracy | 81% | 69% |
| Default Precision | 68% | 37% |
| Default Recall | 24% | 61% |
| Default F1-score | 0.35 | 0.46 |

### Observations

- The normal model achieved higher overall accuracy.
- The balanced model identified more actual defaulters.
- Class balancing improved default-class recall from 24% to 61%.
- The balanced model achieved a better F1-score for the default class.
- Accuracy alone was not sufficient to compare the models because the dataset contained imbalanced target classes.

## Key Machine Learning Concepts Practised

- Supervised Learning
- Binary Classification
- Logistic Regression
- Train-Test Split
- Feature and Target Separation
- Class Imbalance
- Class Weighting
- Model Evaluation
- Precision, Recall and F1-score
- Prediction Probabilities
- Model Persistence using Joblib

## Project Outcome

Successfully trained and evaluated a Logistic Regression classification model using historical credit card customer data.

Compared normal and class-balanced configurations and observed the trade-off between overall accuracy, precision and recall.

The project demonstrates the end-to-end fundamentals of a supervised Machine Learning classification workflow.

## Future Improvements

- Compare Logistic Regression with Decision Tree and Random Forest.
- Experiment with different classification thresholds.
- Improve data preprocessing and categorical feature handling.
- Perform cross-validation.
- Save and reload the trained model using Joblib.
- Predict default outcomes on a separate, unseen customer dataset.
- Build a simple interface for entering customer information and viewing predictions.

## Disclaimer

This project is for educational purposes only. Its predictions are not intended to be used directly for real-world credit approval or lending decisions.

