Medical Insurance Charge Prediction using Linear Regression
1. Problem Statement

The objective of this project is to predict individual medical insurance charges based on demographic and health-related factors such as age, BMI, smoking status, and region.

2. Dataset Description

The dataset contains the following features:

Age

Sex

BMI (Body Mass Index)

Number of Children

Smoker Status

Region

Charges (Target Variable)

The target variable is insurance charges, which represents the medical cost billed to an individual.


3. Methodology

The project follows a structured machine learning workflow:

Performed exploratory data analysis (EDA)

Analyzed feature correlations

Encoded categorical variables

Split the dataset into training and testing sets

Trained a Linear Regression model

Evaluated model performance using RMSE, MAE, and R² score

Interpreted model coefficients

Saved the trained model using pickle


4. Model Performance

The final multi-feature Linear Regression model achieved:

R² Score: ~0.74

Reasonable RMSE and MAE values indicating moderate prediction accuracy

Smoking status was identified as the most significant predictor of insurance charges.



5. Key Insights

Smoking significantly increases medical insurance costs.

Age and BMI have moderate influence on charges.

Insurance charges exhibit positive skewness due to high-cost cases.



6. Future Improvements

Apply regularization techniques such as Ridge and Lasso Regression

Perform cross-validation for improved generalization

Deploy the model as a web application

