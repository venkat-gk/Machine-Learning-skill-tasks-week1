# Week 1 – Sales Prediction Using Simple Linear Regression

## Project Details
- **Subject:** Machine Learning
- **Week:** 1
- **Platform:** Jupyter Notebook
- **Dataset:** Superstore Dataset – Final
- **Repository name:** `Week-1-Sales-Prediction`

## Objective
To implement a basic Linear Regression model using a retail dataset and predict sales based on numerical input features.

## Dataset
The project uses `Sample - Superstore.csv`, containing retail transaction details such as product category, quantity, discount, sales, and profit.

Kaggle dataset: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

## Features and Target
- **Input features (X):** `Quantity`, `Discount`
- **Target variable (y):** `Sales`

## Tools and Libraries
- Python 3
- Jupyter Notebook
- Pandas
- Scikit-learn

Install the required libraries:

```bash
pip install pandas scikit-learn notebook
```

## Steps Performed
1. Load the CSV dataset using Pandas.
2. Display the first five records.
3. Inspect the dataset shape, column names, and data types.
4. Select `Quantity` and `Discount` as input features.
5. Select `Sales` as the target variable.
6. Split the data into training and testing sets (80:20).
7. Create and train a `LinearRegression` model.
8. Predict sales for the testing data.
9. Evaluate the model using Mean Absolute Error (MAE) and R² Score.

## Project Files
```text
Week-1-Sales-Prediction/
├── Week1_Sales_Prediction.ipynb
├── Sample - Superstore.csv
└── README.md
```

## How to Run
1. Download or clone this repository.
2. Keep `Week1_Sales_Prediction.ipynb` and `Sample - Superstore.csv` in the same folder.
3. Install the libraries listed above.
4. Open Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open `Week1_Sales_Prediction.ipynb` and select **Run All**.

## Evaluation Metrics
- **Mean Absolute Error (MAE):** Average absolute difference between actual and predicted sales.
- **R² Score:** Indicates the proportion of variance in sales explained by the model.

## Expected Output
The notebook displays:
- First five dataset records
- Dataset dimensions, columns, and data types
- Selected input features and target
- Training and testing shapes
- Predicted sales values
- MAE and R² Score

## Submission
Create a public GitHub repository named `Week-1-Sales-Prediction` and upload the notebook, this README, and optionally the CSV dataset. Submit the repository URL to your mentor.
