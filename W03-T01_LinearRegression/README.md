# California Housing Price Prediction

## Project Overview

This project focuses on predicting house prices using the **California Housing Dataset** provided by Scikit-learn. It uses Linear Regression, a supervised machine learning algorithm, to understand the relationship between housing features and median house values.

The project also compares Linear Regression with a mean baseline model and includes a manual implementation of Gradient Descent using NumPy.

## Objectives

- Load and explore the California Housing dataset.
- Understand the meaning of each feature.
- Perform Exploratory Data Analysis (EDA).
- Train a Linear Regression model.
- Evaluate the model using MAE, RMSE, and R².
- Compare the model with a mean baseline.
- Analyze feature coefficients.
- Visualize actual and predicted house prices.
- Implement Gradient Descent using NumPy (optional challenge).

## Dataset Information

The California Housing dataset contains information about housing districts in California.

- **Total observations:** 20,640
- **Input features:** 8
- **Target variable:** Median House Value
- **Source:** Scikit-learn built-in dataset

### Features Description

| Feature | Description |
|---|---|
| MedInc | Median income of households |
| HouseAge | Median house age |
| AveRooms | Average number of rooms |
| AveBedrms | Average number of bedrooms |
| Population | District population |
| AveOccup | Average household occupancy |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |
| Target | Median house value (in units of $100,000) |

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

### 1. Data Loading and Exploration
Loaded the California Housing dataset and converted it into a Pandas DataFrame. Checked dataset information, missing values, and statistical summaries.

### 2. Exploratory Data Analysis (EDA)
Created visualizations to understand the dataset:
- Histogram of median house values.
- Scatter plot of median income versus house prices.

### 3. Data Splitting
Divided the dataset into:
- 80% Training Data
- 20% Testing Data

Used `random_state=42` to ensure reproducibility.

### 4. Model Training
Trained a Linear Regression model using Scikit-learn to predict median house values.

### 5. Model Evaluation
Evaluated model performance using:

| Metric | Purpose |
|---|---|
| MAE | Measures average absolute prediction error |
| RMSE | Measures prediction error while penalizing large errors |
| R² Score | Measures how well the model explains variations in house prices |

Compared the results with a mean baseline model that always predicts the average training price.

### 6. Feature Coefficient Analysis
Printed the Linear Regression coefficients alongside their corresponding feature names to understand which features positively or negatively influence predicted house prices.

### 7. Actual vs Predicted Visualization
Created a scatter plot comparing actual house prices with predicted prices to identify accurate predictions and large prediction errors.

## Pro Challenge: Gradient Descent

Implemented Gradient Descent from scratch using NumPy for one-feature Linear Regression.

The implementation includes:
- Parameter initialization.
- Learning rate selection.
- Gradient calculation.
- Weight and bias updates.
- Comparison with Scikit-learn Linear Regression.

The selected feature for this challenge is `MedInc`.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the project folder:

   ```bash
   cd california-housing-prediction
   ```

3. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn
   ```

4. Open the notebook in Google Colab or Jupyter Notebook.

5. Run all cells sequentially to reproduce the analysis, model training, evaluation, and visualizations.

## Results

The project evaluates Linear Regression against the mean baseline using MAE, RMSE, and R².

Actual evaluation results should be added after running the notebook.

| Model | MAE | RMSE | R² Score |
|---|---|---|---|
| Linear Regression | To be updated | To be updated | To be updated |
| Mean Baseline | To be updated | To be updated | To be updated |

## Conclusion

This project demonstrates the application of Linear Regression for predicting California housing prices. Through exploratory data analysis, model training, and evaluation, it provides an understanding of how different housing features relate to median house values.

The baseline comparison helps evaluate model performance, while coefficient analysis provides insights into feature relationships. The optional Gradient Descent implementation further demonstrates how Linear Regression can be trained mathematically without relying on Scikit-learn.

## Acknowledgements

- Scikit-learn documentation
- California Housing Dataset
- NumPy and Pandas documentation