# Customer Churn Prediction App

A Machine Learning web application built with Streamlit that predicts whether a customer is likely to churn based on demographic and billing information.

---

## Project Overview

Customer churn is one of the biggest challenges for subscription-based businesses.  
This project builds a classification model to predict customer churn using Machine Learning and deploys it as an interactive web application using Streamlit.

The model takes the following inputs:
- Age
- Gender
- Tenure
- Monthly Charges

It then predicts whether the customer is likely to churn (Yes/No).

---

## Machine Learning Workflow

### 1️⃣ Data Preprocessing
- Handled missing values
- Removed duplicates
- Encoded categorical variables
- Feature scaling using StandardScaler

### 2️⃣ Models Trained
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Naive Bayes
- Decision Tree
- XGBoost

### 3️⃣ Best Model
Logistic Regression was selected as the final model based on performance and interpretability.

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Streamlit
- Joblib

---

## Live Demo

Try the app online here: **[Open Customer Churn Prediction App](https://c2prediction.streamlit.app/)**

---

