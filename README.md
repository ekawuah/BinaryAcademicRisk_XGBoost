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

## Important methodological notes
1. Eligibility screening: The primary modelling population is 539 students. The 64 students with an already recorded Semester 1 failed course are excluded from the primary early-prediction analysis because their risk was identifiable at the proposed prediction point.

2. Outcome definition: The Year 1 outcome is At-Risk if CGPA_Y1 < 2.50 OR FAIL_COUNT_Y1 >= 1. These outcome components must never enter the predictor set.

3. Leakage prevention: SHAP feature selection, Optuna tuning, preprocessing and any threshold selection must occur within the training/inner-validation process. The outer test folds must remain untouched until evaluation.

4. Four experiments: These isolate the contribution of SHAP feature selection and hyperparameter optimisation. The fourth experiment is the proposed SP-XGBoost framework.

5. Performance evaluation: PR-AUC is the primary metric because the primary modelling population has an imbalanced outcome distribution (47 At-Risk and 492 Not At-Risk).

6. Validation scope: This is internal validation using nested cross-validation. It is not external validation across institutions.

Figure title: Figure X: Methodological flowchart for the development and internal evaluation of the SHAP- and Optuna-integrated XGBoost framework (SP-XGBoost).

## Methodology Flowchart

```mermaid
flowchart TD
    A["Institutional historical academic records"] --> B["Final technical data validation"]
    B --> C["Clean analytical dataset<br/>603 student records"]
    C --> D["Apply prediction-time eligibility criteria"]
    D --> E["Exclude 64 students with recorded<br/>Semester 1 failed courses"]
    E --> F["Primary modelling population<br/>539 nursing students"]
    F --> G["Verify binary AT_RISK outcome<br/>At-Risk: CGPA_Y1 < 2.50 OR FAIL_COUNT_Y1 >= 1<br/>Not At-Risk: otherwise"]
    G --> H["Exploratory data analysis<br/>Descriptive statistics, class distribution,<br/>predictor distributions and relationships"]
    H --> I["Define eligible Semester 1 predictors<br/>Exclude identifiers and outcome components"]
    I --> J["Data preprocessing<br/>Encoding and transformations within training folds"]
    J --> K["Nested stratified cross-validation"]
    K --> L["Outer training and test folds"]
    L --> M["Inner cross-validation within outer training data"]
    M --> N1["Experiment 1<br/>Baseline XGBoost"]
    M --> N2["Experiment 2<br/>SHAP-XGBoost"]
    M --> N3["Experiment 3<br/>Optuna-Optimised XGBoost"]
    M --> N4["Experiment 4<br/>SP-XGBoost<br/>SHAP selection + Optuna optimisation"]
    N1 --> O["Evaluate each fitted model<br/>on the same outer test folds"]
    N2 --> O
    N3 --> O
    N4 --> O
    O --> P["Out-of-fold performance evaluation<br/>PR-AUC, ROC-AUC, precision, recall,<br/>F1, specificity, balanced accuracy and Brier score"]
    P --> Q["SHAP explanations and<br/>feature-selection stability assessment"]
    Q --> R["GPA_S1 sensitivity analysis<br/>Repeat modelling pipeline without GPA_S1"]
    R --> S["Compare results and assess uncertainty"]
    S --> T["Final model selection and reporting"]
    T --> U["Save reproducible modelling pipeline,<br/>parameters, selected features and results"]
    U --> V["Conclusions and recommendations"]

Figure X: Planned methodological workflow for developing and internally evaluating the SP-XGBoost framework.

