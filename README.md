# Medical Insurance Cost Prediction using Machine Learning

## Project Overview

This project predicts individual medical insurance charges using Machine Learning techniques. The objective is to estimate insurance costs based on personal and health-related attributes such as age, BMI, smoking status, gender, number of children, and residential region.

The project was developed using Python, Scikit-Learn, and Streamlit. A Linear Regression model was trained and optimized through data preprocessing, target transformation, and feature engineering.

---

## Problem Statement

Medical insurance costs vary significantly across individuals due to several factors such as age, lifestyle, and health conditions. Predicting these costs can help insurance providers and individuals better understand the factors influencing medical expenses.

The goal of this project is to build a regression model capable of predicting insurance charges with good accuracy.

---

## Dataset

Dataset: Medical Cost Personal Dataset

Features:

* Age
* Sex
* BMI (Body Mass Index)
* Number of Children
* Smoking Status
* Region

Target Variable:

* Charges (Medical Insurance Cost)

Number of Records:

* 1338

---

## Exploratory Data Analysis (EDA)

Several visualizations were performed to understand the data and identify important relationships.

### Key Findings

* Insurance charges are positively skewed.
* Smoking status has the strongest impact on insurance charges.
* Older individuals generally have higher insurance costs.
* Higher BMI is associated with increased insurance charges.
* Gender and region have relatively small influence on insurance charges.

---

## Data Preprocessing

The following preprocessing steps were applied:

* Checked for missing values
* Encoded categorical variables using One-Hot Encoding
* Created training and testing datasets
* Applied logarithmic transformation on the target variable
* Created an interaction feature:

```python
bmi_smoker = bmi * smoker_yes
```

This feature helped capture the combined effect of BMI and smoking status.

---

## Model Building

Algorithm Used:

* Linear Regression

Train-Test Split:

* 80% Training Data
* 20% Testing Data

---

## Model Performance

### Initial Linear Regression Model

* R² Score: 0.784

### After Log Transformation

* R² Score: 0.805

### After Feature Engineering

* R² Score: 0.817

The final model explains approximately 81.7% of the variance in medical insurance charges.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Joblib
* Streamlit

---

## Streamlit Application

A Streamlit web application was developed to allow users to enter their information and receive an estimated insurance cost prediction.

Input Parameters:

* Age
* Gender
* BMI
* Number of Children
* Smoking Status
* Region

Output:

* Predicted Medical Insurance Cost

---

## Project Structure

Medical-Insurance-Cost-Prediction/

├── insurance.csv

├── Medical_Insurance_Prediction.ipynb

├── app.py

├── model.pkl

├── requirements.txt

├── README.md

---

## Future Improvements

* Implement Random Forest Regression
* Compare multiple regression algorithms
* Hyperparameter tuning
* Deploy application online
* Add prediction confidence intervals

---

## Conclusion

This project demonstrates the complete Machine Learning workflow, including data preprocessing, exploratory data analysis, feature engineering, model training, evaluation, and deployment using Streamlit.

The final Linear Regression model achieved an R² score of 0.817 after applying logarithmic transformation and feature engineering, making it a reliable model for predicting medical insurance charges.
