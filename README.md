# Credit Risk Default Prediction — Give Me Some Credit

Predict whether a borrower will be **90+ days past due within the next 2 years** (`SeriousDlqin2yrs`), using the Kaggle dataset [Give Me Some Credit](https://www.kaggle.com/c/GiveMeSomeCredit).

- 150,000 borrowers, 10 features (age, income, debt ratio, credit-line utilisation, past-due counts, …)
- Imbalanced target: **6.68%** defaulters
- Metric: **ROC AUC**, measured with **stratified 5-fold cross-validation** (`random_state=42`). Every model uses the **same folds**, so the scores can be compared fold by fold.

## Results (raw data, no cleaning or feature engineering yet)

| # | Model | Validation AUC (5-fold mean ± std) | Train − valid gap | Notebook |
|---|---|---|---|---|
| 1 | Logistic Regression (median impute + scaling) | 0.6985 | ~0 | [02](notebooks/02_logistic_median_c0f0.ipynb) |
| 2 | Logistic Regression (mean impute) | 0.6985 | ~0 | [03](notebooks/03_logistic_mean_c0f0.ipynb) |
| 3 | XGBoost (defaults) | 0.8559 ± 0.0045 | 0.06 | [04](notebooks/04_xgboost_c0f0.ipynb) |
| 4 | LightGBM (defaults) | 0.8648 ± 0.0044 | 0.03 | [05](notebooks/05_lightgbm_c0f0.ipynb) |
| 5 | CatBoost (defaults) | 0.8639 ± 0.0037 | 0.03 | [06](notebooks/06_catboost_c0f0.ipynb) |
| 6 | HistGradientBoosting (defaults) | 0.8649 ± 0.0039 | 0.02 | [07](notebooks/07_histgb_c0f0.ipynb) |
| 7 | Random Forest (defaults) | 0.8402 | 0.16 | [08](notebooks/08_random_forest_c0f0.ipynb) |
| 8 | TabPFN v3.5, 10k training rows per fold (GPU) | 0.8644 ± 0.0037 | – | [09](notebooks/09_tabpfn_10k_colab_c0f0.ipynb) |
| 9 | **TabPFN v3.5, full 120k training rows per fold (GPU)** | **0.8692 ± 0.0038** | 0.03 | [10](notebooks/10_tabpfn_120k_colab_c0f0.ipynb) |

### Is the best model really better? Compare fold by fold

The gradient-boosting models (LightGBM, HistGB, CatBoost) land within 0.001 of each other, well inside the fold-to-fold spread of about ±0.004. On the same folds, HistGB vs LightGBM wins 2, loses 2 and ties 1, so they are effectively tied.

TabPFN trained on all 120k rows is different: it beats HistGB and LightGBM on **all 5 folds**.

| Fold | TabPFN (120k) | HistGB | LightGBM | TabPFN − HistGB |
|---|---|---|---|---|
| 1 | 0.8684 | 0.8638 | 0.8633 | +0.0046 |
| 2 | 0.8685 | 0.8633 | 0.8641 | +0.0052 |
| 3 | 0.8730 | 0.8693 | 0.8693 | +0.0037 |
| 4 | 0.8636 | 0.8598 | 0.8586 | +0.0038 |
| 5 | 0.8726 | 0.8681 | 0.8689 | +0.0045 |

The trade-off is cost. TabPFN needed an A100 GPU and about 54 minutes. HistGB runs in about 30 seconds on a laptop CPU.

With only 10k rows per fold, TabPFN (0.8644) still beat LightGBM trained on the same 10k rows (0.8400) by 0.024.

## Findings from EDA ([notebook](notebooks/01_eda.ipynb))

- **Missing values carry signal.** `MonthlyIncome` is missing for 19.8% of borrowers and `NumberOfDependents` for 2.6%. Borrowers with missing values default *less* overall (missing income: 5.6% vs 6.9%).
- **Simpson's paradox.** Borrowers who leave income blank are older (median age 57 vs 51), and older borrowers default less. Split by age, the effect reverses for the young. Among borrowers aged 40 or under, a missing income means a *higher* default rate (12.0% vs 10.1%). This interaction is one reason tree models beat logistic regression by a wide margin on the same data.
- **Special codes.** 269 rows have the value 96 or 98 in the past-due counts. These are codes, not real counts, and 54.6% of those borrowers default.
- **`DebtRatio` changes meaning.** When income is missing, its median is 1,159 instead of 0.30, so it looks like a debt amount rather than a ratio.
- **Scaling hides `RevolvingUtilizationOfUnsecuredLines`.** The column has extreme outliers (max 50,708). Logistic regression gave it almost no weight, yet it is the top feature in LightGBM, HistGB (permutation importance) and Random Forest, which is consistent with the outliers squashing its scaled values.

## Threshold matters

Out of the box, a 0.5 cutoff catches only about 19% of defaulters. Lowering the cutoff to 0.07 (close to the base rate) catches 74–78% of them with the boosting models and TabPFN, at the cost of more false alarms (precision about 22%). Choosing the cutoff from the expected profit and loss of each decision is on the roadmap.

## Repository structure

```
notebooks/          01_eda … 10_tabpfn_120k_colab (run in order)
data/               put the Kaggle CSVs here (not included)
requirements.txt
บันทึกโปรเจค/        experiment notes, written in Thai (Obsidian vault)
```

Each notebook name ends in `c0f0`: **c0** means the data is not cleaned, and **f0** means no engineered features. Later experiments will raise these numbers.

## How to run

1. Download `cs-training.csv` (and optionally `cs-test.csv` and `Data Dictionary.xls`) from [Kaggle](https://www.kaggle.com/c/GiveMeSomeCredit/data) into `data/`.
2. `pip install -r requirements.txt` (Python 3.13)
3. Open the notebooks in `notebooks/` and run them in order.
4. Notebooks 09 and 10 (TabPFN) need a GPU. Run them on Google Colab with a Hugging Face token for the TabPFN v3.5 weights. Instructions are inside each notebook.

## Roadmap

- [ ] Feature engineering from the EDA: missing-value flags, 96/98 code flag, age × missing-income
- [ ] Hyperparameter tuning to reduce overfitting (XGBoost gap 0.06)
- [ ] Blending TabPFN with gradient boosting
- [ ] SHAP explanations
- [ ] Business threshold based on expected profit and loss
- [ ] Score `cs-test.csv` on the Kaggle leaderboard
