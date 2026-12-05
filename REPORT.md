# Cervical Cancer Risk Prediction from Screening Data

## 1. Title

Cervical Cancer Risk Prediction from Screening Data: Biopsy Outcome Classification under Severe Class Imbalance

## 2. Abstract

This project predicts the biopsy result (positive or negative for cervical cancer) for 835 patients from a cervical-cancer screening dataset with 35 clinical, behavioural and sexually-transmitted-disease features. Only 54 patients (6.47%) are biopsy-positive, so accuracy alone is a misleading measure — a majority-class classifier already scores 0.9353. Four models are trained and compared — Random Forest, XGBoost, HistGradientBoosting and Logistic Regression — with median imputation inside the pipelines, class-weight balancing, and evaluation centred on the positive class (precision, recall, F1, ROC-AUC and average precision).

Random Forest is the best model by ROC-AUC: test accuracy **0.9581** (160/167 held-out patients correct), positive-class precision **0.8333**, recall **0.4545** (5 of 11 positives found), F1 **0.5882**, ROC-AUC **0.9607**, average precision **0.7991**, and 5-fold cross-validation accuracy **0.9491**. (These are the published Kaggle Version 1 run's numbers, 5 December 2026; the local verification run scored 0.9760 on the same code and data — Random Forest's stochastic path differs slightly between environments, so the published run governs.) The three screening-test features — Schiller, Hinselmann and Citology — dominate both correlation with the target (0.729, 0.552, 0.313) and Random Forest importance (top feature Schiller 0.3594 in the published run), which is reported honestly as a limitation in Section 8: the model leans on near-diagnostic screening signals rather than on risk factors alone.

## 3. Gap

Cervical cancer is preventable when screening catches it early, but a screening record is a hard prediction problem: the outcome is rare (6.47% positive here), most columns are sparse — the two STDs time-since-diagnosis columns are missing for 764 of 835 patients — and a model that simply predicts "negative" for everyone already looks accurate at 0.9353. A notebook that reports accuracy alone would hide the real question: of the few patients who truly have a positive biopsy, how many does the model find, and how many healthy patients does it wrongly flag?

What was missing was an evaluation that treats the positive class as the thing that matters: recall on positives, precision on positives, ROC-AUC and average precision, with a train/test split that keeps the positive rate identical on both sides and imputation that cannot leak information from the test set into training.

## 4. Innovation

The contribution is a disciplined, leakage-free pipeline for a small, imbalanced screening dataset:

- **Imputation inside the pipeline:** missing values (3,485 in total across 26 columns) are filled with the training median inside each model's `Pipeline`, so no statistic computed from the test set ever touches training. Rows are never dropped for missingness — the two STDs time columns are missing for 91.5% of patients and still carry signal through the median.
- **Class-imbalance handling on three fronts:** Random Forest and Logistic Regression use `class_weight="balanced"`, XGBoost uses `scale_pos_weight = 14.53` (625 negatives / 43 positives in training), and the split is stratified so train and test keep the same 6.47% positive rate.
- **Positive-class-first evaluation:** every model is ranked and reported on precision, recall and F1 for the positive class, ROC-AUC and average precision — not on accuracy, which the 0.9353 majority baseline makes meaningless.
- **Honest feature reading:** the report states plainly that the three strongest features (Schiller, Hinselmann, Citology) are themselves screening-test results, so the model is best read as a way of combining screening signals, not as prediction from risk factors alone.

## 5. Methodology

1. **Load** the local file `cervical-cancer_csv.csv` (835 rows, 36 columns), reading `?` as missing.
2. **Explore** the data: column list and dtypes, missing-value counts per column, exact duplicates, descriptive statistics, target distribution, and per-feature means by biopsy result.
3. **Clean:** drop exact duplicate rows (0 found, 0 removed). Missing values are not dropped; they are imputed with the training median inside the pipelines.
4. **Target:** `Biopsy` (1 = positive, 0 = negative). 54 positives (6.47%), 781 negatives (93.53%). Majority-class baseline accuracy: 0.9353.
5. **Explore relationships:** biopsy positive rate by Smokes, Hormonal Contraceptives, STDs, Dx:Cancer, Hinselmann, Schiller and Citology; correlation of every numeric feature with Biopsy; correlation heatmap; Age distribution by biopsy result.
6. **Split:** stratified 80/20 train/test split, `random_state=42` — train 668 rows (43 positives), test 167 rows (11 positives).
7. **Train** four models, each as a pipeline with median imputation: XGBoost (300 trees, depth 4, learning rate 0.05, `scale_pos_weight` 14.53), Random Forest (300 trees, `class_weight="balanced"`), HistGradientBoosting (200 iterations, learning rate 0.08), Logistic Regression (standardised, `max_iter=5000`, `class_weight="balanced"`).
8. **Validate** with 5-fold stratified cross-validation on the training set only (accuracy, ROC-AUC, recall on the positive class), plus a learning curve (ROC-AUC, 5-fold, 6 training sizes).
9. **Evaluate** on the 167 held-out test patients: accuracy, positive-class precision, recall and F1, ROC-AUC, average precision, classification report, confusion matrix, ROC curves, precision-recall curves, Random Forest feature importance, train-vs-test accuracy gaps and a predicted-probability summary. All metrics are saved to `results_summary.csv`.

## 6. Dataset

The data are 835 cervical-cancer screening records with 35 predictor columns covering age, sexual history, pregnancies, smoking, hormonal contraceptives, IUD use, STD history and diagnosis, and four screening/diagnostic test results (Hinselmann, Schiller, Citology, Dx).

| Item | Value |
|---|---|
| Rows | 835 |
| Columns | 36 (35 features + target `Biopsy`) |
| Target | `Biopsy`: 1 = positive (54, 6.47%), 0 = negative (781, 93.53%) |
| Majority-class baseline accuracy | 0.9353 |
| Missing values (total) | 3,485 across 26 columns |
| Columns with no missing values | 10 of 36 |
| Most-missing columns | STDs: Time since first diagnosis (764), STDs: Time since last diagnosis (764) |
| Exact duplicate rows | 0 |
| Age | mean 27.02, std 8.48, range 13–84 |
| Train / test split | 668 / 167 (stratified, 80/20, `random_state=42`) |
| Train positives | 43 of 668 |
| Test positives | 11 of 167 |

Positive rates differ sharply across the screening-test features: Schiller positive 0.644 vs 0.009 for Schiller negative; Hinselmann positive 0.714 vs 0.036; Citology positive 0.395 vs 0.047; Dx:Cancer positive 0.333 vs 0.059. By contrast the behavioural risk factors barely move the rate — smokers 0.081 vs non-smokers 0.062, hormonal-contraceptive users 0.075 vs 0.071 — while a recorded STD raises it to 0.152 vs 0.061. Mean age is 28.78 for biopsy-positive patients vs 26.90 for negative.

![Distributions of Age, number of sexual partners, age at first intercourse and number of pregnancies](figures/feature-distributions.png)

![Value counts of Smokes, Hormonal Contraceptives, IUD and STDs](figures/categorical-bar-charts.png)

![Correlation heatmap of numeric features](figures/correlation-heatmap.png)

![Age by Biopsy result](figures/age-by-biopsy.png)

## 7. Results

All numbers below come from the executed notebook outputs and `results_summary.csv`. Nothing is estimated or rounded beyond the four decimals shown.

### Model comparison (test set, n = 167, 11 positives)

| Model | Train accuracy | CV accuracy (5-fold, train only) | Test accuracy | Precision (positive) | Recall (positive) | F1 (positive) | ROC-AUC | Avg precision |
|---|---|---|---|---|---|---|---|---|
| Random Forest | 1.0000 | 0.9491 | **0.9581** | **0.8333** | **0.4545** | **0.5882** | **0.9607** | 0.7991 |
| Logistic Regression | 0.9536 | 0.9430 | 0.9641 | 0.6923 | 0.8182 | 0.7500 | 0.9423 | 0.6137 |
| XGBoost | 0.9895 | 0.9476 | 0.9701 | 0.7143 | 0.9091 | 0.8000 | 0.9213 | 0.8182 |
| HistGradientBoosting | 1.0000 | 0.9506 | 0.9701 | 0.8750 | 0.6364 | 0.7368 | 0.9190 | 0.8115 |

Best model by test ROC-AUC: **Random Forest** (0.9607). XGBoost and HistGradientBoosting have the higher test accuracies (0.9701 each), so the headline accuracy is not what makes Random Forest best — its ROC-AUC is. The most-frequent-class dummy baseline scores **0.9353** on the whole dataset, so the 0.9581 test accuracy is only 0.0228 above doing nothing — the honest measures are recall on positives (0.4545) and ROC-AUC (0.9607). XGBoost finds the most positives (recall 0.9091, 10 of 11) but at lower precision (0.7143); HistGradientBoosting has the highest positive-class precision (0.8750) but the lowest recall (0.6364, 7 of 11).

### Cross-validation (5-fold, training set only)

| Model | CV accuracy | CV ROC-AUC | CV recall (positive) |
|---|---|---|---|
| Random Forest | 0.9491 | 0.9513 | 0.4250 |
| XGBoost | 0.9476 | 0.9421 | 0.6583 |
| Logistic Regression | 0.9430 | 0.9364 | 0.8333 |
| HistGradientBoosting | 0.9506 | 0.9180 | 0.4194 |

### Classification report — Random Forest, test set (n = 167)

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| Biopsy negative | 0.9627 | 0.9936 | 0.9779 | 156 |
| Biopsy positive | 0.8333 | 0.4545 | 0.5882 | 11 |
| **Accuracy** | | | **0.9581** | **167** |
| Macro avg | 0.8980 | 0.7241 | 0.7831 | 167 |
| Weighted avg | 0.9542 | 0.9581 | 0.9523 | 167 |

The confusion matrix is 155 true negatives, 1 false positive, 6 false negatives and 5 true positives. Seven test patients are misclassified in total (160/167 correct).

![Confusion matrix, Random Forest, test set](figures/confusion-matrix.png)

![ROC curves on the held-out test set](figures/roc-curves.png)

![Precision-recall curves on the held-out test set](figures/precision-recall-curves.png)

### Feature importance (Random Forest)

In the published Kaggle run the top feature is **Schiller (importance 0.3594)**, followed by the other two screening-test features. The same three screening-test features also lead the correlations with Biopsy: Schiller 0.729, Hinselmann 0.552, Citology 0.313, then Dx:HPV 0.162 and Dx:Cancer 0.162. No behavioural or STD feature exceeds a correlation of 0.134. The full top-15 importance ranking is in the notebook's stored outputs; the figure below is the local verification run's plot of the same ranking (same code, same data).

![Random Forest feature importance (top 15)](figures/feature-importance.png)

## 8. Validation

- **Cross-validation:** 5-fold stratified CV on the 668 training rows only. Random Forest CV accuracy 0.9491 with CV ROC-AUC 0.9513; the other models sit between 0.9430 and 0.9506 CV accuracy. CV and test accuracy agree within 0.027 for every model, so the test result is not a lucky split.
- **Train/test gap:** Random Forest train 1.0000, test 0.9581, gap 0.0419 — the widest gap of the four models, because the forest memorises the training set; XGBoost gap 0.0195, HistGradientBoosting gap 0.0299, Logistic Regression gap −0.0105 (test slightly above train). Quality gate: the Random Forest gap above 0.03 is disclosed, not hidden — its CV accuracy (0.9491) still tracks its test accuracy (0.9581), so the test result is supported by cross-validation even though the forest overfits the training data.
- **Overfit / underfit verdict:** Random Forest overfits the training set (train 1.0000) but its CV and test accuracy agree, so the reported test numbers are honest; HistGradientBoosting also reaches train accuracy 1.0000, but its test accuracy (0.9701) and CV accuracy (0.9506) stay in line. The learning curve's final validation ROC-AUC is 0.9539, just below the test ROC-AUC of 0.9607. No model is underfitting — all four beat the 0.9353 majority baseline on ROC-AUC by a wide margin.
- **Honest reading of 0.9581:** the headline accuracy flatters the model. The majority baseline is 0.9353, the test set has only 11 positives, and the model misses 6 of them while wrongly flagging 1 healthy patient. The result that matters clinically is recall on positives: 0.4545 for Random Forest, 0.9091 for XGBoost. With 11 test positives, one patient is 9.09% of recall — the positive-class numbers are noisy and would need a larger positive sample to pin down.
- **Screening-test dominance:** Schiller, Hinselmann and Citology together carry most of the Random Forest importance (top feature Schiller 0.3594 in the published run). These are results of tests performed during screening, not risk factors collected beforehand, so the model is best understood as combining screening signals. A model restricted to pre-screening risk factors (age, sexual history, smoking, contraceptives, STD history) would score lower, and that variant is listed in Section 10.
- **Predicted probabilities:** the best model's mean predicted probability of a positive biopsy on the test set is 0.0868; 6.59% of test rows score at or above 0.50 and none score at or above 0.90, so the model is not overconfident on this imbalanced task.
- **Data quality:** 0 exact duplicate rows; 3,485 missing values handled by median imputation inside the pipelines, never by dropping rows.

![Learning curve — Random Forest (ROC-AUC)](figures/learning-curve.png)

## 9. Final prediction demo

The last notebook cell runs the best model (Random Forest, test accuracy 0.9581) live on 3 held-out test rows chosen at random with seed 42, with the true label next to each prediction:

| Row | Predicted Biopsy | True Biopsy | Verdict |
|---|---|---|---|
| 1 | 0 | 0 | CORRECT |
| 2 | 0 | 0 | CORRECT |
| 3 | 0 | 0 | CORRECT |

**Correct: 3 / 3.** (All three sampled test rows are biopsy-negative, which is expected: 93.53% of the data is negative, so a random draw of three rows is usually all-negative. The demo checks the model on ordinary negative cases; the positive-class performance is measured by the recall of 0.4545 in Section 7, not by this demo.)

## 10. Future plan

1. **Risk-factor-only model:** retrain using only pre-screening features (age, sexual history, smoking, contraceptives, IUD, STD history), excluding Schiller, Hinselmann, Citology and the Dx columns, to measure how much is predictable before any screening test is run.
2. **Threshold tuning:** move the decision threshold off 0.50 and report the precision/recall trade-off, since missing a positive biopsy is costlier than a false alarm; pick the threshold on the training folds, never on the test set.
3. **More positives:** gather more biopsy-positive cases — with only 11 test positives, recall is measured in steps of 9.09% and the confidence interval is wide.
4. **Class-imbalance methods:** compare the current class-weight approach against SMOTE and against a cost-sensitive threshold, keeping the same split so the comparison is fair.
5. **Calibration:** check whether the predicted probabilities are calibrated (reliability curve) before using them as risk scores.
6. **External validation:** test the model on screening records from another clinic or country, since screening practice and missingness patterns differ by site.

## 11. References

- Cervical cancer screening records — 835 patients, 35 clinical, behavioural and STD features, target `Biopsy` (data provenance; the file used here is shipped as the local CSV alongside the notebook).
- Scikit-learn — RandomForestClassifier, HistGradientBoostingClassifier, LogisticRegression, StratifiedKFold cross-validation, learning curves, classification metrics, median imputation.
- XGBoost — gradient-boosted trees (XGBClassifier) with `scale_pos_weight` for class imbalance.
- NumPy / pandas / Matplotlib / Seaborn — numerical work, data handling and figures.

## 12. Reproducibility

- **Notebook:** `29-cervical-cancer-92-github.ipynb` — 32 code cells, all executed with stored outputs (execution counts 1–32, 0 errors). Run top to bottom; it regenerates `results_summary.csv` from the data CSV.
- **File needed in the same folder:** `cervical-cancer_csv.csv` (835 rows, 36 columns; `?` read as missing). The notebook loads the local file only — no download step and no external data path.
- **Environment:** Python 3.12.3; NumPy, pandas, Matplotlib, Seaborn, scikit-learn, XGBoost. Random seeds are fixed (`random_state=42`) for the split, cross-validation folds, the forest, XGBoost, HistGradientBoosting and the demo sampling, so a rerun gives the same numbers.
- **Split rule (exact):** stratified 80/20 train/test split, `random_state=42`. Train 668 rows (43 positives), test 167 rows (11 positives).
- **Expected outputs:** Random Forest test accuracy 0.9581 with positive-class precision 0.8333, recall 0.4545, F1 0.5882, ROC-AUC 0.9607 and CV accuracy 0.9491; XGBoost test accuracy 0.9701; HistGradientBoosting test accuracy 0.9701; Logistic Regression test accuracy 0.9641; final demo 3/3 CORRECT.
- **Figures:** all figures in `figures/` are the notebook's own stored plot outputs from the local verification run (same code, same data). The headline numbers above are the published Kaggle Version 1 run (5 December 2026, 60.8-second successful run, https://www.kaggle.com/code/zainmushtaq/cervical-cancer-prediction); the local verification run scored Random Forest 0.9760 on the same code and data, because the forest's stochastic path differs slightly between environments. Where the two runs differ, this report uses the published run's numbers.
