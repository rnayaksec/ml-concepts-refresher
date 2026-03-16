# ML Concepts Refresher

A self-contained, hands-on refresher course covering core machine learning concepts — from Python data fundamentals through regression and classification. Each notebook is standalone and progressively builds on the previous one.

> **Companion repo:** For MLOps, CI/CD pipelines, experiment tracking, and model deployment built on top of these concepts, see [mlops-obesity-classifier](https://github.com/rohitnayak/mlops-obesity-classifier).

---

## Prerequisites

- Python 3.9+
- Jupyter Lab or VS Code with Jupyter extension
- Install dependencies: `pip install -r requirements.txt`

---

## Course Structure

### Module 1 — Python & Data Fundamentals
*Estimated time: ~1 hour*

| # | Notebook | Key Concepts | Dataset |
|---|---|---|---|
| 1 | [01_python_data_structures](module-1-python-and-data/01_python_data_structures.ipynb) | Lists, dicts, Pandas Series & DataFrames, filtering | Custom (capitals) |

**What you'll learn:** The building blocks — Python data structures, creating and manipulating DataFrames, filtering rows with conditions. Essential groundwork before any ML.

---

### Module 2 — Regression
*Estimated time: ~4–5 hours*

| # | Notebook | Key Concepts | Dataset |
|---|---|---|---|
| 1 | [01_simple_linear_regression](module-2-regression/01_simple_linear_regression.ipynb) | OLS regression, EDA, scatter plots, model coefficients, R² | doggy-illness, bike-share, car prices |
| 2 | [02_complete_regression_pipeline](module-2-regression/02_complete_regression_pipeline.ipynb) | Train/val/test split, one-hot encoding, Ridge regularisation, RMSE, log transform | car prices |
| 3 | [03_feature_selection_climate](module-2-regression/03_feature_selection_climate.ipynb) | Correlation matrix, p-value feature selection, multicollinearity, temporal splits | climate change |
| 4 | [04_comparing_algorithms_cars](module-2-regression/04_comparing_algorithms_cars.ipynb) | sklearn pipeline, Linear vs Lasso vs Decision Tree vs Random Forest | car prices (Kaggle) |

**Learning arc:** Start with *why* a line fits data (notebook 1) → build the complete preprocessing-to-evaluation pipeline (notebook 2) → learn to diagnose and fix bad features using statistics (notebook 3) → compare algorithms as solutions to the problems diagnosed in notebook 3 (notebook 4).

---

### Module 3 — Classification
*Estimated time: ~4–5 hours*

| # | Notebook | Key Concepts | Dataset |
|---|---|---|---|
| 1 | [01_classification_intro_eda](module-3-classification/01_classification_intro_eda.ipynb) | Classification problem setup, EDA for classification, handling missing values | Spaceship Titanic (Kaggle) |
| 2 | [02_logistic_regression_e2e](module-3-classification/02_logistic_regression_e2e.ipynb) | Logistic regression, DictVectorizer, mutual information, feature importance, probability predictions | Employee attrition |
| 3 | [03_healthcare_stroke_prediction](module-3-classification/03_healthcare_stroke_prediction.ipynb) | Risk analysis, relative risk by group, logistic regression on medical data | Healthcare stroke data |
| 4 | [04_threshold_tuning_obesity](module-3-classification/04_threshold_tuning_obesity.ipynb) | Threshold analysis, accuracy vs precision/recall trade-off, complete classification pipeline | Obesity |

**Learning arc:** Start with *reading* a classification dataset without rushing to model it (notebook 1) → build the full end-to-end logistic regression workflow with feature engineering (notebook 2) → apply the same pattern to a healthcare domain with real-world risk framing (notebook 3) → go beyond accuracy by tuning the decision threshold (notebook 4).

---

## Shared Assets

| File | Purpose |
|---|---|
| `graphing.py` | Custom Plotly-based visualisation helpers used across notebooks |
| `datasets/` | All datasets used across all modules |

---

## Suggested Study Path

```
Module 1 (1h)          → Python & Data Basics
    ↓
Module 2, nb 1 (1h)    → What is regression? Fitting lines, EDA
    ↓
Module 2, nb 2 (1.5h)  → Building a real pipeline: split, encode, evaluate
    ↓
Module 2, nb 3 (1h)    → Feature selection: when features mislead you
    ↓
Module 2, nb 4 (1h)    → Multiple algorithms: how to pick and compare
    ↓
Module 3, nb 1 (1h)    → Classification: understanding the problem first
    ↓
Module 3, nb 2 (1.5h)  → Logistic regression end-to-end
    ↓
Module 3, nb 3 (1h)    → Domain application: healthcare risk
    ↓
Module 3, nb 4 (1h)    → Threshold tuning: accuracy isn't enough
    ↓
Next: mlops-obesity-classifier repo → CI/CD, Docker, MLflow, GitHub Actions
```

---

## Key Libraries

| Library | Used for |
|---|---|
| `pandas` | Data loading, cleaning, manipulation |
| `numpy` | Numerical operations |
| `matplotlib` / `seaborn` | Static plots |
| `plotly` | Interactive plots (via `graphing.py`) |
| `statsmodels` | OLS regression with statistical output |
| `scikit-learn` | ML models, preprocessing, train/test split, metrics |

---

## Running the Notebooks

```bash
# Clone the repo
git clone https://github.com/rohitnayak/ml-concepts-refresher.git
cd ml-concepts-refresher

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter lab
```

---

*These notebooks were developed as part of a personal ML learning journey and are intended as a study reference, not production code.*
