# Divar Real Estate Analysis

## Project Overview

This project analyzes the Divar Real Estate dataset to understand the Iranian housing market and develop machine learning models for property price prediction.

---

## Objectives

- Understand the dataset
- Perform exploratory data analysis
- Engineer meaningful features
- Build regression models
- Interpret model predictions

---

## Dataset

- Source: Divar Real Estate Ads Dataset
- Size: 1,000,000 advertisements
- Features: 60

The dataset is not included in this repository due to its size.

Download it from the official Hugging Face repository:

https://huggingface.co/datasets/divarofficial/real_estate_ads

After downloading, place the CSV file in:

data/raw/real_estate_ads.csv

---

## Project Structure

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
│
├── src/
│
├── .gitignore
├── LICENSE
├── PROJECT_LOG.md
├── README.md
└── requirements.txt

---

## Data Scope

The original dataset contains multiple real-estate listing categories, including:

Residential sale
Residential rent
Commercial sale
Commercial rent
Temporary rent
Real-estate services

Therefore, the project does not treat the entire dataset as a single homogeneous modeling problem.

For the primary price prediction task, the current modeling scope focuses on real-estate sale listings.

Within the sale subset, the major property categories identified so far are:

Apartment sale
House/Villa sale
Land sale

This separation allows the project to preserve the information contained in other listing types while avoiding an inappropriate single-target modeling strategy.

---

## Target Variable

The primary supervised learning target is:

price_value

For regression modeling, the target will be transformed using:

log1p(price_value)

The transformed target is stored as:

log_price

This transformation is used because the raw price distribution is highly right-skewed and contains extreme values.

---

## Feature Engineering

The current feature engineering process includes:

Persian numeral normalization
Conversion of room-count categories to numeric values
Standardization of construction year
Creation of property age
Creation of room-information availability indicator
Creation of construction-year availability indicator
Log transformation of building size
City-level listing frequency

Missing values are not automatically treated as grounds for removing a feature or observation. Their treatment is determined according to the business meaning of each feature.

---

## Data Quality

Initial dataset exploration identified:

1,000,000 rows
60 columns
No duplicate rows
No constant columns
Significant missing values in several features
Missingness patterns that are strongly dependent on listing category

This confirmed that missing values should be interpreted as part of the business structure of the dataset rather than being treated uniformly as random missingness.

---

## Modeling Considerations

The modeling pipeline will be designed to avoid data leakage.

In particular, features derived from dataset-level statistics, such as city listing frequency, must be calculated using only the appropriate training data during model development.

Preprocessing and feature transformations will ultimately be integrated into a reproducible modeling pipeline.

---

## Project Status

Phase 1 — Business Understanding & Dataset Exploration

Completed

Phase 2 — Exploratory Data Analysis

Completed

Phase 3 — Data Cleaning & Feature Engineering

Completed

Phase 4 — Modeling

Next

Phase 5 — Model Evaluation
Phase 6 — Model Interpretation & Analysis
Phase 7 — Final Report & Project Finalization

## Project Progress

Phase 1 — Business Understanding & Dataset Exploration ✅
Phase 2 — Exploratory Data Analysis ✅
Phase 3 — Data Cleaning & Feature Engineering ✅
Phase 4 — Modeling ⏳
Phase 5 — Model Evaluation
Phase 6 — Model Interpretation & Analysis
Phase 7 — Final Report & Project Finalization