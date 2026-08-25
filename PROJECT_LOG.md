
# Project Log

---

# Phase 1 — Business Understanding & Dataset Exploration

## Objective

Prepare the project environment, understand the dataset structure, and establish the project foundation before exploratory analysis.

---

## Sessions Completed

### Session 1.1

Business understanding

Completed:

- Defined project objective.
- Defined target variable.
- Defined evaluation metrics.

---

### Session 1.2

Project setup

Completed:

- Created project structure.
- Created virtual environment.
- Installed project dependencies.
- Initialized notebook structure.

---

### Session 1.3

Dataset loading

Completed:

- Loaded dataset successfully.
- Verified dataset dimensions.
- Checked duplicate rows.
- Measured memory usage.

Results:

- Rows: 1,000,000
- Columns: 60
- Memory Usage: 1467.84 MB
- Duplicate Rows: 0

---

### Session 1.4

Dataset profiling

Completed:

- Generated dataset metadata.
- Calculated missing values.
- Calculated unique values.
- Identified preliminary feature roles.

Artifacts:

- reports/dataset_metadata.csv

---

### Session 1.5

Feature classification

Completed:

- Created feature dictionary.
- Classified initial business types.
- Classified initial ML roles.

Artifacts:

- docs/data_dictionary/feature_dictionary.csv

---

## Decisions

- Python 3.11
- Virtual Environment (.venv)
- Project structure based on Cookiecutter Data Science principles.
- All outputs stored under reports/.
- Documentation maintained throughout the project.

---

# Phase 2 — Exploratory Data Analysis

## Phase 2 — Session 2.1

### Objective

Assess the overall quality of the dataset before any preprocessing.

### Completed

- Created `02_exploratory_data_analysis.ipynb`
- Evaluated duplicate rows
- Evaluated duplicate columns
- Checked data types
- Identified constant columns
- Generated `data_quality_report.csv`

### Findings

- No duplicate rows
- No constant columns
- Mixed data types (`str`, `object`, `float64`)
- Missing values concentrated in several columns

### Decision

No preprocessing applied.

Data remains identical to the raw dataset.

---

## Phase 2 — Session 2.2

### Objective

Analyze missing values and determine whether they are random or business-driven.

### Completed

- Generated missing value summary.
- Categorized features by missing percentage.
- Investigated price-related attributes across listing categories.
- Compared missingness across business categories.

### Key Findings

- More than two-thirds of the features contain over 50% missing values.
- Missing values are not randomly distributed.
- `price_value`, `rent_value`, and `credit_value` exhibit business-driven missing patterns.
- Different listing categories represent different business processes.

### Decisions

- No features will be removed based solely on missing percentage.
- Missing mechanisms will be considered during preprocessing.
- The dataset will not be treated as a single homogeneous real-estate problem.

---

## Phase 2 — Session 2.3

### Objective

Analyze the distribution of residential sale prices.

### Completed

- Created residential sale subset.
- Examined descriptive statistics.
- Compared mean and median.
- Visualized distribution using histogram and boxplot.
- Applied logarithmic transformation.
- Investigated extreme price values.

### Key Findings

- Residential sale subset contains approximately 535k listings.
- Raw prices are extremely right-skewed (Skewness ≈ 112.7).
- Mean price is substantially higher than median due to extreme high-value properties.
- Extreme values exist in both property price and building size.
- Some very large building sizes belong to land listings and should not automatically be treated as erroneous.
- `price_value == 0` was identified as an invalid target value for price modeling.

### Decisions

- Future regression models will use `log1p(price_value)` as the target transformation.
- Outliers will not be removed automatically.
- Extreme observations will be evaluated according to their business context.
- Land listings must be distinguished from residential buildings during preprocessing and modeling.

---

## Phase 2 — Session 2.4

### Objective

Investigate the structural characteristics of sale listings and identify important predictors.

### Completed

- Examined `cat3_slug` distribution.
- Analyzed city-level listing counts and median prices.
- Investigated building size.
- Investigated room-count information.
- Investigated construction-year information.
- Examined correlations between numerical variables and log-transformed price.

### Key Findings

Major sale categories:

- `apartment-sell`: 303,380
- `house-villa-sell`: 121,748
- `plot-old`: 109,836

Top cities by listing volume include:

- Tehran
- Mashhad
- Karaj
- Isfahan
- Shiraz
- Tabriz

The relationship between building size and log price is positive but moderate:

- Spearman correlation ≈ 0.205

### Decisions

- Building size will be retained as an important numerical feature.
- Room count and construction year will be standardized before modeling.
- City and neighborhood information will be retained as categorical information.
- Listing category will remain an important modeling variable.
- Land listings will be explicitly identified.

---

# Phase 3 — Data Cleaning & Feature Engineering

## Objective

Prepare the sale listings for reproducible machine learning while preserving business-driven information contained in the original dataset.

---

## Phase 3 — Session 3.1

### Objective

Standardize non-numeric features that represent numerical concepts.

### Completed

- Converted Persian room-count categories to numeric values.
- Identified construction year as a non-standard numerical feature.
- Created standardized feature representations.
- Recorded feature standardization status.

### Key Findings

`rooms_count` contained categorical Persian values such as:

- یک
- دو
- سه
- چهار
- پنج یا بیشتر
- بدون اتاق

These were mapped to numerical representations.

### Decisions

- `rooms_count_numeric` will be used as the numerical representation of room count.
- `construction_year` requires additional business-aware handling because of values such as `قبل از ۱۳۷۰`.

### Artifacts

- Feature standardization outputs
- Updated analysis notebook

---

## Phase 3 — Session 3.2

### Objective

Analyze missing values in the sale subset and determine appropriate treatment strategies.

### Completed

- Generated feature-level missingness report.
- Compared missingness patterns between room count and construction year.
- Investigated missingness across property categories.
- Examined the relationship between missing room information and land listings.

### Key Findings

- Missing room information and missing construction year are almost perfectly aligned.
- Approximately 20.6% of sale listings lack room information.
- Approximately 20.6% lack construction-year information.
- Nearly all land listings have missing room information.
- Missingness is therefore strongly business-dependent.

### Decisions

- Missing room count will not be blindly imputed.
- Missing construction year will not be blindly imputed.
- Missingness indicators will be created.
- `neighborhood_slug` missingness will be preserved because missingness may itself contain information.
- Building size and city missingness are negligible and will not justify row removal.

---

## Phase 3 — Session 3.3

### Objective

Identify and correct invalid or extreme values according to business rules.

### Completed

- Investigated price distribution and extreme percentiles.
- Investigated building-size distribution.
- Investigated large building-size observations.
- Identified zero-valued prices.
- Created business-rule-based cleaning logic.

### Key Findings

- `price_value == 0` occurs in 1,703 records before conversion to missing values.
- Large building sizes are strongly associated with land listings.
- Extreme building sizes cannot be classified as errors solely from their magnitude.
- Some high-value prices may represent legitimate properties.

### Decisions

- Zero price is treated as missing for price modeling.
- Extreme values are not removed solely because they are statistically unusual.
- Land status is explicitly represented using `is_land`.
- Business context takes precedence over purely statistical outlier removal.

### Cleaning Rules

- BR-001: Invalid zero price handling
- BR-002: Land identification
- BR-003: Validation of non-land records with missing room information

### Cleaning Summary

- BR-001: Applied
- BR-002: Validated
- BR-003: Validated

---

## Phase 3 — Session 3.4

### Objective

Create meaningful model-ready features from standardized data.

### Completed

- Created `construction_year_clean`.
- Created `property_age`.
- Created `has_rooms_info`.
- Created `has_construction_year`.
- Created `log_building_size`.
- Created `city_listing_frequency`.

### Key Findings

`property_age` statistics:

- Count: 425,119
- Median: 8 years
- Mean: approximately 9.46 years
- Maximum: 35 years

The availability indicators cover the complete sale dataset:

- `has_rooms_info`: 558,708 non-null values
- `has_construction_year`: 558,708 non-null values

### Decisions

- Availability indicators will be retained.
- Both raw and logarithmic representations of building size will be retained for model comparison.
- City listing frequency will be treated as a leakage-sensitive feature.

### Artifacts

- Feature engineering outputs
- Updated exploratory notebook

---

## Phase 3 — Session 3.5

### Objective

Finalize the feature set and prepare the dataset for machine learning.

### Completed

- Validated engineered features.
- Defined candidate model features.
- Created the modeling target.
- Evaluated target transformation.
- Created a model-ready subset containing valid targets.
- Reviewed feature missingness.
- Reviewed potential data leakage.
- Defined final feature roles.

### Target

Raw target:

`price_value`

Model target:

`log_price = log1p(price_value)`

### Target Transformation Results

Raw price skewness:

- Approximately 112.73

Log-transformed target skewness:

- Approximately -4.40

The logarithmic transformation substantially reduces the extreme right-skewness of the original price distribution.

### Modeling Dataset

- Sale subset before target filtering: 558,708 rows
- Rows with valid modeling target: 533,261
- Rows removed because of missing target: 25,447

No feature-based row deletion was performed at this stage.

### Feature Missingness

Important missingness levels in the modeling dataset:

- `neighborhood_slug`: approximately 58.61%
- `rooms_count_numeric`: approximately 20.60%
- `property_age`: approximately 20.60%
- `construction_year_clean`: approximately 20.60%
- `building_size`: approximately 0.004%
- `log_building_size`: approximately 0.004%
- `city_listing_frequency`: approximately 0.0002%
- `city_slug`: approximately 0.0002%

### Decisions

- Missing target values are excluded from model training.
- Missing feature values are not removed at this stage.
- Feature imputation will be handled inside the modeling pipeline.
- `neighborhood_slug` will be retained despite high missingness.
- `rooms_count_numeric` and `construction_year_clean` will be retained with missingness indicators.
- `building_size` and `log_building_size` will both be retained for model comparison.
- `is_land` will be retained as a business-derived feature.
- `city_listing_frequency` is considered leakage-sensitive.

### Data Leakage Decision

`city_listing_frequency` was initially calculated using the complete sale dataset.

This is acceptable for exploratory analysis but is not considered leakage-safe for final modeling.

During Phase 4, the feature must be generated using only training data within the appropriate modeling pipeline or validation fold.

### Final Feature Roles

Candidate numerical features:

- `building_size`
- `log_building_size`
- `rooms_count_numeric`
- `construction_year_clean`
- `property_age`
- `city_listing_frequency`

Categorical features:

- `city_slug`
- `neighborhood_slug`
- `cat3_slug`

Binary features:

- `has_rooms_info`
- `has_construction_year`
- `is_land`

Target:

- `price_value` as raw target
- `log_price` as modeling target

### Artifacts

- `reports/feature_roles_final.csv`
- `reports/model_readiness_summary.csv`

---

# Phase 3 — Final Decisions

The following decisions define the transition from data preparation to modeling:

1. The primary modeling task is residential real-estate sale price prediction.
2. The raw price target is highly skewed and will be modeled using `log1p(price_value)`.
3. Missing target values are excluded from supervised training.
4. Missing feature values will be handled inside the modeling pipeline rather than through global preprocessing.
5. Business-dependent missingness will be preserved where informative.
6. Land listings are explicitly identified.
7. Extreme numerical values are not removed solely based on statistical thresholds.
8. Feature transformations must be leakage-safe during model validation.
9. City frequency features must be calculated using training data only.
10. Feature roles are documented before model development begins.

---

# Phase 3 — Status

Completed.

The project is now ready to enter the modeling stage.

---

# Phase 4 — Modeling

Status: Not started.

Objective:

Develop reproducible baseline and advanced regression models for real-estate sale price prediction while maintaining a leakage-safe preprocessing and validation pipeline.