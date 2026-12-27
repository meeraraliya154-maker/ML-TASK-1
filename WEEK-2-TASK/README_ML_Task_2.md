# Machine Learning Task 2: Customer Churn Prediction

## Project Overview
This project builds a supervised machine learning model to predict whether a telecom customer is likely to leave the service (customer churn). It uses the Telco Customer Churn dataset and the Logistic Regression algorithm.

## Objective
To classify customers into two categories:
- **Yes (1):** The customer churned.
- **No (0):** The customer did not churn.

## Dataset
- **Dataset file:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`
- **Target column:** `Churn`
- **Input features used:**
  - `tenure`
  - `MonthlyCharges`
  - `TotalCharges`
  - `Contract`
  - `InternetService`
  - `PaymentMethod`

The notebook expects the CSV file to be available at `/content/WA_Fn-UseC_-Telco-Customer-Churn.csv` in Google Colab.

## Tools and Libraries
- Python
- Google Colab / Jupyter Notebook
- Pandas
- Scikit-learn
  - `train_test_split`
  - `StandardScaler`
  - `LogisticRegression`
  - `accuracy_score`
  - `confusion_matrix`

## Machine Learning Workflow

1. **Import libraries** – Import Pandas and the required Scikit-learn modules.
2. **Load the dataset** – Read the Telco Customer Churn CSV file into a Pandas DataFrame.
3. **Explore the dataset** – Display the first five records using `df.head()`.
4. **Select input features** – Select tenure, monthly charges, total charges, contract, internet service, and payment method.
5. **Select the target variable** – Convert the `Churn` values from `Yes` and `No` into numeric labels (`1` and `0`).
6. **Convert TotalCharges to numeric** – Use `pd.to_numeric()` with `errors='coerce'` so values that cannot be converted become missing values.
7. **Handle missing values** – Fill missing numeric feature values using the median of the numeric columns.
8. **Encode categorical features** – Apply one-hot encoding with `pd.get_dummies()` and `drop_first=True`.
9. **Split the dataset** – Use 80% of the data for training and 20% for testing, with `random_state=42`.
10. **Standardize features** – Fit `StandardScaler` on the training features and use it to transform both training and testing features.
11. **Create and train the model** – Create a Logistic Regression model with `max_iter=1000` and fit it on the training data.
12. **Predict customer churn** – Generate predictions for the test data.
13. **Evaluate the model** – Calculate accuracy and display the confusion matrix.

## Algorithm Used: Logistic Regression
Logistic Regression is a supervised classification algorithm. It estimates the probability of an input belonging to a class and is commonly used for binary classification problems such as predicting customer churn.

## Evaluation Metrics

- **Accuracy:** The percentage of test records classified correctly.
- **Confusion Matrix:** Shows the counts of correct and incorrect predictions for each class, helping evaluate how well the model identifies churn and non-churn customers.

The actual accuracy and confusion matrix are printed when the notebook is executed. Their values are not included here because they depend on the dataset and execution.

## How to Run the Project

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `ML_task_2 (1).ipynb`.
3. Upload `WA_Fn-UseC_-Telco-Customer-Churn.csv`.
4. If the CSV is uploaded to a different location, update the file path in the dataset-loading cell.
5. Run all notebook cells from top to bottom.
6. Review the predicted churn labels, accuracy, and confusion matrix.

## Project Structure

```text
ML-Task-2/
├── ML_task_2 (1).ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── README.md
```

## Conclusion
This project demonstrates a basic customer churn classification workflow using Logistic Regression. It covers data loading, feature selection, target encoding, missing-value handling, categorical encoding, train-test splitting, feature standardization, model training, prediction, and evaluation.

**Project:** Machine Learning Task 2  
**Problem Type:** Binary Classification  
**Algorithm:** Logistic Regression  
**Dataset:** Telco Customer Churn  
**Target:** Churn
