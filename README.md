# Food Delivery ETA Regression — LDS7003M Component 2

Group presentation code file for **LDS7003M Artificial Intelligence and Machine Learning (Level 7)**.

**Group:** A03 — Mounica Gollen (250322385), Keerthana Donthi (250200957), Pavani Kotagiri (260006220), Pragathi Muddana (260014029)  
**Assessment:** Component 2 — Group Presentation (40%, 15 minutes)  
**Deadline:** 17 December 2026, 12:00 noon (Moodle) — presentations on campus 15–17 December 2026

## What this repository contains

| File | Purpose |
|---|---|
| `food_delivery_eta_regression.ipynb` | The coding file: dataset justification, EDA, cleaning, feature engineering, leakage control, six regression models with 5-fold CV, RFE/RFECV, GridSearchCV, diagnostics, domain and ethical analysis, and the numbers used in the presentation. |
| `README.md` | This run guide. |
| `requirements.txt` | Python packages used. |
| `food_delivery_orders_dataset.csv` | Local copy of the dataset. If absent, the notebook tries `kagglehub`. |
| `presentation/LDS7003M_GroupA03_Mounica_Gollen.pptx` | Personalised 18-slide deck for Mounica, in the sample-ppt2 visual style, with speaker notes, fade transitions and five-step builds. Slides 1–17 are shared, slide 18 is her own contribution. |
| `presentation/LDS7003M_GroupA03_Keerthana_Donthi.pptx` | The same deck with Keerthana's contribution on slide 18. |
| `presentation/LDS7003M_GroupA03_Pavani_Kotagiri.pptx` | The same deck with Pavani's contribution on slide 18. |
| `presentation/LDS7003M_GroupA03_Pragathi_Muddana.pptx` | The same deck with Pragathi's contribution on slide 18. |
| `presentation/LDS7003M_GroupA03_Group_Master.pptx` | Single group deck for the live talk. Slides 1–17 are shared, slide 18 lists what each member delivered. |


## Dataset

- **Name:** Food Delivery Orders & ETA Logistics Dataset
- **Source:** Kaggle — https://www.kaggle.com/datasets/razanihababdellatif/food-delivery-orders-and-eta-logistics-dataset
- **Author:** Razan Ihab
- **Last updated:** 15 August 2026 (within the brief's three-year window)
- **Licence:** CC BY 4.0 — attribution required
- **Shape:** 50,000 orders × 37 columns, of which 49,132 rows have a valid delivery-time label
- **Target:** `actual_delivery_time_minutes` (continuous regression target)
- **Coverage:** 1–30 October 2025, four cities

The data is presented by the publisher as a mathematically consistent playground and is likely **synthetic/simulated**. This is stated as a limitation in the notebook and must not be described as a live operator extract.

## How to run

1. Install Python 3.10+ and the packages in `requirements.txt`:
   `pip install -r requirements.txt`
2. Download `food_delivery_orders_dataset.csv` from the Kaggle URL above and place it next to the notebook. Alternatively set `CONFIG["DATA_PATH"]` in Section 0.
3. Open the notebook and choose **Run All**. It is designed to run top to bottom.
4. For a quick dry run, set the environment variable `ETA_FAST=1` before launching Jupyter. Use `ETA_FAST=0` for the final evidence.
5. Read the final results from **Section 14** and the slide-ready table in **Section 14.1**. Do not copy numbers by hand from an earlier run.

**Runtime.** A full run is heavier than a demo: all six models are compared by five-fold CV on one common 15,000-order training sample, and GridSearchCV runs on the same sample. The submitted run took **about 19 minutes** on the test laptop (Windows, Python 3.14, `ETA_FAST=0`). `ETA_FAST=1` reduces this to a few minutes. Record the actual time from your own machine if it differs.

**Reproducibility contract.** `SEED = 42`, an 80/20 train–test split made before preprocessing, all imputation/scaling/one-hot vocabulary fitted inside the CV pipeline, the same shuffled 5 folds for every model, and the best model selected on cross-validated RMSE only. The test set is used once for the final estimate.

## Results (full run, `ETA_FAST=0`)

| Metric | Value |
|---|---|
| Best model (selected on CV RMSE) | Gradient Boosting |
| CV RMSE, six-model comparison on a common 15,000-order sample | 3.05 min |
| CV RMSE, final 17-input model, all training rows | 2.87 min |
| Test RMSE | 2.81 min |
| Test MAE | 2.16 min |
| Test R² | 0.964 |
| Test MAPE | 7.0% |
| Mean-predictor baseline RMSE | 14.85 min |
| Improvement over baseline | 81.1% lower RMSE |
| Predictions within ±5 min | 93.6% |
| RFECV features kept | 26 of 61 operational inputs |
| Final model inputs after manual pruning | 17 |
| Best model without the platform quote | CV 2.93 min (full 61-input set), test 2.84 min |

The quote-ablation result is deliberately reported: removing `estimated_delivery_time_minutes` does not hurt CV or test RMSE, because the quote is highly collinear with distance, traffic and preparation time. The honest claim is that the underlying operational drivers carry the skill, not that the quote is an independent cause. The quote is therefore dropped from the final 17-input model.

## Leakage policy

A feature is allowed only if its value would be known when the ETA is issued. `actual_delivery_time_minutes` is the target. `late_delivery`, `customer_rating`, `tip_amount`, `order_status` and `cancellation_reason` are removed as post-outcome fields. IDs and the high-cardinality `delivery_area` are removed for privacy and generalisation. `estimated_delivery_time_minutes` is a legitimate pre-delivery quote, but Section 11.0 shows that dropping it costs no accuracy, so the final 17-input model excludes it. `restaurant_preparation_time_minutes` is kept because it is a genuine pre-delivery driver.

## Submission checklist

- [ ] Slide pack submitted individually on Moodle by 17 December 2026, 12:00. Each member uploads the file with their own name in it.
- [ ] Individual contribution slide at the end of each deck, unique to that student (content in `presentation/INDIVIDUAL_CONTRIBUTIONS.md`).
- [ ] Coding file (`.ipynb`) uploaded with the slides.
- [ ] Repository link added to the slide pack before submission (the local folder is not yet a git repository, so this is the one open brief item).
- [ ] Dataset link, CC BY 4.0 licence and attribution included (Section 1.1 and Section 15).
- [ ] AI-use disclosure completed honestly, if the module requires a separate form.
- [ ] Presentation delivered on campus, 15–17 December 2026.
- [ ] Every member can answer questions on any section, not only their own. Rehearse with `VIVA_QA.md`, and read `IMPLEMENTATION_ALIGNMENT.md` for the taught-versus-independent split.

## AI use

AI tools may support planning, learning, editing and debugging, but must not produce the final code, pipeline, results or analysis. Complete the disclosure table in Section 15.6 and keep evidence of prompts, checks and rewrites. Do not claim work you cannot explain or defend in the viva.

## References

See Section 15 of the notebook for Harvard-style references, including the dataset citation:

> Ihab, R. (2026) *Food Delivery Orders & ETA Logistics Dataset*. Kaggle. Available at: https://www.kaggle.com/datasets/razanihababdellatif/food-delivery-orders-and-eta-logistics-dataset (Accessed: 2 December 2026). Licence: CC BY 4.0.
