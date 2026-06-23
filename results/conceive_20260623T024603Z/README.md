# CONCEIVE — Run conceive_20260623T024603Z

**Author:** Olivier Ami
**Generated:** 2026-06-23T02:48:38.210952Z
**GPU:** NVIDIA RTX PRO 6000 Blackwell Server Edition (blackwell)
**Dataset size:** 200,000 synthetic cycles (calibrated)

## Validation metrics (top model)

| model              |    auroc |    auprc |    brier |   auroc_ci95_lo |   auroc_ci95_hi |    time_s |       ici |
|:-------------------|---------:|---------:|---------:|----------------:|----------------:|----------:|----------:|
| catboost           | 0.714336 | 0.614722 | 0.207874 |        0.707515 |        0.720493 |  17.1435  | 0.0146133 |
| xgboost            | 0.713659 | 0.614149 | 0.208097 |        0.706639 |        0.719784 |   2.10848 | 0.0132976 |
| elasticnet         | 0.71357  | 0.614627 | 0.208124 |        0.70646  |        0.719601 |  13.0571  | 0.0152122 |
| jepa_frozen_logreg | 0.712993 | 0.613169 | 0.208289 |        0.705849 |        0.719135 | nan       | 0.0133829 |
| lightgbm           | 0.705937 | 0.60341  | 0.210679 |        0.699175 |        0.712467 |   6.14766 | 0.0163721 |

## LOCO mean AUROC

0.704 (sd 0.011)

> JEPA results are exploratory (H5). Confirmatory hypotheses rest on the supervised tier.
