# Healthcare Data Analysis & Diabetes Prediction

## Project Overview
This project focuses on analyzing healthcare data and predicting diabetes using Machine Learning techniques. The project uses the Pima Indians Diabetes Dataset containing 768 records and 8 input features.

## Objectives
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Apply statistical hypothesis testing.
- Build a Diabetes Prediction Model.
- Evaluate model performance.
- Create an interactive Power BI dashboard.

## Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Power BI
- Jupyter Notebook

## Data Cleaning
- Identified invalid zero values in medical measurement columns.
- Replaced invalid zeros with missing values.
- Applied median imputation.
- Checked duplicate records.

## Statistical Analysis
Performed independent t-tests to compare diabetic and non-diabetic groups across selected features.

## Machine Learning
- Algorithm: Logistic Regression
- Also evaluated: Balanced Logistic Regression
- Accuracy: 73.38%
- Recall for diabetes-positive class: 70%
- ROC-AUC: Approximately 0.813

## Key Findings
- Glucose and BMI had the strongest positive coefficients in the balanced Logistic Regression model.
- The balanced model improved recall for the positive class.
- The model involves a trade-off between false positives and false negatives.

## Power BI Dashboard
Created an interactive dashboard containing:
- Total Records
- Diabetes Positive Cases
- Diabetes Positive Percentage
- Average Glucose Level
- Diabetes Distribution
- Average Glucose by Diabetes Status
- Average BMI by Diabetes Status
- Diabetes Cases by Age Group
- Glucose vs BMI

## Conclusion
This project demonstrates the use of statistical analysis, data visualization, and machine learning for healthcare data analysis.

**Disclaimer:** This project is for educational purposes only and is not intended for medical diagnosis or treatment.
