# Cervical Cancer Risk Prediction from Screening Data

Predict biopsy outcome (positive or negative for cervical cancer) from 835 screening records with 35 clinical, behavioural and STD features, under severe class imbalance — only 54 patients (6.47%) are biopsy-positive.

## Results

| Model | Train accuracy | CV accuracy (5-fold) | Test accuracy | Precision (positive) | Recall (positive) | F1 (positive) | ROC-AUC |
|---|---|---|---|---|---|---|---|
| Random Forest | 1.0000 | 0.9491 | **0.9581** | 0.8333 | 0.4545 | 0.5882 | 0.9607 |
| Logistic Regression | 0.9536 | 0.9430 | 0.9641 | 0.6923 | 0.8182 | 0.7500 | 0.9423 |
| XGBoost | 0.9895 | 0.9476 | 0.9701 | 0.7143 | 0.9091 | 0.8000 | 0.9213 |
| HistGradientBoosting | 1.0000 | 0.9506 | 0.9701 | 0.8750 | 0.6364 | 0.7368 | 0.9190 |

- Test set: **167 held-out patients** (11 positive), 160/167 correct for Random Forest.
- Majority-class baseline: **0.9353** — accuracy alone flatters the model; the honest measures are recall on positives (0.4545) and ROC-AUC (0.9607).
- Quality gate: Random Forest's train–test gap is 0.0419 (it memorises the training set — disclosed in `REPORT.md`); CV and test agree within 0.027.
- Final live demo in the notebook: **3/3 CORRECT** on three randomly sampled held-out test rows (all biopsy-negative, as expected at 93.53% negative prevalence).

Numbers above are the published Kaggle Version 1 run (5 December 2026); the local verification run scored Random Forest 0.9760 on the same code and data, because the forest's stochastic path differs slightly between environments. Where the two runs differ, this README uses the published run's numbers.

## The honest reading — read this before quoting the 0.9581

The 0.9581 sits only 0.0228 above predicting "negative" for everyone. The test set has just 11 positives, so one patient is 9.09% of recall: Random Forest finds 5 of 11 and misses 6, while wrongly flagging 1 healthy patient. XGBoost finds the most positives (10 of 11, recall 0.9091) at lower precision. And the three strongest features — Schiller, Hinselmann and Citology — are themselves screening-test results, so the model is best read as combining screening signals rather than predicting from risk factors alone. Full discussion in `REPORT.md`.

## Data

835 cervical-cancer screening records, 35 predictor columns: age, sexual history, pregnancies, smoking, hormonal contraceptives, IUD use, STD history and diagnosis, and four screening/diagnostic test results (Hinselmann, Schiller, Citology, Dx). Target `Biopsy`: 54 positive (6.47%), 781 negative (93.53%). Missing values: 3,485 across 26 columns (the two STDs time-since-diagnosis columns are missing for 764 of 835 patients); 0 exact duplicate rows. Shipped as the local file `cervical-cancer_csv.csv`.

Positive rates differ sharply across the screening tests (Schiller positive 0.644 vs 0.009; Hinselmann positive 0.714 vs 0.036; Citology positive 0.395 vs 0.047), while behavioural risk factors barely move the rate. Schiller is the single most important feature (Random Forest importance 0.3594 in the published run), followed by Hinselmann and Citology.

![Distributions of Age, number of sexual partners, age at first intercourse and number of pregnancies](figures/feature-distributions.png)

![Correlation heatmap of numeric features](figures/correlation-heatmap.png)

![Confusion matrix, Random Forest, test set](figures/confusion-matrix.png)

![ROC curves on the held-out test set](figures/roc-curves.png)

![Precision-recall curves on the held-out test set](figures/precision-recall-curves.png)

![Random Forest feature importance (top 15)](figures/feature-importance.png)

![Learning curve — Random Forest (ROC-AUC)](figures/learning-curve.png)

## Files

- `29-cervical-cancer-92-github.ipynb` — the full analysis, 32 code cells, executed with stored outputs (0 errors). Loads the local CSV, imputes medians inside the pipelines, trains four models, validates and evaluates.
- `REPORT.md` — the complete report: gap, innovation, methodology, dataset, results, validation, prediction demo, future plan, references, and rerun notes.
- `figures/` — the notebook's own plot outputs: feature distributions, categorical bar charts, correlation heatmap, age by biopsy, confusion matrix, ROC curves, precision-recall curves, feature importance, learning curve.

## Rerunning

Python 3.12.3 with NumPy, pandas, Matplotlib, Seaborn, scikit-learn and XGBoost. Place `cervical-cancer_csv.csv` in the same folder as the notebook and run it top to bottom — it regenerates `results_summary.csv`. All random seeds are fixed (`random_state=42`); a local rerun reproduces the local verification run's numbers (Random Forest 0.9760), which differ slightly from the published Kaggle run's numbers above — see `REPORT.md` Section 12.
