# Real Estate Price Prediction & Power BI Analytics (Task 3)

An end-to-end data exploration, regression modeling, and Power BI export workflow for predicting residential property prices (`Price`) using structural, amenity, and location features from `real_estate_dataset3.csv`.

## Project Overview

This notebook (`Powerbi3.html`) walks through:
1. **Data Inspection & Cleaning Check:** Verifying dataset dimensions, data types, missing values, and duplicate records.
2. **Exploratory Data Analysis (EDA):** Computing summary statistics and ranking feature correlations against `Price` (excluding `ID`)[cite: 11].
3. **Train/Test Split:** Splitting features (`X`) and target (`y`) into an **80/20** train/test split (`random_state=42`, resulting in 400 training rows and 100 test rows across 10 feature columns)[cite: 11].
4. **Model Training & Evaluation:** Comparing **Linear Regression** and **Random Forest Regressor** (`n_estimators=100`, `random_state=42`) using MAE, RMSE, and $R^2$[cite: 11].
5. **Visualization & Power BI Export:** Generating comparison plots (`model_predictions_comparison.png`) and exporting structured CSV files for Power BI dashboarding[cite: 11].

## Dataset Summary

- **Source File:** `real_estate_dataset3.csv`[cite: 11]
- **Dimensions:** `500` rows × `12` columns[cite: 11]
- **Data Quality:** `0` missing values and `0` duplicate rows[cite: 11]

### Columns & Key Statistics

| Column | Type | Mean | Median (50%) | Std Dev | Min | Max |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `ID` | `int64` | 250.50 | 250.50 | 144.48 | 1.00 | 500.00 |
| `Square_Feet` | `float64` | 174.64 | 178.29 | 74.67 | 51.27 | 298.24 |
| `Num_Bedrooms` | `int64` | 2.96 | 3.00 | 1.44 | 1.00 | 5.00 |
| `Num_Bathrooms` | `int64` | 1.98 | 2.00 | 0.82 | 1.00 | 3.00 |
| `Num_Floors` | `int64` | 1.96 | 2.00 | 0.80 | 1.00 | 3.00 |
| `Year_Built` | `int64` | 1957.60 | 1959.00 | 35.49 | 1900.00 | 2022.00 |
| `Has_Garden` | `int64` | 0.54 | 1.00 | 0.50 | 0.00 | 1.00 |
| `Has_Pool` | `int64` | 0.49 | 0.00 | 0.50 | 0.00 | 1.00 |
| `Garage_Size` | `int64` | 30.17 | 30.00 | 11.58 | 10.00 | 49.00 |
| `Location_Score` | `float64` | 5.16 | 5.21 | 2.85 | 0.0044 | 10.00 |
| `Distance_to_Center` | `float64` | 10.47 | 10.89 | 5.59 | 0.06 | 19.93 |
| `Price` *(Target)* | `float64` | $582,209.63 | $574,724.11 | $122,273.39 | $276,892.47 | $960,678.27 |

### Top Correlations with `Price`
- `Num_Bedrooms`: `0.5640`[cite: 11]
- `Square_Feet`: `0.5586`[cite: 11]
- `Year_Built`: `0.4183`[cite: 11]
- `Num_Floors`: `0.1774`[cite: 11]
- `Num_Bathrooms`: `0.1567`[cite: 11]

## Model Performance (Test Set)

| Model | MAE ($) | RMSE ($) | $R^2$ Score |
| :--- | :---: | :---: | :---: |
| **Linear Regression** | **$16,851.00** | **$20,922.01** | **0.9709** |
| Random Forest Regressor | $41,747.45 | $51,198.88 | 0.8257 |

- **Best Performing Model:** **Linear Regression** ($R^2 = 0.9709$)[cite: 11].

## Outputs & Power BI Deliverables

- `model_predictions_comparison.png`: Side-by-side visualization of **Actual vs. Predicted (Linear Regression)** prices and **Model $R^2$ Comparison**[cite: 11].
- `task3_predictions_powerbi.csv`: Test-set features paired with `Actual_Price`, `LR_Predicted_Price`, `RF_Predicted_Price`, `LR_Error`, and `LR_Abs_Error`[cite: 11].
- `task3_model_metrics_powerbi.csv`: Summary comparison table of `MAE ($)`, `RMSE ($)`, and `R2 Score` for Power BI reporting[cite: 11].

## Setup & Usage

1. Ensure `real_estate_dataset3.csv` is in the working directory[cite: 11].
2. Install required Python libraries:
   ```bash
   pip install pandas numpy matplotlib scikit-learn
