# Customer Churn Prediction Using Logistic Regression

## Project Overview

This project is part of the Week 2 Machine Learning task. It uses Logistic Regression to predict whether a customer will leave a telecommunications company (Churn) or continue using its services.

## Objective

- Load and preprocess the customer churn dataset.
- Select suitable input features and the target variable.
- Handle missing values and categorical data.
- Train a Logistic Regression model.
- Predict customer churn.
- Evaluate the model using accuracy score.

## Dataset Details

- **Dataset Name:** Telco Customer Churn
- **File Name:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`
- **Encoding:** Latin-1

## Input Features

| Feature | Description |
|---------|-------------|
| tenure | Number of months the customer has stayed |
| MonthlyCharges | Monthly customer charges |
| TotalCharges | Total customer charges |
| Contract | Type of customer contract |
| InternetService | Type of internet service |

## Target Variable

- **Churn:** Yes or No
- **Yes = 1:** Customer leaves the company.
- **No = 0:** Customer continues using the service.

## Task Instructions

1. Load the customer churn dataset using Python.
2. Display the first five records.
3. Select suitable input features.
4. Select Churn as the target variable.
5. Handle missing values and convert categorical data into numerical values.
6. Split the dataset into 80% training data and 20% testing data.
7. Train a Logistic Regression model.
8. Predict whether customers will churn (Yes) or stay (No).
9. Calculate and display model accuracy.

## Data Preprocessing

- Load the CSV file using pandas.
- Convert TotalCharges into numerical values.
- Handle missing values using the median.
- Convert categorical features using one-hot encoding.
- Convert the target variable into binary values.

## Model Implementation

- **Algorithm:** Logistic Regression
- **Training Data:** 80%
- **Testing Data:** 20%
- **Random State:** 42
- **Evaluation Metric:** Accuracy Score

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

## Installation

Install the required libraries using the following command:

```bash
pip install numpy pandas scikit-learn notebook
```

## How to Run the Project

1. Download the dataset from Kaggle.
2. Place the CSV file and Jupyter Notebook in the same folder.
3. Open the notebook in Jupyter Notebook.
4. Run all the cells in sequence.
5. View the predicted churn values and model accuracy.

## Expected Output

- First five records of the dataset.
- Preprocessed dataset.
- Predicted customer churn values.
- Model accuracy percentage.


## Conclusion

This project demonstrates the machine learning workflow for customer churn prediction using Logistic Regression. It covers dataset loading, data preprocessing, feature selection, model training, prediction and accuracy evaluation.

---

