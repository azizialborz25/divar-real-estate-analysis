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

Results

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

Artifacts

- reports/dataset_metadata.csv

---

### Session 1.5
Feature classification

Completed:
- Created feature dictionary.
- Classified initial business types.
- Classified initial ML roles.

Artifacts

- docs/data_dictionary/feature_dictionary.csv

---

## Decisions

- Python 3.11
- Virtual Environment (.venv)
- Project structure based on Cookiecutter Data Science principles.
- All outputs stored under reports/.
- Documentation maintained throughout the project.

---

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

## Phase 2 — Session 2.2

### Objective

Analyze missing values and determine whether they are random or business-driven.

### Completed

- Generated missing value summary.
- Categorized features by missing percentage.
- Investigated price-related attributes across listing categories.

### Key Findings

- More than two-thirds of the features contain over 50% missing values.
- Missing values are not randomly distributed.
- `price_value`, `rent_value`, and `credit_value` exhibit business-driven missing patterns.

### Decisions

- No features will be removed based solely on missing percentage.
- Missing mechanisms will be considered during preprocessing.

## Phase 2 — Session 2.3

### Objective

Analyze the distribution of residential sale prices.

### Completed

- Created residential sale subset.
- Examined descriptive statistics.
- Compared mean and median.
- Visualized distribution using histogram and boxplot.
- Applied logarithmic transformation.

### Key Findings

- Residential sale dataset contains approximately 535k listings.
- Raw prices are extremely right-skewed (Skewness ≈ 112.7).
- Mean price is substantially higher than median due to extreme high-value properties.
- Log transformation produces a much more balanced distribution.

### Decisions

- Future regression models will use `log(price_value)` as the target variable.
- Outliers will not be removed before investigating whether they are legitimate high-value properties.