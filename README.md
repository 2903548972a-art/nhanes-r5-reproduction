# NHANES R5: independent post-publication reconstruction

This repository contains a **new, documented reconstruction** of the analyses for *Incremental value of DXA visceral fat versus body fat percentage in concurrent cardiometabolic risk stratification: temporal validation in NHANES*. It is not the original September/October execution archive or an untouched new validation dataset. The published preprint is available at https://www.medrxiv.org/content/10.64898/2026.12.21.26371188v1 (DOI 10.64898/2026.12.21.26371188).

## Results and conclusion

All 22 required XPT files were subsequently downloaded directly from CDC and checked byte-for-byte against the user-preserved archive by their SHA-256. Both cohort CSVs regenerated identically from the freshly downloaded ZIP. The exact participant flow was reconstructed: development 562 (316 outcomes), temporal validation 428 (234 outcomes). All 128 checked rows of the core descriptive table and supplementary descriptive tables reproduce the reported values and SMDs. The primary conclusion is scientifically consistent with the reported study; **exact historical numerical duplication is not claimed**.

In the following table, the temporal reported-C replay uses the published Supplementary Table S7 final regularization settings, fitted only on the reconstructed development cohort. Fresh nested-CV model selection, performed independently from the historical split, is analyzed separately.

| Paired logistic comparison | R5 temporal AUC increment | Reconstructed temporal increment | Reconstructed 95% CI | R5 Brier reduction | Reconstructed Brier reduction |
|---|---:|---:|---:|---:|---:|
| BF% vs baseline | 0.0023 | 0.0023 | -0.0069 to 0.0110 | 0.0010 | 0.0010 |
| VAT vs baseline | 0.0425 | 0.0425 | 0.0196 to 0.0670 | 0.0122 | 0.0122 |
| Both vs baseline | 0.0569 | 0.0569 | 0.0272 to 0.0883 | 0.0161 | 0.0161 |
| BF% beyond VAT | 0.0144 | 0.0144 | -0.0048 to 0.0336 | 0.0039 | 0.0039 |
| VAT vs BF% | 0.0402 | 0.0402 | 0.0153 to 0.0672 | 0.0112 | 0.0112 |

All ten temporal point increments/reductions above match reported rounding; the marginal AUC, AP, Brier score, CITL and calibration slope point estimates of the four logistic models also match. Fresh nested-CV primary paired inferences match all ten R5 AUC CI zero-status comparisons (development + validation). Independent prediction replay agrees to max absolute error 2.22e-16; all 48,000 primary bootstrap score values independently verified. VAT's contribution is positive and BF%'s negative across all five newly reconstructed folds of F1c. Across 76 decision thresholds the temporal decision curves reproduce 51 positive and 30 significantly positive increments, at the reported thresholds. Weighted temporal core point estimates and six ethnicity subgroup point results reproduce the paper rounding.

## Limits and discrepancies

- Historical cross-validation fold assignments and XGBoost draws/seeds were not recovered. Reconstruction fixed seed 20261225 before training, and used the reported bootstrap seeds where known (20260913, 20260922, 20260919); RNG implementation/order may differ. Environment: Python 3.12.16, dependencies in requirements.txt. Consequently CI endpoints and development OOF estimates are not necessarily identical. No seed search was performed.
- All 30 configurations were run; all 60 model/cohort AUC estimates from the fresh reconstruction fall inside the reported AUC CIs; this is descriptive agreement, **not an equivalence test**. Eight model/cohort AUCs differ by >0.01. Nine of 74 paired AUC CI direction classifications differ (all XGBoost), and eight Brier CI classifications differ. The fresh OOF winner is logistic F1c (0.77188), whereas the published rule selected elastic-net F1c (0.7683). Only the feature set agrees.
- Under fresh XGBoost tuning the temporal VAT-only increment is +0.0293 (95% CI -0.0024 to 0.0628); published final hyperparameters yield +0.0408 with a positive interval. BF%-only development XGBoost improvement also becomes uncertain. Development weighted Brier improvement of BF% beyond VAT is not clearly reproduced. Report these differences; do not claim all supporting outcomes reproduce exactly.
- R5's post hoc direct contrast is reproduced at the temporal point-estimate level and independent paired bootstrap supports it; the exact historical bootstrap archive and development fold history are unverified. The independent reconstruction does not establish that the original procedural lock was followed. Do not replace old results or backdate new code; disclose reconstruction and discrepancies to editors. Cross-sectional outcome is not incident disease prediction.

## Re-run

1. Create a Python 3.12 environment and install `pip install -r requirements.txt`.
2. Use the original source-data ZIP if available. Alternatively, `python cohort/download_nhanes.py --output nhanes_public_xpts.zip`; it downloads 22 required public XPT files and checks SHA-256 against the preserved archive. A changed source causes a failure, not a silent substitution. Official data listings: https://wwwn.cdc.gov/nchs/nhanes/search/DataPage.aspx?Cycle=2015-2016 and https://wwwn.cdc.gov/nchs/nhanes/search/DataPage.aspx?Cycle=2017-2018. For S1/S2/S10 text-derived checks, extract the official preprint supplement text using `pdftotext -layout` and supply `--supplement-text`.
3. `python run_all.py nhanes_public_xpts.zip` (optional `--supplement-text supplementary.txt`). This regenerates cohorts, OOF and temporal predictions, model states, secondary/exploratory statistics, and independent checks. Existing outputs are overwritten; run in a fresh directory if preserving published artifacts.
4. Inspect `audit/independent_primary_summary.json`, `audit/all_configurations_summary.json`, `audit/all_paired_comparisons.csv` and the model-specific tables. The aggregate output files here were generated in the independent reconstruction; raw participant files and predictions are intentionally not included in the repository release. The private complete archive separately retains the original source-data ZIP and newly generated predictions/model artifacts.

## Contents

- `cohort/`: source data manifest, data download/cleaning and descriptive/subgroup checks.
- `logistic/`: four primary models, paired bootstrap, cross-fitted coefficient explanation and model verification.
- `secondary/`: elastic-net and XGBoost, ten feature sets each, including fixed-published-hyperparameter diagnostics.
- `audit/`: exploratory logistic models, target metric tables, independent prediction and bootstrap validation, full 30-configuration comparison.
- `weighted/`: Rao–Wu survey bootstrap, linearization, calibration, decision curves, supplementary analyses.
- `posthoc/`: reclassification, threshold classification and waist-to-height-ratio sensitivity analyses.
- [F1b_vs_F1a.csv](F1b_vs_F1a.csv): Aggregate R5 reconstruction comparison of F1b (VAT) and F1a (body fat percentage). Development and validation rows report cohort sizes, events, delta AUC and Brier score reduction with bounds; these are not individual-level raw data.
The newly generated artifacts are distinguished from the published analysis throughout; published manuscripts, personal contact details and raw participant-level files are not intended for sharing by this repository.

- [F1b_vs_F1a.csv](F1b_vs_F1a.csv): aggregate direct comparison of F1b (visceral adipose tissue, VAT) versus F1a (body fat percentage, BF%) in the R5 reconstruction. The development and validation rows report cohort size, events, delta AUC and Brier score reduction with lower and
