# CONCEIVE — Run conceive_20260623T023947Z

**Author:** Olivier Ami
**Generated:** 2026-06-23T02:42:55.405724Z
**GPU:** NVIDIA RTX PRO 6000 Blackwell Server Edition (blackwell)
**Dataset size:** 200,000 synthetic cycles (calibrated)

## Validation metrics (top model)

| model              |    auroc |    auprc |    brier |   auroc_ci95_lo |   auroc_ci95_hi |    time_s |       ici |
|:-------------------|---------:|---------:|---------:|----------------:|----------------:|----------:|----------:|
| catboost           | 0.714337 | 0.614724 | 0.207874 |        0.707517 |        0.720492 |  16.976   | 0.0145977 |
| xgboost            | 0.713859 | 0.614456 | 0.208041 |        0.706873 |        0.720122 |   2.15725 | 0.0132462 |
| elasticnet         | 0.71357  | 0.614627 | 0.208124 |        0.70646  |        0.719601 |  13.2347  | 0.0152122 |
| jepa_frozen_logreg | 0.712362 | 0.612714 | 0.208462 |        0.705345 |        0.718685 | nan       | 0.014996  |
| lightgbm           | 0.705937 | 0.60341  | 0.210679 |        0.699175 |        0.712467 |   6.1689  | 0.0163721 |

## LOCO mean AUROC

0.704 (sd 0.011)

> JEPA results are exploratory (H5). Confirmatory hypotheses rest on the supervised tier.
