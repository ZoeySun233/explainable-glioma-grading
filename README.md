# Explainable Glioma Grading with Machine Learning

An end-to-end machine learning project for distinguishing lower-grade glioma (LGG) from glioblastoma (GBM) using clinical characteristics and gene mutation profiles. The workflow explores whether a smaller molecular feature panel can maintain predictive performance while reducing the number of gene features required.

## Dataset

- [UCI Glioma Grading Clinical and Mutation Features](https://archive.ics.uci.edu/dataset/759/glioma+grading+clinical+and+mutation+features+dataset) (ID: 759)
- 839 observations: 487 LGG and 352 GBM
- 23 predictors: age at diagnosis, gender, race, and 20 gene mutation features
- Binary target: LGG (0) and GBM (1)

The notebook retrieves the public dataset directly through `ucimlrepo`. No local dataset is required.

## Methodology

1. **Data inspection and EDA:** data quality, class balance, demographic distributions and gene mutation prevalence.
2. **Preprocessing:** imputation, numerical standardisation and categorical encoding within scikit-learn pipelines.
3. **Model selection:** logistic regression and random forest with balanced class weights, stratified 10-fold cross-validation and grid search; ROC-AUC is the primary selection metric.
4. **Gene subset selection:** mutual information ranking within CV training folds and the one-standard-error rule to select a smaller gene panel.
5. **Threshold selection:** maximise balanced accuracy using out-of-fold predictions from the training set.
6. **Evaluation:** assess performance on a stratified held-out 20% test set (168 observations), including exploratory demographic subgroup analysis.
7. **Interpretability:** use SHAP for global feature importance and individual prediction explanations.

## Key Results

Random forest was selected based on full-feature cross-validation ROC-AUC (0.920 versus 0.918 for logistic regression). The reduced model retained 10 of 20 gene mutation features alongside all three clinical predictors.

| Metric | Reduced-model test performance |
| --- | ---: |
| ROC-AUC | 0.923 |
| Average precision | ~0.88 |
| Accuracy | 0.863 |
| Balanced accuracy | 0.872 |
| GBM sensitivity | 0.929 |
| LGG specificity | 0.816 |
| GBM precision | 0.783 |
| GBM F1 score | 0.850 |
| Brier score | 0.105 |
| Classification threshold (training-selected) | 0.478 |

The full-feature reference model also achieved a test ROC-AUC of 0.923 (rounded). This suggests that reducing the number of gene features by 50% maintained comparable discrimination on this test split. Gene count is a proxy for testing burden, not a measured reduction in monetary cost.

**Selected genes:** IDH1, PTEN, CIC, ATRX, NOTCH1, FUBP1, EGFR, RB1, IDH2 and TP53.

**SHAP findings:** IDH1 was the most influential predictive feature, followed by age at diagnosis. These are model-based associations, not evidence of causality.

## Getting Started

Open `ML.ipynb` in Google Colab or Jupyter Notebook and run the cells sequentially. The notebook includes installation commands for the following pinned dependencies:

```bash
pip install ucimlrepo==0.0.7 shap==0.48.0 seaborn==0.13.2 joblib==1.5.1 scikit-learn==1.6.1
```

The workflow also uses NumPy, pandas and Matplotlib. Internet access is required to retrieve the UCI dataset. The random seed is fixed at 42.

Running the notebook generates figures, evaluation tables, a trained model and a report in `artifacts/` (or `/content/artifacts` in Colab). These generated files are not required to run the project. Patient-level prediction exports and individual explanations should not be redistributed unnecessarily.

## Limitations

- Results come from one dataset and one held-out split; external validation is needed.
- The full model, hyperparameter, subset-size and threshold selection workflow is not fully nested.
- Small demographic subgroups limit conclusions about fairness.
- Probability calibration was not formally assessed beyond the Brier score.
- The number of retained genes is a proxy for cost; actual molecular testing costs were not evaluated.

This project is intended for educational and research purposes, not clinical diagnosis or deployment.

## Reference

Tasci, E., Zhuge, Y., Kaur, H., Camphausen, K., & Krauze, A. V. (2022). Hierarchical voting-based feature selection and ensemble learning model scheme for glioma grading with clinical and molecular characteristics. *International Journal of Molecular Sciences, 23*(22), 14155.

Dataset DOI: [10.24432/C5R62J](https://doi.org/10.24432/C5R62J).
