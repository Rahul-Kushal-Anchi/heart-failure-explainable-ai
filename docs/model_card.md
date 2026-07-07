# Model Card: Heart Failure Mortality Prediction

## Model Details

- **Task:** Binary classification — predict patient mortality from heart failure
- **Models:** Logistic Regression, Decision Tree, Random Forest, XGBoost
- **Hyperparameter tuning:** GridSearchCV with 5-fold cross-validation
- **Framework:** scikit-learn 1.9, XGBoost 3.3
- **Developed by:** Rahul Kushal Anchi (educational project)
- **Date:** 2025

## Intended Use

- Educational demonstration of ML classification and explainability on healthcare data
- Portfolio project illustrating model comparison, hyperparameter tuning, and interpretability (ELI5, LIME, SHAP)
- Reference for learning how to apply explainable AI to tabular clinical data

## Not Intended For

- Clinical diagnosis or treatment decisions
- Hospital deployment or patient-facing applications
- Regulatory submission or medical device classification
- Any use where model predictions inform real patient care

## Training Data

- **Dataset:** UCI Heart Failure Clinical Records (Chicco & Jurman, 2020)
- **Size:** 299 patients, 12 features, 1 binary target
- **Source institution:** Faisalabad Institute of Cardiology, Allied Hospital, Pakistan
- **Split:** 80% train (239), 20% test (60), stratified, random_state=42
- **Preprocessing:** StandardScaler on Logistic Regression inputs only; no SMOTE or outlier removal in this pipeline

## Features

age, anaemia, creatinine_phosphokinase, diabetes, ejection_fraction, high_blood_pressure, platelets, serum_creatinine, serum_sodium, sex, smoking, time

## Target

`DEATH_EVENT` — 0 (survived, n=203) or 1 (died, n=96)

## Evaluation Metrics

All metrics are from a single 80/20 stratified test split (n=60).

| Model | Accuracy | ROC-AUC |
|-------|----------|---------|
| Logistic Regression | 0.8167 | 0.8524 |
| Decision Tree | 0.7833 | 0.7766 |
| Random Forest | 0.8167 | 0.9050 |
| XGBoost | 0.8167 | 0.8575 |

## Key Predictors

Across ELI5, LIME, SHAP, and correlation analysis, the top three predictors are:

1. **time** (follow-up period) — strongest predictor across all methods
2. **serum_creatinine** — elevated levels associated with higher mortality
3. **ejection_fraction** — lower values associated with higher mortality

## Limitations

- **Small sample size:** 299 patients from a single institution. Not representative of global populations.
- **Single test split:** Metrics based on n=60. Confidence intervals are wide and not reported.
- **No external validation:** Not tested on data from other hospitals or time periods.
- **Survival bias in `time`:** The follow-up period feature is highly predictive but may not be available at the point of clinical decision-making.
- **Class imbalance:** 32% positive rate. No resampling applied.
- **Limited features:** Only 12 clinical variables. No imaging, medication, or longitudinal data.

## Ethical Considerations

- This model has not been reviewed by clinicians or evaluated for fairness across demographic subgroups.
- The `sex` feature is binary (0/1) and does not capture the full spectrum of sex and gender.
- Model performance may differ across age groups, ethnicities, and healthcare systems not represented in the training data.
- Deploying mortality prediction models without proper clinical oversight could cause harm through false positives (unnecessary interventions) or false negatives (missed high-risk patients).

## Disclaimer

This is an educational machine learning project. It has not been clinically validated and must not be used for medical decision-making.
