# Elastic Net Regression and Hyperparameter Tuning

## Project Overview

This project demonstrates the implementation of Elastic Net Regression using Scikit-Learn.

Elastic Net combines the advantages of:

* Ridge Regression (L2 Regularization)
* Lasso Regression (L1 Regularization)

The objective is to understand how regularization affects model performance and how hyperparameters influence the R² score.

## Dataset

A custom house price dataset was created with the following features:

* Area_sqft
* Bedrooms
* Age
* Distance_to_City

Target Variable:

* Price

## Steps Performed

1. Created a custom dataset
2. Split data into training and testing sets
3. Applied StandardScaler
4. Trained Elastic Net Regression model
5. Evaluated using:

   * MAE
   * MSE
   * R² Score
6. Performed manual hyperparameter tuning
7. Visualized Alpha vs R² Score

## Key Findings

* Small alpha values (0.001–0.1) produced the highest R² scores.
* Increasing alpha strengthened regularization.
* Excessively large alpha values caused underfitting.
* Elastic Net provides a balance between Ridge and Lasso Regression.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn

## Learning Outcomes

* Understanding Elastic Net Regression
* Understanding L1 and L2 Regularization
* Hyperparameter Tuning
* Model Evaluation
* Visualization of Model Performance
<img width="905" height="605" alt="Screenshot 2026-06-05 185500" src="https://github.com/user-attachments/assets/7f90a9e2-e170-4e6b-842f-229ff284d805" />

