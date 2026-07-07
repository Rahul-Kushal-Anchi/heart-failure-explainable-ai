# Heart Failure Mortality Prediction with Explainable AI

> **Disclaimer:** This is an educational machine learning project using a publicly available UCI dataset. It is not a clinical diagnostic tool, has not been validated for hospital use, and should not be used for medical decision-making.

## Overview

This project builds classification models to predict mortality risk from clinical records of heart failure patients, then applies three interpretability frameworks to understand which features drive predictions. The goal is to demonstrate how explainable AI can surface medically meaningful patterns from standard clinical data.

## Why This Matters for Healthcare AI

Mortality prediction models are increasingly used in clinical research to stratify patient risk. However, black-box models create trust barriers with clinicians. This project shows how SHAP, LIME, and ELI5 can make model decisions transparent — a practical requirement for any AI system intended for healthcare settings.

## Dataset

| Property | Value |
|----------|-------|
| Source | [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Heart+failure+clinical+records) |
| Patients | 299 |
| Features | 12 clinical features |
| Target | `DEATH_EVENT` (0 = survived, 1 = died) |
| Class split | 203 survived (68%), 96 died (32%) |
| Missing values | None |

**Citation:** Chicco, D., Jurman, G. *BMC Med Inform Decis Mak* 20, 16 (2020).

## Methods

1. **Preprocessing:** 80/20 stratified split (random_state=42). StandardScaler for Logistic Regression only. No SMOTE or outlier removal.
2. **Model training:** Four classifiers tuned with GridSearchCV (5-fold CV, accuracy scoring):
   - Logistic Regression (C, penalty)
   - Decision Tree (max_depth, min_samples_split)
   - Random Forest (n_estimators, max_depth)
   - XGBoost (learning_rate, n_estimators, max_depth)
3. **Evaluation:** Accuracy, ROC-AUC, classification reports, confusion matrices
4. **Interpretability:**
   - **ELI5** — global feature weights for Logistic Regression and Decision Tree
   - **LIME** — local explanations for Random Forest and XGBoost
   - **SHAP** — TreeExplainer summary for XGBoost

## Model Comparison

| Model | Accuracy | ROC-AUC |
|-------|----------|---------|
| Logistic Regression | 0.8167 | 0.8524 |
| Decision Tree | 0.7833 | 0.7766 |
| **Random Forest** | **0.8167** | **0.9050** |
| XGBoost | 0.8167 | 0.8575 |

Random Forest achieved the highest ROC-AUC (0.9050). Three models tied on accuracy (0.8167).

## Explainability Summary

All three interpretability methods converged on the same top predictors:

| Feature | Why It Matters |
|---------|----------------|
| **time** | Follow-up period in days. Strongest predictor across all methods (SHAP importance: 1.7203, correlation: −0.5270). Note: may encode survival bias. |
| **serum_creatinine** | Kidney function marker. Elevated levels strongly associated with mortality (SHAP: 0.7526, correlation: +0.2943). |
| **ejection_fraction** | Heart pumping efficiency. Lower values indicate higher risk (SHAP: 0.5730, correlation: −0.2686). |

These findings are consistent with Chicco & Jurman (2020).

## Key Findings

- Random Forest provided the best discrimination (ROC-AUC = 0.9050) despite identical accuracy to Logistic Regression and XGBoost.
- The `time` feature dominates predictions and likely contains survival bias — patients who survived longer naturally accumulate more follow-up days. This should be carefully considered before any clinical application.
- ELI5, LIME, and SHAP independently identified the same three features as most important, increasing confidence in the findings.
- Logistic Regression performed competitively (AUC = 0.8524), suggesting that a simpler, more interpretable model may be sufficient for this dataset.

## Results Preview

### Model Comparison

![Model Comparison](results/figures/model_comparison_accuracy_auc.png)

### ROC Curves

![ROC Curves](results/figures/roc_curves.png)

### SHAP Summary

![SHAP Summary](results/figures/shap_summary.png)

## Limitations

- **Small dataset:** 299 patients from a single institution (Faisalabad, Pakistan).
- **Single test split:** Metrics based on n=60 test samples. No confidence intervals reported.
- **No external validation:** Not tested on data from other hospitals or populations.
- **Survival bias:** The `time` feature is highly predictive but may not be available at the point of clinical decision-making.
- **No clinical review:** Model outputs have not been reviewed by medical professionals.
- **Class imbalance:** 32% positive rate without resampling.

## How to Run Locally

```bash
git clone https://github.com/Rahul-Kushal-Anchi/heart-failure-explainable-ai.git
cd heart-failure-explainable-ai

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

jupyter notebook notebooks/heart_failure_explainable_ai.ipynb
```

## Project Structure

```
heart-failure-explainable-ai/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── heart_failure_clinical_records_dataset.csv
│   └── README.md
├── notebooks/
│   └── heart_failure_explainable_ai.ipynb
├── results/
│   ├── model_comparison.csv
│   └── figures/
│       ├── class_distribution.png
│       ├── correlation_heatmap.png
│       ├── confusion_matrices.png
│       ├── roc_curves.png
│       ├── model_comparison_accuracy_auc.png
│       └── shap_summary.png
└── docs/
    └── model_card.md
```

## Technologies

- Python 3.11+
- pandas, NumPy, Matplotlib, Seaborn
- scikit-learn (Logistic Regression, Decision Tree, Random Forest, GridSearchCV)
- XGBoost
- SHAP, LIME, ELI5
- Jupyter Notebook
