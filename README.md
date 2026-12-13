# SWYNEX-Model-Improvement

## Overview
Task 3 of my Machine Learning Internship at SWYNEX Technologies. The objective was to improve and validate a baseline Random Forest classification model using the Titanic dataset.

## Techniques Applied
1. **Feature Engineering:** Created `family_size` (`sibsp + parch + 1`) and `is_alone` to capture passenger group dynamics.
2. **Hyperparameter Tuning:** Used `GridSearchCV` to optimize parameters, finding the best configuration: `max_depth=7`, `min_samples_split=5`, `n_estimators=100`.
3. **Validation:** Applied 5-Fold Cross-Validation to verify that the improved model generalizes reliably across unseen data splits.

## Results Comparison

| Metric | Baseline Model | Improved Model |
| :--- | :--- | :--- |
| **Test Accuracy** | 77.62% (0.7762) | **79.72% (0.7972)** |
| **5-Fold CV Score** | — | **81.75% (0.8175)** |

## Key Findings
Combining domain-specific feature engineering with systematic hyperparameter tuning increased test accuracy by **+2.10%** and achieved an **81.75%** cross-validation score without overfitting.
