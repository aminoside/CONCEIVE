# CONCEIVE — Run conceive_20260623T021315Z

**Author:** Olivier Ami
**Generated:** 2026-06-23T02:15:36.831196Z
**GPU:** NVIDIA RTX PRO 6000 Blackwell Server Edition (blackwell)
**Dataset size:** 200,000 synthetic cycles (calibrated)

## Validation metrics (top model)

| model              |    auroc |    auprc |    brier |     time_s |       ici |
|:-------------------|---------:|---------:|---------:|-----------:|----------:|
| elasticnet         | 0.699283 | 0.618485 | 0.21472  |   8.04394  | 0.0129172 |
| catboost           | 0.699152 | 0.617948 | 0.214838 |  15.2329   | 0.0160914 |
| xgboost            | 0.698651 | 0.616825 | 0.21502  |   0.997634 | 0.0159234 |
| jepa_frozen_logreg | 0.697708 | 0.616077 | 0.215205 | nan        | 0.0134404 |
| lightgbm           | 0.690805 | 0.607285 | 0.217568 |   5.24818  | 0.0177309 |

## LOCO mean AUROC

0.691 (sd 0.011)

> JEPA results are exploratory (H5). Confirmatory hypotheses rest on the supervised tier.
