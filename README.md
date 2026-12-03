Loan Approval Prediction Dataset
Project Overview
This dataset contains applicant-level information that can be used to
explore factors associated with loan approval and build a binary
classification model to predict whether a loan is approved.

The target column is Loan_Approved, with two observed labels: Yes
and No.
Dataset Summary
- File: loan_approval_data.csv
- Rows: 1,000
- Columns: 20
- Target variable: Loan_Approved
- Observed target counts: 298 Yes, 652 No, and 50 missing
  values
- Missing data: Each of the 20 columns contains 50 missing values.
  Missing values occur across 649 rows, so inspect the missingness
  pattern before deciding how to handle them.
The CSV does not document measurement units or the meaning of every
category. Confirm these details with the dataset provider before
making business or financial interpretations.

Column Description
  Column                              Description
  Applicant_ID                      Applicant record identifier

  Applicant_Income                  Applicant's income

  Coapplicant_Income                Co-applicant's income

  Employment_Status                 Employment status (Salaried,
Self-employed, Contract,
Unemployed)

  Age                               Applicant's age

  Marital_Status                    Marital status (Married,
Single)

  Dependents                        Number of dependents

  Credit_Score                      Applicant's credit score

  Existing_Loans                    Number of existing loans

  DTI_Ratio                         Debt-to-income ratio

  Savings                           Applicant's savings

  Collateral_Value                  Value of collateral

  Loan_Amount                       Requested loan amount

  Loan_Term                         Loan term

  Loan_Purpose                      Purpose (Personal, Car,
Business, Home, Education)

  Property_Area                     Property area (Urban,
Semiurban, Rural)

  Education_Level                   Education level (Graduate,
Not Graduate)

  Gender                            Recorded gender (Female, Male)

  Employer_Category                 Employer category (Private,
Government, Unemployed, MNC,
Business)
Loan_Approved                     Target label (Yes or No)
Suggested Project Workflow
1. Load the data using Pandas.
2. Inspect the dataset with head(), info(), describe() and
   shape.
3. Handle missing values. Check missingness by column and row.
   Choose suitable imputation or row-removal strategies based on
   analysis; do not assume missing values are random.
4. Perform exploratory data analysis (EDA). Examine distributions,
   outliers, target balance and relationships between applicant
   features and loan approval.
5. Prepare the features. Encode categorical columns and scale
   numerical features when required by the chosen model.
6. Prevent data leakage. Exclude Applicant_ID from model features
   unless there is a justified reason to use it. Split the data before
   fitting preprocessing steps.
7. Train classification models. Possible starting models include
   Logistic Regression, Decision Tree, Random Forest and Gradient
   Boosting.
8. Evaluate the model. Use a confusion matrix, precision, recall,
   F1-score and ROC-AUC where appropriate. Consider the impact of false
   approvals and false rejections.
9. Document results. Record preprocessing decisions, model settings
   and evaluation results.
Quick Start
import pandas as pd

df = pd.read_csv("loan_approval_data.csv")

print("Dataset shape:", df.shape)
print(df.head())
print(df.info())
print(df.isnull().sum())
print(df["Loan_Approved"].value_counts(dropna=False))
Example Project Objective
Build and evaluate a classification model that predicts the
Loan_Approved label from the applicant information available in the
dataset.
Important Notes
- This dataset contains missing values; complete data cleaning before
  model training.
- The target labels are imbalanced in the non-missing records (652
  No versus 298 Yes). Consider suitable evaluation metrics rather
  than accuracy alone.
- Do not treat correlations as proof of causation.
- A model trained on this dataset is for learning and experimentation
  only. It should not be used to make real lending decisions without
  appropriate validation, fairness assessment, governance and
  regulatory review.
Tools and Libraries
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook