# RCA Activity 1: Multiple Linear Regression -- California Housing

## Overview

This project applies **Simple Linear Regression** and **Multiple Linear
Regression** to predict median house values in California using the
California Housing dataset.

## Objectives

-   Explore and understand the California Housing dataset.
-   Study relationships between housing features and median house value.
-   Build a single-feature linear regression model.
-   Build a multiple linear regression model using all eight input
    features.
-   Evaluate both models using regression metrics.
-   Examine residuals, actual-versus-predicted values, and
    multicollinearity using VIF.
-   Predict the median house value for a sample house.

## Dataset

-   **Name:** California Housing
-   **Source:** `sklearn.datasets.fetch_california_housing`
-   **Rows:** 20,640
-   **Columns:** 9 (8 features and 1 target)
-   **Missing values:** None
-   **Target:** `MedHouseVal`

### Input features

1.  `MedInc` -- Median income
2.  `HouseAge` -- Median house age
3.  `AveRooms` -- Average number of rooms
4.  `AveBedrms` -- Average number of bedrooms
5.  `Population` -- Population
6.  `AveOccup` -- Average household occupancy
7.  `Latitude` -- Latitude
8.  `Longitude` -- Longitude

The target `MedHouseVal` is expressed in units of **\$100,000**.

### Dataset source link

-   **Scikit-learn documentation:**
    https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html
-   **Original California Housing dataset information:**
    https://www.dcc.fc.up.pt/\~ltorgo/Regression/cal_housing.html

## Tools and Libraries

-   Python
-   Google Colab / Jupyter Notebook
-   NumPy
-   pandas
-   Matplotlib
-   Seaborn
-   scikit-learn
-   statsmodels (for VIF, if used in the notebook)

## Methodology

### 1. Data inspection and exploratory data analysis

The dataset was inspected using its shape, column information,
descriptive statistics, and missing-value checks. Exploratory analysis
included boxplots, scatter plots, a correlation matrix, and a heatmap.

The target correlations observed included: - `MedInc`: approximately
+0.69 - `HouseAge`: approximately +0.11 - `AveRooms`: approximately
+0.15 - `AveBedrms`: approximately -0.05 - `Population`: approximately
-0.02 - `AveOccup`: approximately -0.02 - `Latitude`: approximately
-0.14 - `Longitude`: approximately -0.05

`MedInc` showed the strongest positive correlation with the target among
the listed features.

### 2. Train-test split

The data was divided into training and testing sets using an 80:20 split
with `random_state=42`.

-   Training feature shape: `(16512, 8)`
-   Testing feature shape: `(4128, 8)`

### 3. Simple Linear Regression

A model was trained using only `MedInc`.

-   Intercept: `0.4445972917`
-   Coefficient for `MedInc`: `0.4193384939`
-   Test R²: `0.458859`

### 4. Multiple Linear Regression

A second model was trained using all eight input features.

-   Intercept: `-37.0232777061`
-   Test R²: `0.575788`

### 5. Evaluation metrics

  Metric          Simple Linear Regression   Multiple Linear Regression
  ------------- -------------------------- ----------------------------
  MAE                             0.629909                     0.533200
  MSE                             0.709116                     0.555892
  RMSE                            0.842090                     0.745581
  R²                              0.458859                     0.575788
  Adjusted R²                     0.458728                     0.574964

The multiple linear regression model performed better on the test set:
it had lower MAE, MSE, and RMSE, and a higher R² score.

### 6. Multicollinearity check (VIF)

  Feature             VIF
  ------------ ----------
  Latitude       9.206134
  Longitude      8.875984
  AveRooms       7.917240
  AveBedrms      6.609200
  MedInc         2.539815
  HouseAge       1.237337
  Population     1.134824
  AveOccup       1.009733

Latitude, Longitude, AveRooms, and AveBedrms have comparatively elevated
VIF values, indicating potential multicollinearity among these
predictors.

### 7. Sample prediction

For the sample house entered in the notebook:

-   **Predicted median house value:** `2.5383828378`
-   **Approximate value in USD:** `$253,838.28`

The model's predicted target value is in units of \$100,000, so the
approximate USD value is obtained by multiplying the prediction by
100,000.

## Conclusion

The multiple linear regression model performed better than the
single-feature model on the test data. Its R² score was approximately
**0.576**, compared with approximately **0.459** for the simple model.
The multiple-feature model also produced lower prediction errors. The
VIF results show potential multicollinearity for some geographic and
room-related features, which is worth considering when interpreting
individual coefficients.

## How to Run

1.  Open the notebook `RCA_Activity_1_Multiple_Linear_Regression` in
    Google Colab or Jupyter Notebook.
2.  Run the cells in order.
3.  The California Housing dataset is loaded through scikit-learn, so a
    separate local dataset file is not required when the dataset can be
    fetched.
4.  Review the plots, metrics, VIF table, and sample prediction
    generated by the notebook.

## Repository

College GitHub organization: https://github.com/complexiota
