# Electric Vehicle Price Prediction using Ridge Regression

## Project Overview

This project uses **Ridge Regression**, a machine learning regression algorithm, to predict the price of electric vehicles (EVs) in India. The model learns the relationship between selected vehicle features and their prices.

## Dataset

The notebook loads the dataset from:

```text
ev_car_India_dataset (1).csv
```

The dataset should be available in the Google Colab `/content/` folder.

The project uses these columns:

| Column | Purpose |
|---|---|
| `Range` | Input feature: vehicle driving range |
| `Power` | Input feature: vehicle power |
| `Battery` | Input feature: battery capacity |
| `Price` | Target: vehicle price to predict |

## Technologies and Libraries

- **Python** – programming language
- **Pandas** – loading and handling tabular data
- **NumPy** – numerical operations
- **Scikit-learn** – preprocessing, model training and evaluation

## Project Workflow

1. Import the required Python libraries.
2. Load the EV dataset using Pandas.
3. Select `Range`, `Power`, and `Battery` as input features.
4. Select `Price` as the target variable.
5. Handle missing values using the median.
6. Split the dataset into training and testing sets (80% training and 20% testing).
7. Standardize the input features using `StandardScaler`.
8. Create a Ridge Regression model with `alpha=1.0`.
9. Train the model using the training data.
10. Predict EV prices for the training and testing data.
11. Evaluate model performance using MAE, RMSE, and R² score.
12. Compare actual prices with predicted prices.
13. Test different alpha values to observe their effect on MAE.

## Model Evaluation

The notebook reports the following results for its current run:

### Training Performance

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 6.73 |
| Root Mean Squared Error (RMSE) | 8.00 |
| R² Score | 0.849 |

### Testing Performance

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 12.93 |
| Root Mean Squared Error (RMSE) | 13.84 |
| R² Score | 0.635 |

*These values are the outputs saved in the notebook and may vary if the dataset or model settings change.*

## Alpha Comparison

The notebook checks the following Ridge Regression alpha values:

| Alpha | MAE |
|---:|---:|
| 0 | 12.27 |
| 0.01 | 12.28 |
| 1 | 12.93 |
| 10 | 13.10 |
| 100 | 16.31 |

A larger alpha applies stronger regularization. In this notebook's saved run, alpha `0` gives the lowest MAE among the tested values.

## How to Run the Project

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `ML_TASK_3.ipynb`.
3. Upload `ev_car_India_dataset (1).csv` to the Colab session.
4. Check that the CSV file is in `/content/`, or update the file path in the `pd.read_csv()` statement.
5. Run the notebook cells from top to bottom.

## Conclusion

This project demonstrates how Ridge Regression can be used to estimate electric vehicle prices from vehicle range, power, and battery capacity. The model is trained and tested, its predictions are compared with actual prices, and different alpha values are evaluated to understand the effect of regularization.

## Author

Add your name here.
