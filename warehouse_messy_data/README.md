# Warehouse Messy Data: Data Cleaning Project

Cleaning and preparing a deliberately messy warehouse inventory dataset (1,000 records) for analysis and modelling, with a focus on handling missing values **without distorting the data**.

## Project Overview

Inventory data is rarely analysis-ready. This project takes a raw warehouse extract with inconsistent formats, text-encoded numbers and substantial missing data, and turns it into a consistent, documented dataset, keeping every row and recording exactly where information was missing.

**Goal:** produce a clean dataset that can be used for reporting and future predictive modelling, while avoiding common cleaning mistakes (dropping rows, blind mean-filling).

## Repository Structure

```
warehouse_messy_data/
├── README.md
├── data/
│   ├── raw/
│   │   └── warehouse_messy_data.csv            # raw data as received
│   └── processed/
│       └── warehouse_messy_data_cleaned.csv    # output of notebook 01
└── notebooks/
    ├── 01_data_cleaning.ipynb                  # cleaning steps
    └── 02_missingness_analysis.ipynb           # should missing values be imputed?
```

## Dataset

| File | Description | Shape |
|---|---|---|
| `data/raw/warehouse_messy_data.csv` | Raw data as received | 1,000 × 10 |
| `data/processed/warehouse_messy_data_cleaned.csv` | Cleaned data with missing-value flags | 1,000 × 14 |

**Columns:** Product ID, Product Name, Category, Warehouse, Location, Quantity, Price, Supplier, Status, Last Restocked

## Data Quality Issues Found

| Issue | Detail |
|---|---|
| Numbers stored as text | `Quantity` contained the words "two hundred" in 160 rows instead of `200`, so the column was read as text |
| Inconsistent casing | `Category` in UPPERCASE (`ELECTRONICS`), `Status` in Title Case (`In Stock`) |
| Padded text | Every `Product Name` value carried leading/trailing spaces |
| Missing `Quantity` | 158 rows (15.8%) |
| Missing `Price` | 207 rows (20.7%) |
| Missing `Last Restocked` | 200 rows (20.0%) |
| Non-unique `Product ID` | Only 615 distinct IDs across 1,000 rows, so it cannot identify a record |

## Cleaning Steps (`01_data_cleaning.ipynb`)

1. **Converted `Quantity` to numeric**, mapping the text value "two hundred" to `200`. All valid values are now 50, 100, 150, 200 or 300.
2. **Standardised casing** of `Category` and `Status` to lowercase and **stripped whitespace** from `Product Name`.
3. **Added `Record ID`** (1–1000) as a unique row identifier, since `Product ID` repeats.
4. **Added missing-value indicator flags** (`1` = value was missing, `0` = present): `Missed Quantity`, `Missed Price`, `Missed Last Restocked`.
5. **Kept all 1,000 rows.** Nothing was dropped, and no fully duplicated rows were found.

## Missing Value Analysis (`02_missingness_analysis.ipynb`)

**1. Can other columns predict the missing values?** One-hot encoded categorical features, 5-fold stratified cross-validation, compared with a baseline that always predicts the most common value:

| Target | Baseline | Logistic regression | Random forest | Gradient boosting |
|---|---|---|---|---|
| Price (4 values) | 0.266 | 0.248 | 0.257 | 0.263 |
| Quantity (5 values) | 0.210 | 0.207 | 0.196 | 0.192 |

No model beats the baseline: the other columns carry no usable signal.

**2. Is the missingness random?** Chi-square tests between each missing-value flag and every other column (22 tests). Two raw p-values are below 0.01, but none remains significant after Bonferroni correction (smallest adjusted p = 0.13). The missingness is consistent with being completely at random.

**3. What would mean imputation do?** It would shrink the standard deviation of `Price` by 11.0% and `Quantity` by 8.2%, and would create values that do not exist (a price of 28.09 when the only valid prices are 9.99, 19.99, 29.99 and 49.99).

**Decision:** the cleaned file keeps missing values as `NaN` and records them in the flag columns, so that the choice of imputation method stays explicit and reversible.

## How to Run

```bash
pip install pandas numpy matplotlib scikit-learn scipy jupyter
cd notebooks
jupyter notebook
```

Run `01_data_cleaning.ipynb` first (it writes the processed file), then `02_missingness_analysis.ipynb`.

```python
import pandas as pd

clean = pd.read_csv("data/processed/warehouse_messy_data_cleaned.csv")
print(clean.shape)  # (1000, 14)
print(clean[["Missed Quantity", "Missed Price", "Missed Last Restocked"]].sum())
```

## Next Steps

- **Impute `Price` and `Quantity`** by drawing from the observed distribution (preserves variance and valid values), ideally with multiple imputation and pooled estimates.
- Parse `Last Restocked` (dd/mm/yyyy) into a proper datetime type.
- Build a model with imputation fitted inside cross-validation folds only, to avoid data leakage.

## Tools

Python · pandas · NumPy · scikit-learn · SciPy · Matplotlib · Jupyter
