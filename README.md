# House Price Prediction

## Overview

This project predicts house prices using Machine Learning. The dataset was analyzed, preprocessed, and used to train regression models. Model performance was evaluated using standard regression metrics, and the best-performing model was saved for future predictions.

## Objective

* Perform Exploratory Data Analysis (EDA)
* Visualize the dataset using different plots
* Build and compare regression models
* Evaluate model performance
* Save the best model for inference

## Dataset

* **Dataset:** House Price Prediction Dataset
* **Source:** https://www.kaggle.com/datasets/bhanupratapbiswas/house-price-prediction

## Tools and Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib

## Project Workflow

1. Import required libraries.
2. Load the dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Check for missing values.
5. Create visualizations:

   * Histogram
   * Scatter Plot
   * Box Plot
   * Correlation Heatmap
6. Prepare features and target variable.
7. Split the dataset into training and testing sets.
8. Train Linear Regression and Decision Tree Regression models.
9. Evaluate the models using MAE, RMSE, and R² Score.
10. Compare model performance.
11. Save the best model using Joblib.
12. Perform sample inference using the saved model.

## Model Performance

| Model                    |       MAE |       RMSE | R² Score |
| ------------------------ | --------: | ---------: | -------: |
| Linear Regression        | 210908.17 |  993439.36 |   0.0323 |
| Decision Tree Regression | 262910.02 | 1025729.90 |  -0.0316 |

### Best Model

**Linear Regression** performed better than Decision Tree Regression based on the evaluation metrics.

## Files Included

* `house_price_prediction.ipynb` – Jupyter Notebook
* `data.csv` – Dataset
* `house_price_model.pkl` – Saved Machine Learning model
* `README.md` – Project documentation

## How to Run

1. Clone the repository.
2. Install the required libraries:

   ```
   pip install pandas numpy matplotlib seaborn scikit-learn joblib
   ```
3. Open `house_price_prediction.ipynb`.
4. Run all cells in order.
5. The trained model will be saved as `house_price_model.pkl`.

## Sample Prediction

The saved model can be loaded using Joblib and used to predict house prices on new data.

## Author

**Pallavi Mulugu**

InternSpark Machine Learning Internship
