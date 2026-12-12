# Predicting kidney failure from longitudinal pathology data

SIT723 · Machine learning · External validation

These experiments compare how tree-based classifiers perform before and after tuning and adaptation to an external cohort.

## Experiment design

| Stage | Training approach |
| --- | --- |
| Untuned | Fit baseline classifiers on the Australian dataset using default settings |
| Hyperparameter tuned | Optimise the model configuration using the development data |
| Fine-tuned | Adapt a tuned model on 15% of the Japanese dataset and evaluate on the remaining 85% |

## Model families

[Decision trees](Decision%20Tree/) · [Random forests](Random%20Forest/) · [LightGBM](LGBM/) · [XGBoost](XGBoost/)

Start with one family and compare the three training stages. For example, the [XGBoost experiment](XGBoost/XGB-HyperTuned-FineTuned.py) reports ROC-AUC alongside precision, recall, specificity and F1. Keep the external fine-tuning subset separate from the evaluation subset when interpreting results.

## Related publication

*Predicting chronic kidney disease progression using small pathology datasets and explainable machine learning models*. Computer Methods and Programs in Biomedicine Update, 6 (2024), 100160. DOI 10.1016/j.cmpbup.2024.100160.

These coursework experiments and the published study have distinct evaluation protocols.
