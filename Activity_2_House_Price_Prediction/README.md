# Activity 2 – Simple House Price Prediction

**Unit II – Supervised Learning: Regression | 5 Marks | Online**

## Objective
Build and evaluate a Linear Regression model that predicts a continuous numerical house/property price using one or more property features.

## Dataset and provenance
- File: `data/residential_property_prices_raw.csv`
- Dataset: Residential Property Prices
- Raw shape: 721 rows × 8 columns
- Target: `sale_price_inr` (Indian rupees)
- Input feature: `area_sqft` (square feet)
- Provenance: locally generated synthetic educational data using a fixed random seed. These are not real property listings or market prices.
- The CSV contains missing predictor values and a duplicate row. The target remains numerical and continuous.

**CIE source requirement note:** The instructions prefer a reliable open-source house/property dataset. This generated dataset is transparently disclosed. If an externally sourced dataset is mandatory, replace the CSV with a properly cited public dataset and rerun the notebook.

## Model and measured results
- Train/test split: 80:20; random state 42.
- Training observations: 576.
- Testing observations: 144.
- Model: median imputation + single-feature Linear Regression in a scikit-learn Pipeline.
- Intercept: ₹1,881,061.02.
- Coefficient: ₹8,996.89 per square foot.
- Equation: `Predicted price (₹) = 1,881,061.02 + (8,996.89 × area_sqft)`.
- MAE: ₹1,840,491.79.
- MSE: 5,583,122,181,238.03 INR².
- RMSE: ₹2,362,863.13.
- R²: 0.7841.
- New example: 1,500 sq ft → predicted price ₹15,376,395.98.

These results describe only the included synthetic dataset. They are not real-market estimates.

## Files
- `Activity_2_House_Price_Prediction.ipynb` – detailed, executed notebook covering all ten activity steps.
- `data/residential_property_prices_raw.csv` – original local dataset.
- `outputs/missing_values_before_modeling.csv` – missing-value count and percentage report.
- `outputs/01_area_vs_actual_price.png` – feature/target scatter plot.
- `outputs/test_actual_vs_predicted.csv` – test-set actual and predicted values.
- `outputs/regression_metrics.csv` – MAE, MSE, RMSE and R².
- `outputs/02_actual_vs_predicted.png` – actual-versus-predicted chart with perfect-prediction line.
- `outputs/new_example_prediction.csv` – new example and prediction.
- `outputs/linear_regression_house_price_pipeline.joblib` – fitted preprocessing/model pipeline.

## Cleaning and modeling decisions
- Exact duplicate rows are removed after inspection.
- Non-positive area values, if present, are treated as missing.
- Missing `area_sqft` values are imputed by the median learned from training data only.
- `property_id` is not used as a feature.
- The test set is kept separate from model training.
- Only `area_sqft` is used for the requested simple one-feature baseline; other property factors are discussed as limitations.

## Run locally
Open the notebook from this folder and run all cells. It reads the included local CSV using a relative path; no GitHub URL or API is used.

## Suggested public repository name
`ML-CIE2-Activity2-House-Price-Prediction-[YOUR_ROLL_NUMBER]`

## Faculty profile and acknowledgement
Faculty profile: https://github.com/Princy2129

Include this acknowledgement in the public repository README:

> This project was completed as part of the Machine Learning CIE 2 activity. Faculty reference and Machine Learning learning resources: https://github.com/Princy2129

Each student must create and maintain their own public repository. Do not request access to or attempt to modify the faculty's GitHub account.
