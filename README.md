# r_logistics_regression_project
# R Logistic Regression Project — Heart Attack Prediction

Hi! This project focuses on logistic regression — one of the 
most common models in healthcare and data science for predicting 
binary outcomes. Using a self made heart attack dataset, we 
predict whether a patient is a repeat heart attack patient 
based on cholesterol levels, blood pressure and gender.
Please leave feedback — it would be much appreciated, thank you!

## What This Project Covers
- Base R — glm() with family = binomial for logistic regression
- caret — confusionMatrix() for model evaluation
- ROCR — prediction(), performance(), ROC and AUC curves
- dplyr — mutate(), slice_sample(), filter(), if_else()
- naniar — miss_var_summary() for missing value assessment
- janitor — remove_empty() for empty column removal

## Logistic Regression vs Linear Regression

| Linear Regression | Logistic Regression |
|---|---|
| Predicts a continuous number | Predicts probability of binary outcome |
| outcome = numeric | outcome = 0/1 Yes/No |
| lm() in R | glm(family = binomial) in R |
| Coefficient = unit change | Coefficient = log odds change |

## Three Model Progression

**Model A — Single Predictor:**
`previous_attack ~ cholesterol_levels`
Each unit increase in cholesterol increases repeat attack 
odds by 7.7%

**Model B — Two Predictors:**
`previous_attack ~ cholesterol_levels + bp_rate`
Each unit increase in cholesterol increases odds by 7.5%
Each unit increase in bp_rate increases odds by 27.09%
Both holding the other constant

**Model C — Full Model:**
`previous_attack ~ cholesterol_levels + bp_rate + gender`
Cholesterol — 7.5% increase per unit
BP rate — 28.6% increase per unit
Male patients — 51% lower odds than Female patients

## Log Odds to Odds Conversion

```r
# For positive coefficients
exp(coefficient)
100 * (exp(coefficient) - 1)  # percentage change in odds

# For negative coefficients  
1/exp(coefficient)             # inverse for interpretation
100 * (exp(coefficient) - 1)  # percentage change in odds
```

## Machine Learning — Train/Test Split

70/30 split using slice_sample() and filter(!patID)

**Training Results (210 patients):**
- Accuracy — 90%
- Sensitivity (True Positive Rate) — 89.62%
- Specificity (True Negative Rate) — 90.38%
- Precision — 90.48%
- Kappa — 0.80 — excellent vs random chance

**Test Results (90 patients):**
- Accuracy — 94.44%
- Sensitivity — 90.48%
- Specificity — 97.92%
- Precision — 97.44%
- Kappa — 0.88 — excellent vs random chance
- Test accuracy superior to training — model generalizes well

## Confusion Matrix Interpretation

| Prediction/Reference | Meaning |
|---|---|
| 0/0 True Negative | Correctly predicted no repeat attack |
| 1/1 True Positive | Correctly predicted repeat attack |
| 0/1 False Negative | Missed a repeat attack patient |
| 1/0 False Positive | Falsely flagged a non-repeat patient |

## ROC and AUC

- ROC curve achieved near perfect True Positive Rate
- AUC value close to 1.0 — excellent model discrimination
- Performance object cutoff optimization applied to balance
  Sensitivity and Specificity
- McNemar p-value indicates evenly balanced misclassifications —
  no significant bias toward false positive or false negative

## Dataset
Self made heart attack dataset built in Excel — 300 observations
across variables including patient_id, previous_attack, 
attack_number, cholesterol_levels, bp_rate, gender,
family_history and on_medication

## Notes
README written with AI assistance. All R code written organically.