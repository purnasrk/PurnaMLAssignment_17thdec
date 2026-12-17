# Diabetes Risk Classification with Random Forest and XGBoost

This repository holds two Jupyter notebooks that clean a diabetes screening dataset of 776 patient records and then train, tune and compare a Random Forest and an XGBoost classifier, one notebook co-written with ChatGPT and one with Claude.

## What's in the repo

| File | Description |
|---|---|
| `25048761_chatgpt.ipynb` | ChatGPT-built classifier pipeline |
| `25048761_claude.ipynb` | Claude-built classifier pipeline |
| `MLNN_assignment_data_2026A.xlsx` | The dataset |
| `requirements.txt` | Python dependencies |

## What the code does

1. **Loads** the Excel file and renames the columns to short snake case names.
2. **Cleans** the data by parsing unit tags (mg/dL, kg/m2), comma decimals and quoted numerics, recoding sentinel codes (-999, "zero"), impossible zeros and out-of-range values as missing, mapping ten outcome-label variants to a binary target and removing 8 exact duplicate records, which leaves 768 unique rows.
3. **Explores** the data with plots of class balance, missing values, feature distributions overall and by class, the correlation matrix and observed versus imputed values.
4. **Trains** Random Forest and XGBoost inside a sklearn Pipeline (iterative imputer, then model), so imputation is fitted on training folds only, which prevents data leakage.
5. **Tunes** both models with RandomizedSearchCV (80 iterations, 5-fold stratified cross-validation) on the 75/25 training fold, then evaluates the tuned settings on both the 75/25 and 65/35 splits.
6. **Evaluates** with confusion matrices, ROC and precision-recall curves, a 15-seed split sensitivity study, learning curves, bootstrap 95% confidence intervals, threshold analysis, feature importance, permutation importance and an imputation sensitivity check.

## How to run

### Google Colab

Open either notebook in Colab, upload `MLNN_assignment_data_2026A.xlsx` to the session (or select it when the notebook asks for it), then choose Runtime > Run all. Takes about 13 to 16 minutes end to end on a standard CPU runtime.

### Local

```bash
pip install -r requirements.txt
jupyter notebook
```

Place `MLNN_assignment_data_2026A.xlsx` next to the notebooks and run either notebook from top to bottom.

## Reproducibility

Random seeds are fixed in both notebooks (seed 107, with seeds 0 to 14 for the repeated-split study) and every split is stratified on the outcome label. Running either notebook top to bottom reproduces the numbers reported in the accompanying write up; tree building in parallel can shift results in the third decimal place between library versions or CPU types.
