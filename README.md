# Titanic Survival Prediction — Logistic Regression

## Overview
Predicts whether a Titanic passenger survived, using Logistic Regression on Pclass,
Sex, Age, SibSp, Parch, Fare, and Embarked.

## Files
- `Titanic_Logistic_Regression.ipynb` — full notebook: data understanding, EDA,
  preprocessing, model training, evaluation, and hyperparameter tuning.
- `Titanic_Report.docx` — written report (Introduction through Conclusion), built
  directly from the notebook's actual outputs.
- `images/` — charts pulled from the notebook, used in the report.
- `titanic.csv` — dataset used (891 rows, 12 columns).

## How to run
1. Open `Titanic_Logistic_Regression.ipynb` in Google Colab or Jupyter.
2. Make sure `titanic.csv` is in the same folder / uploaded to the Colab session.
3. Run all cells top to bottom.

## Results (test set, 179 rows)
| Metric | Baseline | Tuned (GridSearchCV) |
|---|---|---|
| Accuracy | 0.8101 | 0.7989 |
| Precision | 0.7857 | 0.7969 |
| Recall | 0.7432 | 0.6892 |
| F1 Score | 0.7639 | 0.7391 |

Best tuned hyperparameter: `C = 0.01` (CV accuracy ~ 0.798).

## Key findings
- `Sex` and `Pclass` are the strongest predictors of survival (coefficients -1.284
  and -0.796).
- Female passengers and 1st-class passengers had substantially higher survival rates.
- Tuning didn't improve on the baseline model here -- the default regularization
  strength was already close to a good fit for this dataset.

## Note on originality
This report was drafted with AI assistance, built directly from your notebook's own
code, comments, and outputs. Read through it, make sure every claim matches your own
understanding of the model, and rewrite sections in your own words before submitting.
