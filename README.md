# Predicting body performance grades with Python

Can fitness measurements distinguish four performance grades? For our HAMK Predictive Analytics course, Group 3 compared k-nearest neighbours (kNN) and support vector machines (SVMs) on 13,393 observations from the [Body Performance dataset](https://www.kaggle.com/datasets/kukuroo3/body-performance-data).

## Results

| Model | Reported test accuracy |
| --- | ---: |
| kNN, 25 neighbours | 63.0% |
| Linear SVM, C = 1 | 63.2% |
| RBF SVM, C = 1 | 70.0% |
| Polynomial SVM, C = 1 | 71.8% |
| Polynomial SVM, C = 10 | 72.9% |

The notebooks use the same 80/20 split. The best reported polynomial SVM scored 9.9 percentage points above tuned kNN. Several configurations were compared on the same test split, so an independent evaluation would be needed to estimate performance on new data.

![Decision boundaries for three SVM kernels using flexibility and sit-up count](outputs/svm_decision_boundaries_kernels.png)

The figure uses two features to make the boundaries visible. The table reports results from the full feature set.

## Explore the analysis

- [kNN notebook](notebooks/Assignment1_kNN_Group3.ipynb) — feature scaling, neighbour selection, train/test splits and cross-validation.
- [SVM notebook](notebooks/Assignment2_SVM_Group3.ipynb) — kernel choice, regularisation, training costs and decision boundaries.

## Contributions

This is a HAMK Group 3 project by Sandesh Bishokarma, Rajan Bashyal, Anup Kandel and Sushant Koirala. Sandesh compared SVM kernels and summarised the group’s findings. Rajan implemented the initial SVM experiments and boundary plots, Anup explored applications, and Sushant investigated parameter tuning.

## Run locally

From the repository root, install the dependencies and launch JupyterLab.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open either notebook under `notebooks/` and run the cells in order. Both read the bundled CSV from `data/` and save figures to `outputs/`.
