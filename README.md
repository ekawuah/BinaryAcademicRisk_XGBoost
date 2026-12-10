# Nursing Academic Risk Prediction Using Explainable SP-XGBoost

## Project Overview
This project focuses on developing and evaluating an explainable machine learning framework, **SP-XGBoost**, for binary academic risk classification among nursing students at a selected higher education institution in Ghana.

The framework integrates **SHAP-based feature selection** and **Optuna-based hyperparameter optimisation** to identify relevant academic predictors and improve model performance while maintaining interpretability.

## Research Design
The study uses a retrospective analytical design based exclusively on historical academic registry records. Semester 1 academic information is used to predict Year 1 academic risk.

Academic risk is defined as:
- **At-Risk (1):** Year 1 CGPA below 2.50 OR at least one failed course.
- **Not At-Risk (0):** Year 1 CGPA of 2.50 or above AND no failed courses.

## Research Objectives
1. Identify and prepare relevant historical academic-record variables for academic risk classification.
2. Develop the SP-XGBoost framework using SHAP-based feature selection and hyperparameter optimisation.
3. Evaluate its predictive performance, feature-selection stability and explainability against baseline XGBoost configurations.

## Model Development
Four experiments will be conducted:
1. Baseline XGBoost.
2. SHAP-based feature-selected XGBoost.
3. Hyperparameter-optimised XGBoost.
4. Proposed SP-XGBoost (SHAP feature selection + hyperparameter optimisation).

Model evaluation will use nested stratified cross-validation to minimise data leakage and provide a robust estimate of predictive performance.

## Evaluation and Explainability
Evaluation metrics will include PR-AUC, ROC-AUC, precision, recall, F1-score, specificity, balanced accuracy, accuracy and Brier score.

SHAP will be used to explain global feature importance and individual model predictions.

## Expected Contribution
The study aims to provide an interpretable and reproducible machine learning framework that can support early identification of nursing students who may be at risk of poor academic performance.

**Note:** This is an academic research project. Model findings will be interpreted as predictive associations, not causal relationships. External institutional validation is outside the current study scope.

## Methodology Flowchart

```mermaid
flowchart TD
 A["Institutional historical academic records"] --> B["Final technical data validation"]
 B --> C["Clean 603-record analytical dataset"]
 C --> D["Construct binary AT_RISK outcome"]
 D --> E["Exploratory data analysis"]
 E --> F["Define eligible Semester 1 predictors"]
 F --> G["Nested stratified cross-validation"]
 G --> H1["Baseline XGBoost"]
 G --> H2["SHAP-XGBoost"]
 G --> H3["Optuna-Optimised XGBoost"]
 G --> H4["SP-XGBoost: SHAP + Optuna"]
 H1 --> I["Out-of-fold model evaluation"]
 H2 --> I
 H3 --> I
 H4 --> I
 I --> J["Compare predictive performance"]
 J --> K["SHAP explanations and feature stability"]
 K --> L["GPA_S1 sensitivity analysis"]
 L --> M["Final model selection and reporting"]
 M --> N["Save reproducible final pipeline"]
