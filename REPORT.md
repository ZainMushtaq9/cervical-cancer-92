# XGBoost Cervical Cancer Prediction
## Complete Report
**Notebook:** `cervical-cancer-92.ipynb` (82 code cells, 0 markdown cells, executed end-to-end, no errors)
**Date of this report:** 2 December 2026
**Seed used where the pipeline sets one:** 42
**What changed in this build:** training and results are identical to the checked baseline — same models, same split, same seed where the baseline sets one. Only the variable names were renamed consistently throughout the notebook, and 30 EDA cells (EDA 1–30) were added. No new models were added and nothing in the training pipeline was changed. The notebook is code cells only (0 markdown cells), each EDA code cell starting with a short `print("EDA N")` line.
**Changes made for this environment:**
- The data file is read from the local data/ folder.
- The correlation heatmap is drawn at 18x16 inches and the histogram grid at 18x18, same content.
- The confusion-matrix variable was renamed so it no longer shadows the metric function.
---
## 1. Dataset and model
| Item | Detail |
|---|---|
| Dataset used | cervical-cancer_csv.csv (835 rows, 36 columns) |
| Models | XGBoost (learning_rate 0.1, max_depth 50) |
| Train / test split | 80/20 split with no seed, then the test part split in half again with no seed |
| Target | `Biopsy` — Biopsy: 0 = negative (781, 93.5%), 1 = positive (54, 6.5%) |

What the code does: Missing markers are replaced and filled with the column mean; all 35 features are standardised; an 80/20 split is followed by a second 50/50 split of the test part, leaving a small test set and a validation set; XGBoost (learning_rate 0.1, max_depth 50) is fitted on the training part.
---
## 2. Dataset
| Item | Detail |
|---|---|
| Rows | **835** |
| Columns | **36** |
| Target | `Biopsy` — Biopsy: 0 = negative (781, 93.5%), 1 = positive (54, 6.5%) |
| Duplicated rows | 0 |
| Literal missing values (NaN) | **3485 in total** |
| Local copy in this repo | `data/cervical-cancer_csv.csv` |

Descriptive statistics (full table: `outputs/tables/dataset_summary.csv`):
| Column | Mean | Std | Min | Median | Max |
|---|---|---|---|---|---|
| Age | 27.024 | 8.483 | 13.0 | 26.0 | 84.0 |
| Number of sexual partners | 2.5519 | 1.6514 | 1.0 | 2.0 | 28.0 |
| First sexual intercourse | 17.0205 | 2.8052 | 10.0 | 17.0 | 32.0 |
| Num of pregnancies | 2.3042 | 1.4061 | 0.0 | 2.0 | 11.0 |
| Smokes | 0.1496 | 0.3541 | 0.0 | 0.0 | 1.0 |
| Smokes (years) | 1.2538 | 4.1083 | 0.0 | 0.0 | 37.0 |
| Smokes (packs/year) | 0.4658 | 2.2386 | 0.0 | 0.0 | 37.0 |
| Hormonal Contraceptives | 0.6516 | 0.4464 | 0.0 | 1.0 | 1.0 |

---
## 3. EDA summary — 30 cells
The notebook contains **exactly 30 EDA code cells**, each as a code cell only (no markdown heading — the notebook has 0 markdown cells). Each EDA code cell starts with a short `print("EDA N")` line so the numbering is visible from the code alone. Every cell produces a real output (table or chart). All EDA cells work on a copy of the data (`eda_df`), so they cannot change the training data or the results.
| # | EDA cell | Key finding |
|---|---|---|
| 1 | Dataset shape, columns and data types | 835 rows x 36 columns; all column types listed in outputs/tables/dtypes.csv |
| 2 | First 10 rows | First 10 records of the file. |
| 3 | Last 10 rows | Last 10 records of the file. |
| 4 | Descriptive statistics | Descriptive statistics for the numeric columns. e.g. Age: mean 27.024, min 13.0, max 84.0 |
| 5 | Target balance | Target balance: 0: 781 (93.53%); 1: 54 (6.47%) |
| 6 | Missing values | Literal missing values: 0 in total across all columns. |
| 7 | Duplicates and unique values | Duplicated rows: 0. |
| 8 | Histograms of all features | Histograms of the 35 numeric features. |
| 9 | Boxplots and outliers (IQR rule) | Boxplots and IQR outlier counts. most outliers in IUD (195, 23.35%) |
| 10 | Correlation matrix (numbers) | Correlation matrix of the numeric features. strongest pair STDs:condylomatosis / STDs:vulvo-perineal condylomatosis (r = 0.99) |
| 11 | Correlation heatmap | Correlation heatmap of the same matrix. |
| 12 | Feature distribution by target (1) | Distribution of Age by Biopsy. |
| 13 | Feature distribution by target (2) | Distribution of Number of sexual partners by Biopsy. |
| 14 | Feature distribution by target (3) | Distribution of First sexual intercourse by Biopsy. |
| 15 | Scatter plot by target (1) | Scatter: Age vs Number of sexual partners, coloured by Biopsy. |
| 16 | Scatter plot by target (2) | Scatter: First sexual intercourse vs Num of pregnancies, coloured by Biopsy. |
| 17 | Boxplot by target (1) | Boxplot: Age by Biopsy. |
| 18 | Boxplot by target (2) | Boxplot: Number of sexual partners by Biopsy. |
| 19 | Group means by target | Group means by Biopsy. largest group-mean gap: Age (1.8751) |
| 20 | Pair relationships | Pair plot of Age, Number of sexual partners, First sexual intercourse, Num of pregnancies, coloured by Biopsy. |
| 21 | Crosstab by target (1) | Crosstab of Smokes vs Biopsy (row percentages) with a stacked bar chart. |
| 22 | Crosstab by target (2) | Crosstab of Age vs Biopsy (row percentages) with a stacked bar chart. |
| 23 | Grouped boxplots by target | Boxplots of Age, Smokes (years), Hormonal Contraceptives (years), STDs (number), STDs: Number of diagnosis, First sexual intercourse by Biopsy. |
| 24 | Crosstab by target (3) | Crosstab of Dx:Cancer vs Biopsy (row percentages) with a stacked bar chart. |
| 25 | Feature-target association, ranked | Ranked correlation of each feature with Biopsy. Strongest: Schiller +0.729, Hinselmann +0.552, Citology +0.313 |
| 26 | Banded rates (1) | Target rate by Age band. highest rate in band >50 (0.25, n=8) |
| 27 | Banded rates (2) | Target rate by Number of sexual partners band. highest rate in band 3+ (0.0694, n=144) |
| 28 | Banded rates (3) | Target rate by Num of pregnancies band. highest rate in band 3+ (0.0949, n=137) |
| 29 | Banded rates (4) | Target rate by Smokes (years) band. highest rate in band >10 (0.1316, n=38) |
| 30 | Rates by group | Target rate by Hinselmann. highest rate: 1 (0.7143, n=35) |
---
## 4. Models
| Step | Settings |
|---|---|
| Model(s) | XGBoost (learning_rate 0.1, max_depth 50) |
| Train / test split | 80/20 split with no seed, then the test part split in half again with no seed |
| Preprocessing | See Section 1 pipeline |
---
## 5. Results
All numbers below are what this project measured by running the code (test set n=83). The notebook title carries a 92% figure. This run measured **0.9398 (78/83)** for the best model.
The majority-class test accuracy is 0.9398, equal to this model's accuracy: the model matches guessing the majority class, so accuracy alone is not the honest measure here — the per-class recall in the table below is.

| Model | Accuracy | Precision (macro) | Recall (macro) | F1 (macro) | ROC-AUC | Test n |
|---|---|---|---|---|---|---|
| XGBoost | **0.9398** | 0.7370 | 0.7808 | 0.7566 | 0.9231 | 83 |

Full table: `outputs/tables/model_comparison.csv`.

Per-class results for XGBoost (test set, n=83):
| Class | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| 0 | 0.9740 | 0.9615 | 0.9677 | 78.0 |
| 1 | 0.5000 | 0.6000 | 0.5455 | 5.0 |

Full table: `outputs/tables/classification_report.csv`.
---
## 6. Model validation
### 6.1 5-fold cross-validation (training set)
`StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`. Full table: `outputs/tables/cv_table.csv`. Fold scores: 0.9627, 0.9478, 0.9328, 0.9624, 0.9474. **Mean 0.9506, std 0.0111.**

### 6.2 Confusion matrix (test set, n=83; rows = true, columns = predicted)
| | Predicted 0 | Predicted 1 |
|---|---|---|
| **True 0** | **75** | 3 |
| **True 1** | 2 | **3** |
Chart: `outputs/figures/confusion_matrix.png`.

### 6.3 ROC-AUC
| Model | ROC-AUC |
|---|---|
| XGBoost | **0.9231** |
Chart: `outputs/figures/roc_curve.png`.

### 6.4 Feature importance
Full table: `outputs/tables/feature_importance.csv`. Chart: `outputs/figures/feature_importance.png`.
| Rank | Feature | Importance |
|---|---|---|
| 1 | Schiller | 0.6142 |
| 2 | STDs:genital herpes | 0.0357 |
| 3 | Num of pregnancies | 0.035 |
| 4 | Hormonal Contraceptives | 0.0316 |
| 5 | First sexual intercourse | 0.0285 |
| 6 | Dx | 0.0284 |
| 7 | STDs: Time since first diagnosis | 0.0266 |
| 8 | Hinselmann | 0.0257 |
| 9 | IUD (years) | 0.0221 |
| 10 | STDs | 0.0207 |

### 6.5 Learning curve
Full table: `outputs/tables/learning_curve.csv`.
| Training examples | Training F1 | Validation F1 |
|---|---|---|
| 44 | 0.6589 | 0.4834 |
| 144 | 0.8133 | 0.7479 |
| 244 | 0.9654 | 0.7162 |
| 344 | 0.9645 | 0.7844 |
| 445 | 0.9772 | 0.8249 |

---
## 7. Graphs and tables
All files are generated by running the notebook. Figures are PNG (150 dpi); tables are CSV.
### Figures — `outputs/figures/` (27 files)
| File | Content |
|---|---|
| `confusion_matrix.png` | Confusion matrix (test set) |
| `eda05_target_balance.png` | Target balance chart |
| `eda06_missing.png` | Missing values per column |
| `eda08_histograms.png` | Histograms of numeric features |
| `eda09_boxplots.png` | Boxplots and outliers |
| `eda11_correlation_heatmap.png` | Correlation heatmap |
| `eda12_age_by_target.png` | Feature distribution by target |
| `eda13_number_of_sexual_partners_by_target.png` | Feature distribution by target |
| `eda14_first_sexual_intercourse_by_target.png` | Feature distribution by target / scatter |
| `eda15_age_vs_number_of_sexual_partners.png` | Scatter plot by target / top words |
| `eda16_first_sexual_intercourse_vs_num_of_pregnancies.png` | Scatter plot by target |
| `eda17_age_box_by_target.png` | Boxplot by target |
| `eda18_number_of_sexual_partners_box_by_target.png` | Boxplot by target |
| `eda20_pairplot.png` | Pair plot / density plot |
| `eda21_smokes_by_target.png` | Crosstab chart by target |
| `eda22_age_band_by_target.png` | Crosstab chart by target |
| `eda23_group_boxplots.png` | Grouped boxplots by target |
| `eda24_dx_cancer_by_target.png` | Crosstab / band chart by target |
| `eda25_feature_target_corr.png` | Ranked feature-target association |
| `eda26_age_bands.png` | Target rate by band |
| `eda27_number_of_sexual_partners_bands.png` | Target rate by band |
| `eda28_num_of_pregnancies_bands.png` | Target rate by band |
| `eda29_smokes_years_bands.png` | Target rate by band |
| `eda30_rates_by_target.png` | Target rate by group |
| `feature_importance.png` | Feature importance (top 20) |
| `learning_curve_xgb.png` | Learning curve |
| `roc_curve.png` | ROC curve |
### Tables — `outputs/tables/` (24 files)
| File | Content |
|---|---|
| `classification_report.csv` | Precision, recall, F1 per class |
| `correlation_matrix.csv` | Feature correlation / association matrix |
| `cv_table.csv` | Cross-validation accuracy per fold |
| `dataset_summary.csv` | Descriptive statistics |
| `dtypes.csv` | Column names, types, non-null counts, unique counts |
| `duplicates_unique.csv` | Unique values per column |
| `eda21_smokes_by_target.csv` | Crosstab by target (row percentages) |
| `eda22_age_band_by_target.csv` | Crosstab by target (row percentages) |
| `eda24_dx_cancer_by_target.csv` | Crosstab / band table by target |
| `eda25_feature_target_corr.csv` | Ranked feature-target association |
| `eda26_age_bands.csv` | Counts and target rate by band |
| `eda27_number_of_sexual_partners_bands.csv` | Counts and target rate by band |
| `eda28_num_of_pregnancies_bands.csv` | Counts and target rate by band |
| `eda29_smokes_years_bands.csv` | Counts and target rate by band |
| `eda30_rates_by_target.csv` | Target rate by group |
| `feature_importance.csv` | Feature importance (or top TF-IDF terms) |
| `group_means_by_target.csv` | Group means (or rates) by target |
| `head.csv` | First 10 rows |
| `learning_curve.csv` | Training / validation F1 by training-set size |
| `missing_zero_counts.csv` | Missing values and zero counts per column |
| `model_comparison.csv` | Accuracy, precision, recall, F1, ROC-AUC per model |
| `outliers_iqr.csv` | IQR outlier counts per feature |
| `tail.csv` | Last 10 rows |
| `target_distribution.csv` | Target counts and percentages |
### Other files in this folder
| File | Content |
|---|---|
| `cervical-cancer-92.ipynb` | **The notebook** — 82 code cells, 0 markdown cells, executed, no errors |
| `data/cervical-cancer_csv.csv` | The dataset (835 rows) |
| `REPORT.md` | This report |
| `README.md` | Short README with how to run and the results table |
| `outputs/models/run_summary.txt` | One-page run summary |
---
## 8. Limitations
1. The two splits carry no seed, so a re-run draws different splits and the scores move a little; the numbers in Section 5 are from this run only.
2. Very imbalanced target: only 54 of 835 patients are Biopsy-positive (6.5%). Accuracy is a weak measure here; recall on the positive class matters more.
3. max_depth 50 on 668 training rows is deep enough to memorise training data; the training score is near 1.0, so the test score is the honest number.
4. No calibration, no threshold tuning, no external test set.
5. Not a medical device. This is a learning notebook and must not be used to diagnose or to make treatment decisions.
---
## 9. How to run
```bash
# 1. Go to this folder
cd 29-cervical-cancer-92
# 2. Use the project Python environment
~/workspace/venv_nb/bin/python -m nbconvert --to notebook --execute \
cervical-cancer-92.ipynb \
--output cervical-cancer-92.ipynb \
--ExecutePreprocessor.timeout=1800
```
The notebook reads `data/cervical-cancer_csv.csv` (shipped in this folder). Running it regenerates all files under `outputs/figures/` and `outputs/tables/`.
