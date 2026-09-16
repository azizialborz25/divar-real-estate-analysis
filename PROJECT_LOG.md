
Project Log

Phase 1 — Business Understanding & Dataset Exploration

Objective

Prepare the project environment, understand the dataset structure, and establish the project foundation before exploratory analysis.

Sessions Completed

Session 1.1

Business understanding

Completed:

Defined project objective.

Defined target variable.

Defined evaluation metrics.

Session 1.2

Project setup

Completed:

Created project structure.

Created virtual environment.

Installed project dependencies.

Initialized notebook structure.

Session 1.3

Dataset loading

Completed:

Loaded dataset successfully.

Verified dataset dimensions.

Checked duplicate rows.

Measured memory usage.

Results:

Rows: 1,000,000

Columns: 60

Memory Usage: 1467.84 MB

Duplicate Rows: 0

Session 1.4

Dataset profiling

Completed:

Generated dataset metadata.

Calculated missing values.

Calculated unique values.

Identified preliminary feature roles.

Artifacts:

reports/dataset_metadata.csv

Session 1.5

Feature classification

Completed:

Created feature dictionary.

Classified initial business types.

Classified initial ML roles.

Artifacts:

docs/data_dictionary/feature_dictionary.csv

Decisions

Python 3.11

Virtual Environment (.venv)

Project structure based on Cookiecutter Data Science principles.

All outputs stored under reports/.

Documentation maintained throughout the project.

Phase 2 — Exploratory Data Analysis

Phase 2 — Session 2.1

Objective

Assess the overall quality of the dataset before any preprocessing.

Completed

Created 02_exploratory_data_analysis.ipynb

Evaluated duplicate rows

Evaluated duplicate columns

Checked data types

Identified constant columns

Generated data_quality_report.csv

Findings

No duplicate rows

No constant columns

Mixed data types (str, object, float64)

Missing values concentrated in several columns

Decision

No preprocessing applied.

Data remains identical to the raw dataset.

Phase 2 — Session 2.2

Objective

Analyze missing values and determine whether they are random or business-driven.

Completed

Generated missing value summary.

Categorized features by missing percentage.

Investigated price-related attributes across listing categories.

Compared missingness across business categories.

Key Findings

More than two-thirds of the features contain over 50% missing values.

Missing values are not randomly distributed.

price_value, rent_value, and credit_value exhibit business-driven missing patterns.

Different listing categories represent different business processes.

Decisions

No features will be removed based solely on missing percentage.

Missing mechanisms will be considered during preprocessing.

The dataset will not be treated as a single homogeneous real-estate problem.

Phase 2 — Session 2.3

Objective

Analyze the distribution of residential sale prices.

Completed

Created residential sale subset.

Examined descriptive statistics.

Compared mean and median.

Visualized distribution using histogram and boxplot.

Applied logarithmic transformation.

Investigated extreme price values.

Key Findings

Residential sale subset contains approximately 535k listings.

Raw prices are extremely right-skewed (Skewness ≈ 112.7).

Mean price is substantially higher than median due to extreme high-value properties.

Extreme values exist in both property price and building size.

Some very large building sizes belong to land listings and should not automatically be treated as erroneous.

price_value == 0 was identified as an invalid target value for price modeling.

Decisions

Future regression models will use log1p(price_value) as the target transformation.

Outliers will not be removed automatically.

Extreme observations will be evaluated according to their business context.

Land listings must be distinguished from residential buildings during preprocessing and modeling.

Phase 2 — Session 2.4

Objective

Investigate the structural characteristics of sale listings and identify important predictors.

Completed

Examined cat3_slug distribution.

Analyzed city-level listing counts and median prices.

Investigated building size.

Investigated room-count information.

Investigated construction-year information.

Examined correlations between numerical variables and log-transformed price.

Key Findings

Major sale categories:

apartment-sell: 303,380

house-villa-sell: 121,748

plot-old: 109,836

Top cities by listing volume include:

Tehran

Mashhad

Karaj

Isfahan

Shiraz

Tabriz

The relationship between building size and log price is positive but moderate:

Spearman correlation ≈ 0.205

Decisions

Building size will be retained as an important numerical feature.

Room count and construction year will be standardized before modeling.

City and neighborhood information will be retained as categorical information.

Listing category will remain an important modeling variable.

Land listings will be explicitly identified.

Phase 3 — Data Cleaning & Feature Engineering

Objective

Prepare the sale listings for reproducible machine learning while preserving business-driven information contained in the original dataset.

Phase 3 — Session 3.1

Objective

Standardize non-numeric features that represent numerical concepts.

Completed

Converted Persian room-count categories to numeric values.

Identified construction year as a non-standard numerical feature.

Created standardized feature representations.

Recorded feature standardization status.

Key Findings

rooms_count contained categorical Persian values such as:

یک

دو

سه

چهار

پنج یا بیشتر

بدون اتاق

These were mapped to numerical representations.

Decisions

rooms_count_numeric will be used as the numerical representation of room count.

construction_year requires additional business-aware handling because of values such as قبل از ۱۳۷۰.

Artifacts

Feature standardization outputs

Updated analysis notebook

Phase 3 — Session 3.2

Objective

Analyze missing values in the sale subset and determine appropriate treatment strategies.

Completed

Generated feature-level missingness report.

Compared missingness patterns between room count and construction year.

Investigated missingness across property categories.

Examined the relationship between missing room information and land listings.

Key Findings

Missing room information and missing construction year are almost perfectly aligned.

Approximately 20.6% of sale listings lack room information.

Approximately 20.6% lack construction-year information.

Nearly all land listings have missing room information.

Missingness is therefore strongly business-dependent.

Decisions

Missing room count will not be blindly imputed.

Missing construction year will not be blindly imputed.

Missingness indicators will be created.

neighborhood_slug missingness will be preserved because missingness may itself contain information.

Building size and city missingness are negligible and will not justify row removal.

Phase 3 — Session 3.3

Objective

Identify and correct invalid or extreme values according to business rules.

Completed

Investigated price distribution and extreme percentiles.

Investigated building-size distribution.

Investigated large building-size observations.

Identified zero-valued prices.

Created business-rule-based cleaning logic.

Key Findings

price_value == 0 occurs in 1,703 records before conversion to missing values.

Large building sizes are strongly associated with land listings.

Extreme building sizes cannot be classified as errors solely from their magnitude.

Some high-value prices may represent legitimate properties.

Decisions

Zero price is treated as missing for price modeling.

Extreme values are not removed solely because they are statistically unusual.

Land status is explicitly represented using is_land.

Business context takes precedence over purely statistical outlier removal.

Cleaning Rules

BR-001: Invalid zero price handling

BR-002: Land identification

BR-003: Validation of non-land records with missing room information

Cleaning Summary

BR-001: Applied

BR-002: Validated

BR-003: Validated

Phase 3 — Session 3.4

Objective

Create meaningful model-ready features from standardized data.

Completed

Created construction_year_clean.

Created property_age.

Created has_rooms_info.

Created has_construction_year.

Created log_building_size.

Created city_listing_frequency.

Key Findings

property_age statistics:

Count: 425,119

Median: 8 years

Mean: approximately 9.46 years

Maximum: 35 years

The availability indicators cover the complete sale dataset:

has_rooms_info: 558,708 non-null values

has_construction_year: 558,708 non-null values

Decisions

Availability indicators will be retained.

Both raw and logarithmic representations of building size will be retained for model comparison.

City listing frequency will be treated as a leakage-sensitive feature.

Artifacts

Feature engineering outputs

Updated exploratory notebook

Phase 3 — Session 3.5

Objective

Finalize the feature set and prepare the dataset for machine learning.

Completed

Validated engineered features.

Defined candidate model features.

Created the modeling target.

Evaluated target transformation.

Created a model-ready subset containing valid targets.

Reviewed feature missingness.

Reviewed potential data leakage.

Defined final feature roles.

Target

Raw target:

price_value

Model target:

log_price = log1p(price_value)

Target Transformation Results

Raw price skewness:

Approximately 112.73

Log-transformed target skewness:

Approximately -4.40

The logarithmic transformation substantially reduces the extreme right-skewness of the original price distribution.

Modeling Dataset

Sale subset before target filtering: 558,708 rows

Rows with valid modeling target: 533,261

Rows removed because of missing target: 25,447

No feature-based row deletion was performed at this stage.

Feature Missingness

Important missingness levels in the modeling dataset:

neighborhood_slug: approximately 58.61%

rooms_count_numeric: approximately 20.60%

property_age: approximately 20.60%

construction_year_clean: approximately 20.60%

building_size: approximately 0.004%

log_building_size: approximately 0.004%

city_listing_frequency: approximately 0.0002%

city_slug: approximately 0.0002%

Decisions

Missing target values are excluded from model training.

Missing feature values are not removed at this stage.

Feature imputation will be handled inside the modeling pipeline.

neighborhood_slug will be retained despite high missingness.

rooms_count_numeric and construction_year_clean will be retained with missingness indicators.

building_size and log_building_size will both be retained for model comparison.

is_land will be retained as a business-derived feature.

city_listing_frequency is considered leakage-sensitive.

Data Leakage Decision

city_listing_frequency was initially calculated using the complete sale dataset.

This is acceptable for exploratory analysis but is not considered leakage-safe for final modeling.

During Phase 4, the feature must be generated using only training data within the appropriate modeling pipeline or validation fold.

Final Feature Roles

Candidate numerical features:

building_size

log_building_size

rooms_count_numeric

construction_year_clean

property_age

city_listing_frequency

Categorical features:

city_slug

neighborhood_slug

cat3_slug

Binary features:

has_rooms_info

has_construction_year

is_land

Target:

price_value as raw target

log_price as modeling target

Artifacts

reports/feature_roles_final.csv

reports/model_readiness_summary.csv

Phase 3 — Final Decisions

The following decisions define the transition from data preparation to modeling:

The primary modeling task is residential real-estate sale price prediction.

The raw price target is highly skewed and will be modeled using log1p(price_value).

Missing target values are excluded from supervised training.

Missing feature values will be handled inside the modeling pipeline rather than through global preprocessing.

Business-dependent missingness will be preserved where informative.

Land listings are explicitly identified.

Extreme numerical values are not removed solely based on statistical thresholds.

Feature transformations must be leakage-safe during model validation.

City frequency features must be calculated using training data only.

Feature roles are documented before model development begins.

Phase 3 — Status

Completed.

The project is now ready to enter the modeling stage.

Phase 4 — Modeling

Objective

Develop reproducible regression models for residential sale price prediction while maintaining a temporal evaluation strategy and minimizing data leakage.

Phase 4 — Session 4.1

Objective

Build a baseline regression model and establish the first modeling benchmark.

Completed

Created 05_modeling.ipynb

Reconstructed the model-ready residential-sale dataset.

Defined temporal Train / Validation / Test splits.

Built leakage-aware preprocessing for the Ridge baseline.

Evaluated a median-price baseline.

Trained Ridge regression using the log-transformed target.

Temporal Split

Train: through September 2024 — 328,025 rows

Validation: October–November 2024 — 136,590 rows

Test: December 2024 onward — 68,646 rows

Baseline Results

Ridge validation:

MAE (log): approximately 1.063

RMSE (log): approximately 2.090

R² (log): approximately 0.057

Decision

Ridge is retained as the linear baseline for comparison with nonlinear models.

Phase 4 — Session 4.2

Objective

Evaluate CatBoost as a nonlinear model capable of handling heterogeneous numerical and categorical features.

Completed

Installed and validated CatBoost.

Trained an initial CatBoost model.

Increased the iteration budget and compared validation performance.

Recorded feature importance.

Results

The CatBoost model substantially improved over Ridge.

Best early CatBoost configuration tested:

Iterations: 1500

Learning rate: 0.05

Depth: 8

Early stopping: 150 iterations

Validation results:

MAE (log): approximately 0.852

RMSE (log): approximately 1.939

R² (log): approximately 0.189

Key Finding

City, building size, room count, neighborhood, land size, and listing category were among the more informative features.

Phase 4 — Session 4.3

Objective

Use feature ablation to simplify the model and remove features that did not improve validation performance.

Completed

Removed city_listing_frequency.

Removed user_type.

Compared validation performance with the reduced feature set.

Reviewed feature importance after ablation.

Results

Ablated CatBoost validation:

MAE (log): approximately 0.787

RMSE (log): approximately 1.933

R² (log): approximately 0.194

Decisions

city_listing_frequency removed from the final feature set.

user_type removed from the final feature set.

cat2_slug removed because it is constant within the selected residential-sell modeling scope.

Core geographic, property, and temporal features retained.

Phase 4 — Session 4.4

Objective

Perform limited model-depth tuning without expanding the project into extensive hyperparameter optimization.

Completed

Compared CatBoost depths 6, 8, and 10 using the reduced feature set.

Validation Results

Depth 6:

MAE (log): 0.7869

RMSE (log): 1.93245

R² (log): 0.19421

Depth 8:

MAE (log): 0.7875

RMSE (log): 1.93250

R² (log): 0.19417

Depth 10:

MAE (log): 0.7886

RMSE (log): 1.93410

R² (log): 0.19283

Decision

Depth 6 was selected for the final model because it produced the lowest validation RMSE among the tested configurations.

The differences between the tested depths are small, so this selection is treated as a limited tuning decision rather than an exhaustive optimization result.

Phase 4 — Session 4.5

Objective

Identify target-quality issues before final model evaluation and establish a conservative cleaning rule.

Completed

Investigated extreme prediction errors.

Identified repeated-digit placeholder-like prices.

Quantified their frequency across train, validation, and test periods.

Evaluated model performance with and without these observations.

Key Findings

A total of 8,712 model-ready listings contained clearly identifiable repeated-digit price patterns such as:

1

11

111

1,111

11,111

111,111

1,111,111

11,111,111

111,111,111

These represented approximately 1.63% of the model-ready data.

Decision

A conservative repeated-digit price cleaning rule was applied for the final clean-model evaluation.

No broad statistical price threshold was imposed because additional low-price observations may require more business context before being classified as invalid.

Phase 4 — Session 4.6

Objective

Train the final clean CatBoost model and evaluate it on the held-out test period.

Completed

Removed the identified repeated-digit placeholder-like target values.

Retrained the model using cleaned training and validation data.

Evaluated the final model on the cleaned test set.

Performed final error analysis.

Final Model

Model: CatBoostRegressor

Depth: 6

Learning rate: 0.05

Iterations: 1488

Loss function: RMSE

Random seed: 42

Training data: cleaned Train + Validation

Test data: cleaned Test

Final Features

Numerical:

building_size

log_building_size

rooms_count_numeric

construction_year_model

property_age

land_size

created_month_index

Categorical:

city_slug

neighborhood_slug

cat3_slug

Binary:

has_rooms_info

has_construction_year

is_land

Phase 5 — Model Evaluation

Objective

Evaluate the final model on previously unseen future-period listings.

Phase 5 — Session 5.1

Final Test Evaluation

The cleaned test set contains:

67,327 listings

Final test results:

Metric

Test

MAE (log)

0.5981

RMSE (log)

1.4471

R² (log)

0.2974

MAE (price)

53.55B

RMSE (price)

1.294T

The final model explains approximately 29.7% of the variance in the log-transformed target on the held-out cleaned test period.

Phase 6 — Model Interpretation & Analysis

Objective

Understand model behavior, feature contribution, error patterns, and limitations of the available data.

Phase 6 — Session 6.1

Feature Importance

The reduced CatBoost model identified the following features among the most informative:

city_slug

log_building_size

building_size

rooms_count_numeric

neighborhood_slug

land_size

cat3_slug

construction_year_model

property_age

created_month_index

This indicates that geographic location and property characteristics are important components of the learned price relationship.

Phase 6 — Session 6.2

Error Analysis

Completed:

Calculated row-level log residuals.

Calculated absolute log errors.

Calculated predicted prices.

Compared errors across property categories.

Compared errors across price ranges.

Investigated the largest prediction errors.

Key Findings

Apartment listings generally have smaller log-scale errors than house/villa and land listings.

Land and house/villa listings show greater error variability.

Extremely small target prices produce very large log-scale errors.

Some remaining low-price observations appear inconsistent with the corresponding property characteristics.

Decision

These observations are documented as data-quality limitations rather than being removed through an aggressive universal price threshold.

Phase 7 — Final Report & Project Finalization

Objective

Finalize the project documentation and prepare the repository for the final milestone.

Phase 7 — Session 7.1

Final Modeling Report

Completed:

Created reports/final_model_report.md

Documented dataset scope.

Documented target transformation.

Documented preprocessing and feature engineering.

Documented temporal splitting.

Documented baseline and CatBoost modeling.

Documented feature ablation and limited tuning.

Documented final test performance.

Documented error analysis and data-quality limitations.

Phase 7 — Session 7.2

README Finalization

Completed:

Updated README.md

Documented final project scope.

Documented modeling approach.

Documented final feature set.

Documented final test metrics.

Documented key findings and limitations.

Updated project status to completed.

Phase 7 — Session 7.3

Project Finalization

Final project status:

Phase 1 — Completed

Phase 2 — Completed

Phase 3 — Completed

Phase 4 — Completed

Phase 5 — Completed

Phase 6 — Completed

Phase 7 — Completed

The project now contains a complete end-to-end workflow from business understanding and exploratory analysis through data preparation, modeling, evaluation, error analysis, and final documentation.

Final Project Summary

The final modeling track focuses on residential-sell listings from the Divar Real Estate dataset.

The final CatBoost model uses the log-transformed price target and a combination of geographic, property, and temporal features.

On the held-out cleaned test set of 67,327 listings, the model achieved:

MAE (log): 0.5981

RMSE (log): 1.4471

R² (log): 0.2974

The project demonstrates that the available Divar listing features contain meaningful information about listing prices, while also highlighting substantial data-quality and market-heterogeneity limitations.

The model is therefore considered a reproducible analytical baseline rather than a production-ready valuation system.