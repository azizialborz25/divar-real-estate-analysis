Divar Real Estate Analysis

Project Overview

This project analyzes the Divar Real Estate dataset to understand the Iranian housing market and develop machine learning models for property price prediction.

Objectives

Understand the dataset

Perform exploratory data analysis

Engineer meaningful features

Build regression models

Evaluate model performance

Analyze model errors and data-quality limitations

Document the complete modeling workflow

Dataset

Source: Divar Real Estate Ads Dataset

Size: 1,000,000 advertisements

Features: 60

The dataset is not included in this repository due to its size.

Download it from the official Hugging Face repository:

https://huggingface.co/datasets/divarofficial/real_estate_ads

After downloading, place the CSV file in:

data/raw/real_estate_ads.csv

Project Structure

divar-real-estate-analysis/
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── docs/
│   └── data_dictionary/
│
├── models/
│
├── notebooks/
│
├── reports/
│   ├── final_model_report.md
│   └── ...
│
├── src/
│
├── .gitignore
├── LICENSE
├── PROJECT_LOG.md
├── README.md
└── requirements.txt

Data Scope

The original dataset contains multiple real-estate listing categories, including:

Residential sale
Residential rent
Commercial sale
Commercial rent
Temporary rent
Real-estate services

Therefore, the project does not treat the entire dataset as a single homogeneous modeling problem.

For the primary price prediction task, the modeling scope focuses on residential-sell listings.

Within the sale subset, the major property categories identified are:

Apartment sale

House/Villa sale

Land sale

This separation allows the project to preserve the information contained in other listing types while avoiding an inappropriate single-target modeling strategy.

Target Variable

The primary supervised learning target is:

price_value

For regression modeling, the target is transformed using:

log1p(price_value)

The transformed target is stored as:

log_price

This transformation is used because the raw price distribution is highly right-skewed and contains extreme values.

Feature Engineering

The final modeling workflow includes:

Persian and Arabic numeral normalization

Conversion of room-count categories to numeric values

Standardization of construction year

Creation of property age

Creation of room-information availability indicator

Creation of construction-year availability indicator

Log transformation of building size

Creation of a time index from listing date

Explicit identification of land listings

A train-only city listing frequency feature was investigated during modeling, but it was removed after feature ablation.

Missing values are not automatically treated as grounds for removing a feature or observation. Their treatment is determined according to the business meaning of each feature.

Data Quality

Initial dataset exploration identified:

1,000,000 rows

60 columns

No duplicate rows

No constant columns

Significant missing values in several features

Missingness patterns that are strongly dependent on listing category

During modeling and error analysis, additional target-quality issues were identified, including repeated-digit placeholder-like prices and extremely small price values that can be inconsistent with the corresponding property characteristics.

A conservative cleaning rule was applied to clearly identifiable repeated-digit placeholder prices before the final clean-model evaluation.

These findings are documented in the final modeling report.

Modeling Approach

The primary modeling task is residential real-estate sale price prediction.

A temporal train/validation/test split was used rather than a random split:

Training: listings up to September 2024

Validation: October–November 2024

Test: December 2024 onward

The final clean test set contains 67,327 listings.

Two main modeling approaches were evaluated:

Ridge Regression

Used as a simple linear baseline.

Validation R² on the log target:

Approximately 0.057.

CatBoost Regression

Used to model nonlinear relationships and handle categorical variables such as city and neighborhood.

Feature ablation and limited depth tuning were performed.

The final configuration uses:

CatBoostRegressor

Depth: 6

Learning rate: 0.05

Iterations: 1488

Loss function: RMSE

Random seed: 42

The final model was retrained on the cleaned training and validation data and evaluated on the held-out cleaned test set.

Final Model Features

Numerical Features

building_size

log_building_size

rooms_count_numeric

construction_year_model

property_age

land_size

created_month_index

Categorical Features

city_slug

neighborhood_slug

cat3_slug

Binary Features

has_rooms_info

has_construction_year

is_land

Target:

log_price = log1p(price_value)

Final Test Results

The final model was evaluated on 67,327 cleaned test listings.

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

The model explains approximately 29.7% of the variance in the log-transformed target on the held-out test period.

Key Findings

Raw listing prices are highly right-skewed.

Log transformation substantially improves the suitability of the target for regression.

CatBoost performs substantially better than the initial Ridge baseline.

City and neighborhood are important predictors.

Building size and room information are also important predictors.

Removing user_type and city_listing_frequency improved validation performance.

Limited depth tuning was sufficient to establish the final baseline.

Data-quality problems have a meaningful effect on price-scale evaluation metrics.

Model performance varies across apartment, house/villa, and land listings.

Limitations

The final model should be considered a baseline analytical model rather than a production-ready property valuation system.

Important limitations include:

Listing prices are not necessarily verified transaction prices.

The source data contains suspicious and extreme price values.

Property categories have different structural characteristics.

Several geographic fields contain substantial missingness.

The available features do not capture all factors affecting real-estate prices.

The model explains only part of the variation in the target.

Reports and Documentation

The main final modeling report is available at:

reports/final_model_report.md

Detailed project decisions and progress are documented in:

PROJECT_LOG.md

Project Status

Phase 1 — Business Understanding & Dataset Exploration

Completed

Phase 2 — Exploratory Data Analysis

Completed

Phase 3 — Data Cleaning & Feature Engineering

Completed

Phase 4 — Modeling

Completed

Phase 5 — Model Evaluation

Completed

Phase 6 — Model Interpretation & Analysis

Completed

Phase 7 — Final Report & Project Finalization

Completed

Project Progress

Phase 1 — Business Understanding & Dataset Exploration ✅
Phase 2 — Exploratory Data Analysis ✅
Phase 3 — Data Cleaning & Feature Engineering ✅
Phase 4 — Modeling ✅
Phase 5 — Model Evaluation ✅
Phase 6 — Model Interpretation & Analysis ✅
Phase 7 — Final Report & Project Finalization ✅