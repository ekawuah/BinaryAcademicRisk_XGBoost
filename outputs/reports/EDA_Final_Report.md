# Exploratory Data Analysis Report

## 1. Study context

This report documents the exploratory data analysis conducted for the
study:

**An Explainable XGBoost Framework for Binary Academic Risk
Classification Among Nursing Students at a Ghanaian Higher Education
Institution: SHAP-Based Feature Selection and Hyperparameter Optimisation.**

The analysis uses historical academic registry records from one
higher education institution in Ghana.

The prediction point is after Semester 1 results are released.
The modelling target is Year 1 academic risk.

## 2. Dataset eligibility and modelling population

The original dataset contained 603 student records.

The prediction-time eligibility assessment identified 64 students
whose Semester 1 failures were already known when the prediction
would have been made. These records were excluded from the primary
modelling population.

The eligible modelling dataset contained 539 students.

The institution confirmed that the 47 eligible students subsequently
classified as At-Risk experienced their relevant failed-course
outcomes during Year 1 after Semester 1.

The binary outcome was defined as:

- At-Risk: Year 1 CGPA below 2.50 OR at least one failed course
  during Year 1.
- Not At-Risk: Year 1 CGPA of at least 2.50 AND no failed courses
  during Year 1.

The outcome components were not included as predictors.

## 3. Academic-risk distribution

Academic_Risk_Category  Frequency  Percentage
           Not At-Risk        492       91.28
               At-Risk         47        8.72

The eligible dataset contained 47 At-Risk students (8.72%) and
492 Not At-Risk students (91.28%).

This represents substantial class imbalance. Accuracy alone will
therefore be insufficient for evaluating the classification models.
Average Precision (PR-AUC) will be the primary predictive-performance
measure.

## 4. Academic-year distribution

### Counts

AT_RISK        At-Risk  Not At-Risk  All
ACADEMIC_YEAR                           
2023/2024           17          161  178
2024/2025           30          331  361
All                 47          492  539

### Row percentages

AT_RISK        At-Risk  Not At-Risk
ACADEMIC_YEAR                      
2023/2024         9.55        90.45
2024/2025         8.31        91.69

## 5. Categorical predictor distributions

      Variable                 Category  Frequency  Percentage
   ENTRY_ROUTE Diploma top-up Level 200        170       31.54
   ENTRY_ROUTE Diploma top-up Level 300        353       65.49
   ENTRY_ROUTE             Direct entry         16        2.97
   EXAM_AVG_S1                   50-64%         54       10.02
   EXAM_AVG_S1                   65-80%        280       51.95
   EXAM_AVG_S1                Above 80%        202       37.48
   EXAM_AVG_S1                Below 50%          3        0.56
   ATT_RATE_S1                   80-89%         91       16.88
   ATT_RATE_S1                  90-100%        213       39.52
   ATT_RATE_S1                   70-79%        161       29.87
   ATT_RATE_S1                   60-69%         74       13.73
     CA_AVG_S1                   65-80%        276       51.21
     CA_AVG_S1                Above 80%        226       41.93
     CA_AVG_S1                   50-64%         37        6.86
LATE_ASSIGN_S1                   25-49%        177       32.84
LATE_ASSIGN_S1                Below 25%        277       51.39
LATE_ASSIGN_S1                   50-74%         85       15.77
   CLIN_ATT_S1                   80-89%         93       17.25
   CLIN_ATT_S1                  90-100%        213       39.52
   CLIN_ATT_S1                   70-79%        162       30.06
   CLIN_ATT_S1                   60-69%         71       13.17

## 6. Categorical predictor associations with academic risk

      Variable  Chi_square  df          Test_used  P_value  Cramers_V  BH_adjusted_p  Significant_after_BH
   ENTRY_ROUTE   10.814804   2 Pearson chi-square 0.004483   0.141649       0.013450                  True
   EXAM_AVG_S1   26.128386   3        Monte Carlo 0.000600   0.220172       0.003600                  True
   ATT_RATE_S1    8.973473   3 Pearson chi-square 0.029646   0.129029       0.058257                 False
     CA_AVG_S1    4.706137   2 Pearson chi-square 0.095077   0.093441       0.095077                 False
LATE_ASSIGN_S1    6.496720   2 Pearson chi-square 0.038838   0.109787       0.058257                 False
   CLIN_ATT_S1    7.864976   3 Pearson chi-square 0.048886   0.120796       0.058664                 False

The Monte Carlo p-value for EXAM_AVG_S1 was 0.000600,
based on 100,000 simulations.

After Benjamini-Hochberg adjustment, EXAM_AVG_S1 and ENTRY_ROUTE
remained statistically significant at the 0.05 level.

These are unadjusted exploratory associations. They do not establish
independent predictive contribution or causality.

The small Direct entry subgroup and sparse examination category
require cautious interpretation.

## 7. Numerical predictor: Semester 1 GPA

### Descriptive statistics

Variable  count     mean      std  min   25%  50%  75%  max
  GPA_S1  539.0 2.847681 0.427171  1.5 2.535 2.87 3.17 3.95

### GPA by academic-risk group

    AT_RISK  count     mean      std  median  min  max
    At-Risk     47 2.438298 0.330989   2.430  1.6 3.33
Not At-Risk    492 2.886789 0.414853   2.905  1.5 3.95

Welch independent-samples t-test:

- t statistic: -8.662174
- Degrees of freedom: 60.714362
- p-value: 3.34017e-12

The mean GPA difference (At-Risk minus Not At-Risk) was -0.44849,
with a 95% confidence interval from -0.55203 to -0.34495.

Mann-Whitney U test:

- U statistic: 4544.0
- p-value: 5.99444e-12
- Rank-biserial correlation: -0.60699

The negative rank-biserial correlation indicates that the At-Risk
group generally had lower GPA ranks.

The Shapiro-Wilk tests did not show evidence against normality in
either GPA group. Levene's test indicated unequal variances
(p = 0.01150), supporting Welch's t-test.

The Mann-Whitney test provides a complementary comparison of
rank distributions, not automatically a test of medians.

## 8. Interpretation and modelling implications

The exploratory findings support retaining the candidate predictors
for subsequent model development. Statistical significance in
unadjusted comparisons was not used as the sole criterion for
feature inclusion.

GPA_S1 will be retained in the primary modelling analysis.
A sensitivity analysis excluding GPA_S1 will also be conducted.

ENTRY_ROUTE will be retained. ENTRY_QUALIFICATION and CREDIT_LOAD_S1
are provisionally excluded because they map one-to-one with
ENTRY_ROUTE in this dataset.

ATT_RATE_S1 and CLIN_ATT_S1 will remain separate predictors because
the institution confirmed that they represent distinct measures.

LATE_ASSIGN_S1 represents frequency of late assignment submission.
Higher category percentages indicate more frequent lateness.

## 9. Limitations

1. The study uses records from one institution; external
   institutional validation cannot be claimed.
2. Only 47 eligible students were classified as At-Risk.
3. Some categorical subgroups are small.
4. Exploratory associations do not demonstrate causality.
5. EDA does not establish final predictive importance.
6. GPA_S1 requires the planned sensitivity analysis.

## 10. Planned modelling approach

The next stage will implement nested stratified cross-validation.

Four experimental configurations are planned:

1. Baseline XGBoost using all eligible candidate predictors.
2. SHAP-based feature-selected XGBoost.
3. Optuna-optimised XGBoost using all eligible candidate predictors.
4. SP-XGBoost integrating SHAP-based feature selection and
   Optuna-based hyperparameter optimisation.

Feature selection and hyperparameter optimisation must occur
within training and inner-validation partitions, without using
outer-test data.

The complete modelling pipeline will also be repeated without
GPA_S1 for sensitivity analysis.

## 11. Conclusion

The EDA documented the composition, eligibility, outcome
distribution and exploratory predictor-outcome relationships
of the 539-student modelling dataset.

Class imbalance, the relatively small At-Risk subgroup and sparse
categorical groups will guide the evaluation metrics and
interpretation of subsequent model results.

Final conclusions about predictive performance and feature
importance must be based on the completed modelling experiments.

---

Report generated from Notebook 02 analysis.