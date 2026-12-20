# Telecom Customer Churn Prediction

CSC-487 Introduction to Data Science, 
Complex Computing Problem 
Bahria University, Karachi Campus
Feroz Alam

This project looks at customer churn in a telecom company. I checked the data for problems, explored it with plots and a few statistical tests, and then trained two models (Logistic Regression and KNN) to predict which customers are likely to leave.

## Dataset

I used the IBM Telco Customer Churn dataset (7,043 customers, 21 columns). The CSV is included in this repo. It was originally taken from IBM's GitHub repository: https://github.com/IBM/telco-customer-churn-on-icp4d

The target column is `Churn`. About 26.5% of customers in the data left.

## Files

- `Churn_Analysis.ipynb` - the whole analysis in notebook
- `Telco-Customer-Churn.csv` - the dataset
- `requirements.txt` - libraries needed
- `results.json` - numbers used in the report (created when the script runs)
- `figures/` - plots (created when the script runs)
- `IDS_A02_Solved.docx` - the report

## How to run

Install the libraries and run the script from the project folder:

```
pip install -r requirements.txt
python churn_analysis.py
```

Python 3.10 or newer is needed. The random seed is 42, so you should get the same numbers each time.

## What the script does

First it checks the data. The `TotalCharges` column was read as text because 11 rows were blank (these are all customers with 0 months of tenure), so I converted it to numbers and filled those with 0. I also checked for duplicates, outliers and inconsistent labels.

Then it makes the plots and runs chi-square and Mann-Whitney tests for a few ideas about why customers leave, like contract type, tenure and internet service.

The data is split 80/20 (stratified) before any scaling or encoding, so the test set stays untouched. I compared three ways of handling the missing values, and KNN with and without scaling. K for KNN was picked with cross-validation on the training data only (K = 75).

Finally both models are tested on the held-out 20% using the confusion matrix, precision, recall, F1 and ROC-AUC.

## Results

On the test set, Logistic Regression got a ROC-AUC of 0.839 and KNN got 0.829. With the default threshold of 0.5, Logistic Regression only caught about 55% of the customers who actually left. Lowering the threshold to 0.33 raised that to about 71%, but with more false alarms. I recommend Logistic Regression with the lower threshold, since it is easier to explain and ranks customers slightly better. The report explains why the best choice depends on how costly a missed churner is compared to a wasted offer.

Customers who churn the most are new customers on month-to-month contracts, paying by electronic check, with fibre internet and no tech support.

## Limitations

- The data is one snapshot with no dates, so I couldn't test over time.
- There is no information about why people left.
- The test set has only 374 churners, so small differences between the models shouldn't be taken too seriously.
- The results show relationships in the data, not proof of cause.
