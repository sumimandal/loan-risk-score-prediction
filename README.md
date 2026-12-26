# Predicting Loan Applicants' Risk Scores

This project compares four regression models for predicting a loan applicant's financial risk score. It uses 20,000 synthetic loan records from Kaggle.

I wrote the code for this project. It was submitted as a team assignment for the MSc Business Analytics at Dublin Business School (2025), and is shared with my teammates' agreement.

## Results

| Model | Training R² | Test R² |
|---|---|---|
| Random Forest | 0.996 | **0.975** |
| Elastic Net | 0.939 | 0.936 |
| Linear Regression | 0.939 | 0.936 |
| SVR | 0.788 | 0.793 |

- **Random Forest was the most accurate**, explaining about 97% of the variation in risk scores on the test set.
- **Linear models came close** and are easier to explain, which matters in lending decisions.
- **Regularisation made little difference** to the linear model, which was not overfitting to begin with.

## Method

1. **Prepare:** check for missing values and outliers, split dates into parts, and encode categories
2. **Select features:** remove highly correlated variables, then keep those with a p-value of 0.05 or less
3. **Split:** 80% training and 20% testing
4. **Tune:** grid search with 5-fold cross-validation
5. **Compare:** training, test and modified R²

## Limitations

- `LoanApproved` is used as an input and is the most important feature in the Random Forest (39%). A lender would not know this before assessing an applicant, so real-world results would probably be lower.
- The data is synthetic, so the results may not carry over to real applicants.
- SVR was tuned over a small set of values because of long run times, so its result could probably be improved.
- The prediction at the end of the notebook uses placeholder values. It shows how to load the saved model and is not a realistic applicant.

## Files

- [`loan-risk-score-prediction.ipynb`](loan-risk-score-prediction.ipynb): code and results

The dataset is not included. To run the notebook, download the data and change the path in the `read_csv` line.

## Tools

Python, pandas, scikit-learn, statsmodels, seaborn, Plotly, Google Colab

## Data source

[Financial Risk for Loan Approval, Kaggle](https://www.kaggle.com/code/mahmoudramzy97/financial-risk-for-loan-approval)

## Author

Sumi Mandal
