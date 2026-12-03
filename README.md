# Body or Doctor: Early Sepsis Prediction from ICU Data

MA515 Foundations of Data Science, course project.

## Research question

Do early sepsis prediction models learn the patient's physiology, the clinicians' testing behaviour, or both, and does either signal transfer from one hospital to another?

## Data

PhysioNet/Computing in Cardiology Challenge 2019, *Early Prediction of Sepsis from Clinical Data*:
https://physionet.org/content/challenge-2019/1.0.0/

The data contain 40,336 ICU patients from two hospital systems (`training_setA`: 20,336 patients; `training_setB`: 20,000 patients), with one row per patient hour. Cell 3 downloads the data automatically. If the zip download fails, it falls back to the public AWS S3 bucket.

## Repository structure

```
.
├── README.md
├── notebooks/
│   └── MA515_Sepsis_Project.ipynb   # 13 code cells, numbered 1 to 13 in order
├── docs/
│   └── MA515_Notebook_Documentation.docx   # written documentation of the notebook
└── data/
    └── README.md                    # where to get the data and its format
```

The raw data is **not** stored in this repository. See `data/README.md` for download options (the notebook also downloads it automatically in cell 3).

## How to run

1. Open `notebooks/MA515_Sepsis_Project.ipynb` in Google Colab (upload it, or open it from GitHub via File > Open notebook > GitHub). The free CPU runtime is sufficient; no GPU is needed.
2. Run the cells in order and wait for each to finish.
3. All results are saved to Google Drive under `MyDrive/ma515_sepsis`. Figures are written to the `figures` folder and tables to the `tables` folder.
4. After a disconnect, rerun cells 1 and 2 (and cell 3 if the raw files are needed), then continue from the cell you need. Later cells reload the files saved by earlier cells.

## Cells

| Cell | Purpose | Approximate time |
|---|---|---|
| 1 | Mount Google Drive, install `hmmlearn` and `awscli` | 1 min |
| 2 | Imports, paths and output folders | seconds |
| 3 | Download the data | 2 to 10 min |
| 4 | Merge the 40,336 patient files into one table | 3 to 5 min |
| 5 | Cleaning, causal forward fill, missingness features, feature sets | 3 to 8 min |
| 6 | EDA figures | 1 to 2 min |
| 7 | RQ1: logistic regression on five feature sets, within and across hospitals | 15 to 25 min |
| 8 | RQ2: Gaussian HMM, forward filtering, hours of warning | 5 to 8 min |
| 9 | Neural network compared with logistic regression | about 10 min |
| 10 | RQ3: utility and F1 thresholds, and their transfer | 1 to 2 min |
| 11 | Patient-level bootstrap confidence intervals and headline figure | 4 to 6 min |
| 12 | Summary statistics, outlier counts, model tuning | about 15 min |
| 13 | HMM sensitivity to the number of states | about 10 min |

Cells 12 and 13 print their results as table rows for use in the report. They do not save files.

## Intermediate files

These files are written to `MyDrive/ma515_sepsis` and are required by later cells.

| File | Written by cell | Used by cells |
|---|---|---|
| `raw.parquet` | 3 | 4, 12 |
| `features.parquet` | 4 | 5, 7, 8, 9, 12, 13 |
| `feature_sets.json` | 4 | 5, 7, 8, 9, 12, 13 |
| `folds.csv` | 7 | 8, 9, 12, 13 |
| `preds_logistic.parquet` | 7 | 11 |
| `hmm_states.parquet` | 8 | 9 |
| `preds_final.parquet` | 9 | 10, 11 |

## Outputs

Figures (PNG): `eda_missing`, `eda_before_onset`, `eda_correlation`, `rq1_auprc`, `rq2_example_patient`, `rq3_thresholds`, `headline_transfer_drop`.

Tables (CSV): `rq1_logistic`, `rq1_top_coefficients`, `rq2_hmm_states`, `rq2_transitions`, `rq2_hmm_addon`, `nn_vs_lr`, `rq3_thresholds`, `final_ci`, `transfer_drop_ci`.

## Notes

- All features use only the current and past hours of a patient stay.
- Cross-validation folds are split by patient and stratified by whether the patient becomes septic.
- Random seed 0 is used throughout.
- Libraries: pandas, numpy, scipy, scikit-learn, hmmlearn, matplotlib, joblib, pyarrow.
