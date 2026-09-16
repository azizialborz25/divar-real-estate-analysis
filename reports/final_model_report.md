# Final Modeling Report — Divar Real Estate Market

## 1. Project Objective

The objective of this project was to analyze the Divar real-estate listings dataset and develop a baseline machine-learning model for predicting residential property listing prices.

The main modeling track focused on listings in the `residential-sell` category.

---

## 2. Dataset

The original dataset contains approximately 1,000,000 real-estate listings and 60 original features.

For the modeling task, the `residential-sell` subset was selected.

After removing listings with invalid or missing target prices, the model-ready dataset contained:

- **533,261 listings**
- Target variable: `price_value`
- Modeling target: `log_price = log1p(price_value)`

The logarithmic transformation was used because the raw price distribution is highly right-skewed and contains extreme values.

---

## 3. Data Preparation

The following data-preparation steps were performed:

- Invalid zero prices were converted to missing values.
- Missing and inconsistent room information was normalized.
- Persian and Arabic digits in construction-year values were normalized.
- Construction years were converted to numeric values.
- Property age was derived from construction year.
- Missing-value indicators were created for selected features.
- A land/property-type indicator was created.
- Building size was log-transformed.
- Listing date information was converted into temporal features.
- City listing frequency was initially investigated as a feature but was removed during feature ablation.
- `user_type` was also removed after ablation because it did not improve the final model.
- The target variable was never used as a predictor.

---

## 4. Train / Validation / Test Strategy

A temporal split was used instead of a random split.

This was chosen to better represent the practical situation in which a model is trained on historical listings and evaluated on future listings.

### Training

Listings up to September 2024:

**328,025 rows**

### Validation

October–November 2024:

**136,590 rows**

### Test

December 2024 onward:

**68,646 original model-ready rows**

After conservative cleaning of clearly identifiable repeated-digit placeholder prices:

**67,327 test rows**

The test set was kept separate from model selection and hyperparameter decisions.

---

## 5. Models Evaluated

Two main modeling approaches were evaluated.

### Ridge Regression

A Ridge regression model was used as a simple linear baseline.

Validation performance:

- MAE (log): approximately **1.063**
- RMSE (log): approximately **2.090**
- R² (log): approximately **0.057**

### CatBoost Regression

CatBoost was selected because the dataset contains a mixture of numerical and categorical variables, including high-cardinality geographic features such as city and neighborhood.

Feature ablation showed that removing `city_listing_frequency` and `user_type` improved validation performance.

Limited depth tuning was then performed using depths 6, 8, and 10.

The depth-6 configuration produced the best validation RMSE among the tested configurations.

---

## 6. Final Model

The final model is:

**CatBoostRegressor**

Configuration:

- Depth: **6**
- Learning rate: **0.05**
- Iterations: **1488**
- Loss function: **RMSE**
- Random seed: **42**

The final model was retrained using the cleaned training and validation data and evaluated on the held-out cleaned test set.

Final model features:

### Numerical

- `building_size`
- `log_building_size`
- `rooms_count_numeric`
- `construction_year_model`
- `property_age`
- `land_size`
- `created_month_index`

### Categorical

- `city_slug`
- `neighborhood_slug`
- `cat3_slug`

### Binary

- `has_rooms_info`
- `has_construction_year`
- `is_land`

---

## 7. Final Test Results

The final model was evaluated on **67,327 cleaned test listings**.

| Metric | Test |
|---|---:|
| MAE (log) | 0.5981 |
| RMSE (log) | 1.4471 |
| R² (log) | 0.2974 |
| MAE (price) | 53.55B |
| RMSE (price) | 1.294T |

The model explains approximately **29.7% of the variance in the log-transformed target** on the held-out test period.

---

## 8. Error Analysis

Error analysis showed substantial variation in model performance across property types.

Apartment listings generally produced smaller log-scale errors than house/villa and land listings.

The analysis also identified a number of observations with extremely small target prices relative to their property characteristics.

Examples included prices such as:

- 1
- 2
- 3
- 5
- 12
- 20

Some listings also contained repeated-digit placeholder-like prices.

A conservative cleaning rule was therefore applied to remove clearly identifiable repeated-digit price patterns.

However, additional suspicious low-price observations remain in the dataset.

This means that the price-scale MAE and RMSE should be interpreted with caution, particularly because a small number of extreme observations can have a large effect on these metrics.

---

## 9. Data Quality Limitations

The dataset contains several characteristics that limit the interpretation of the modeling results:

1. Some listing prices appear to be placeholders or otherwise inconsistent with property characteristics.
2. The distribution of listings is highly uneven over time.
3. Some geographic fields contain substantial missingness.
4. Land, apartment, and house/villa listings have different structural characteristics.
5. The dataset represents listing prices rather than verified transaction prices.
6. Extremely large price values remain present in the source data.
7. The available features do not capture all factors affecting real-estate prices.

Because of these limitations, the final model should be considered a **baseline analytical model**, not a production-grade property valuation system.

---

## 10. Key Findings

The modeling process produced several important findings:

- The raw price target is highly skewed, making log transformation useful.
- A simple Ridge model provides a reasonable baseline but has limited ability to model nonlinear relationships.
- CatBoost provides substantially better validation performance than Ridge.
- Geographic variables, particularly city and neighborhood, are important predictors.
- Building size and room information are also important predictors.
- Removing `user_type` and train-derived `city_listing_frequency` improved the validation result.
- Limited model tuning was sufficient to establish a final baseline without extensive hyperparameter optimization.
- Data quality issues have a substantial effect on evaluation metrics.

---

## 11. Conclusion

This project provides an end-to-end workflow for analyzing and modeling Divar real-estate listing data.

The final CatBoost model achieved an R² of approximately **0.297** on the log-transformed target on the held-out cleaned test set.

The result demonstrates that the available property, geographic, and temporal features contain meaningful information about listing prices, while also showing that a considerable portion of price variation remains unexplained.

The most important limitation is the quality and structure of the source data. Suspicious prices, heterogeneous property types, missing geographic information, and the distinction between listing prices and actual transaction prices all limit the conclusions that can be drawn from the model.

The project therefore serves primarily as a reproducible **data-analysis and machine-learning baseline for the Divar real-estate market**.