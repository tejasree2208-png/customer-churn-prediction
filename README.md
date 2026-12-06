# Customer Churn Prediction

Machine learning project to predict which telecom customers are likely to leave (churn), so the company can target retention offers.

## Dataset
Telco Customer Churn dataset (IBM sample data): 7,043 customers, 21 features. About 26.5% of customers churned.

## Approach
1. Data cleaning: converted TotalCharges to numeric, removed 11 rows with missing values (new customers with 0 tenure), dropped customerID.
2. EDA: explored churn by contract type, tenure and monthly charges.
3. Preprocessing: one-hot encoding of categorical columns, standard scaling of numeric columns, stratified 80/20 train-test split.
4. Models: Logistic Regression and Random Forest, with and without class balancing.
5. Evaluation: accuracy, precision, recall, F1-score and confusion matrix.

## Results
| Model | Accuracy | Churn Recall | Churn Precision | Churn F1 |
|---|---|---|---|---|
| Logistic Regression | 80.3% | 0.57 | 0.65 | 0.61 |
| Random Forest | 78.7% | 0.51 | 0.62 | 0.56 |
| Logistic Regression (balanced) | 72.6% | 0.79 | 0.49 | 0.61 |
| Random Forest (balanced) | 76.8% | 0.75 | 0.55 | 0.63 |

The balanced Random Forest gave the best trade-off, catching 75% of churning customers.

## Key insights
- Customers on month-to-month contracts churn far more than those on one- or two-year contracts.
- Churners tend to have short tenure and higher monthly charges.
- Top predictors: tenure, total charges, monthly charges, contract type, fiber optic internet.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## How to run
Open the notebook in Google Colab or Jupyter and run all cells.
