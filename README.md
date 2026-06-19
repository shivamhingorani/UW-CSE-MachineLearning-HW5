# Assignment 5 — Education Data (Kaggle)

**Course:** CSE 416: Introduction to Machine Learning  
**Institution:** University of Washington  
**Language:** Python (Jupyter Notebook)

---

## Overview

Kaggle competition assignment: predict whether a student will complete ("certify") an edX online course based on their demographics and engagement data. Compares three classifiers and submits predictions from the best-performing model to a class Kaggle leaderboard.

### Dataset

`edx_train.csv` / `edx_test.csv` — student enrollment records from edX courses, including demographic fields and engagement metrics.

| Feature Group | Features |
|---|---|
| Engagement | `nevents`, `ndays_act`, `nplay_video`, `nchapters` |
| Academic | `grade` |
| Demographic | `LoE_DI` (level of education), `YoB` (year of birth), `gender` |
| Dropped | `userid_DI`, `start_time_DI`, `last_event_DI` (non-predictive) |

### Tasks

1. **Preprocessing** — impute missing values (mode for categorical, mean for numerical); cast `grade` to float; one-hot encode categorical features with `pd.get_dummies`.
2. **Train/validation split** — 80/20 split from training set (test labels unavailable on Kaggle).
3. **Model comparison** — train and evaluate three classifiers:
   - `DecisionTreeClassifier`: 100% train / 100% validation accuracy (suspect overfitting)
   - `RandomForestClassifier`: 100% train / 99.9% validation accuracy
   - `LogisticRegression`: ~99.5% train / ~99.6% validation accuracy
4. **Final submission** — `RandomForestClassifier` selected (best generalization); predictions saved to `submission.csv` and uploaded to Kaggle.

### Key Classes / Functions

| Component | Role |
|-----------|------|
| `DecisionTreeClassifier` | Baseline tree; default parameters led to near-perfect accuracy |
| `RandomForestClassifier` | Ensemble model; chosen for final Kaggle submission |
| `LogisticRegression` | Alternative linear model; slightly lower accuracy |
| `accuracy_score` | Evaluate predictions on the validation set |

---

## Repository Structure

```
(5) Education Data/
├── README.md       ← you are here
└── src/            ← private submodule (notebook + datasets)
```

> **Academic integrity:** Source code is kept private to protect UW CSE 416 course materials. Contact me directly for access.
