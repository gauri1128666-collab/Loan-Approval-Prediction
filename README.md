# Loan-Appro# Loan Approval Prediction System

A simple machine learning project that predicts whether a loan application should be approved or rejected based on applicant details.

## Objective
- Predict whether a loan application should be approved
- Reduce manual decision-making errors
- Help financial institutions assess risk faster

## Problem Statement
Loan approval in traditional banking is time-consuming and decisions can be inconsistent. This project automates loan approval prediction using machine learning.

## Dataset
| Feature | Description |
|---|---|
| ApplicantIncome | Monthly income of applicant |
| LoanAmount | Requested loan amount |
| Credit_History | Credit score (0 or 1) |
| Loan_Status | Target variable (Approved/Rejected) |

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn (Logistic Regression)

## Methodology
1. Created a small loan applicant dataset
2. Converted Loan_Status into 1/0
3. Split data into training (80%) and testing (20%) sets
4. Trained a Logistic Regression model
5. Evaluated the model using accuracy and a confusion matrix
6. Predicted the result for a new applicant

## How to Runval-Prediction
## Output
- Model accuracy
- Confusion matrix
- Predicted loan approval status for a new applicant

## Conclusion
This project shows how machine learning can help automate loan approval decisions and reduce risk for financial institutions.