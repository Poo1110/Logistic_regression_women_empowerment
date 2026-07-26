# Women's Empowerment: Logistic Regression & Statistical Analysis

An exploratory analysis of survey data on women's empowerment, using logistic
regression to model perceived need for empowerment, and ANOVA / Tukey HSD to
test whether marital status relates to weekly hobby hours.

## Contents

- `logistic_regression_and_statistical_analysis.ipynb` — the full analysis:
  1. Data loading
  2. Exploratory data analysis
  3. Visualizations (age, employment, marital status distributions, etc.)
  4. Feature preparation (dummy encoding, train/test split)
  5. Baseline logistic regression + evaluation (accuracy, ROC AUC, confusion matrix)
  6. Class-imbalance handling — comparing different `class_weight` settings
  7. One-way ANOVA — hobby hours vs marital status
  8. Tukey HSD post-hoc test

## Dataset

This notebook expects a CSV with survey responses (columns like employment
status, education, marital status, and empowerment-related questions). The
raw dataset is **not included** in this repo (see `.gitignore`) since it may
contain personal survey responses.



## Setup

```bash
git clone https://github.com/Poo1110/<repo-name>.git
cd <repo-name>
python -m venv venv
source venv/bin/activate    
pip install -r requirements.txt
jupyter notebook
```

