# Machine Learning Task 1: Sales Prediction Using Linear Regression

## Project Overview
This project uses the Sample Superstore dataset to build a supervised machine learning model that predicts sales. The notebook uses Linear Regression with **Quantity** and **Discount** as input features and **Sales** as the target variable.

## Objective
To train a Linear Regression model and evaluate how well it predicts sales using selected numerical features.

## Dataset
- **File:** `Sample - Superstore.csv`
- **Target column:** `Sales`
- **Input features:** `Quantity`, `Discount`

The notebook loads the CSV using `encoding="latin1"` to handle characters that are not compatible with the default UTF-8 decoding.

## Tools and Libraries
- Python
- Google Colab / Jupyter Notebook
- Pandas
- Scikit-learn

## Machine Learning Workflow

1. **Import libraries** – Import Pandas, `train_test_split`, `LinearRegression`, `mean_absolute_error`, and `r2_score`.
2. **Load the dataset** – Read the Sample Superstore CSV file into a Pandas DataFrame.
3. **Explore the data** – Display the first five rows using `df.head()`.
4. **Select features** – Use `Quantity` and `Discount` as the input variables (`X`).
5. **Select target** – Use `Sales` as the output variable (`y`).
6. **Split the data** – Split the dataset into 75% training data and 25% testing data with `random_state=42`.
7. **Train the model** – Create and fit a `LinearRegression` model using the training data.
8. **Make predictions** – Predict sales for the testing data.
9. **Evaluate the model** – Calculate Mean Absolute Error (MAE) and the R² score.
10. **Compare results** – Create a DataFrame showing actual and predicted sales for the first ten test records.

## Evaluation Metrics

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual sales and predicted sales. A lower value generally indicates smaller prediction errors.
- **R² Score:** Indicates how much of the variation in the target variable is explained by the model. Its interpretation depends on the resulting value; it can also be negative.

The notebook calculates these metrics when it is run. No fixed metric values are stated here because they depend on the execution results.

## How to Run

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `ML_TASK1.ipynb`.
3. Upload `Sample - Superstore.csv` to the Colab session.
4. Run the notebook cells from top to bottom.
5. Review the model evaluation metrics and the actual-versus-predicted sales table.

## Project Files

```text
ML-Task-1/
├── ML_TASK1.ipynb
├── Sample - Superstore.csv
└── README.md
```

## Conclusion
This project demonstrates a basic supervised machine learning workflow using Linear Regression. It covers loading a dataset, selecting input features and a target, splitting data, training a model, generating predictions, and evaluating model performance.

**Algorithm:** Linear Regression  
**Dataset:** Sample Superstore  
**Target:** Sales  
**Features:** Quantity and Discount
