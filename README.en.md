# Heart Disease Classification with Gaussian Naive Bayes

[Español](README.md) · **English**

<p align="center">
  <a href="https://nataly-cardenas.github.io/heart-disease-gaussianNB/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/heart-disease-en.svg" width="100%" alt="Heart disease with Gaussian Naive Bayes"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/heart-disease-gaussianNB/"><img src="https://img.shields.io/badge/View%20published%20project-2044FA?style=for-the-badge&logo=jupyter&logoColor=white" alt="View published project"/></a>
  <img src="https://img.shields.io/badge/Python%203-0601AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3"/>
  <img src="https://img.shields.io/badge/scikit--learn%201.6-0601AB?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn 1.6"/>
  <a href="https://archive.ics.uci.edu/dataset/45/heart+disease"><img src="https://img.shields.io/badge/UCI%20data-776EFE?style=for-the-badge" alt="UCI data"/></a>
</p>

Binary classification project that predicts the presence or absence of heart
disease from **13 clinical indicators**, using a scikit-learn Pipeline with
`GaussianNB`. It covers preprocessing, cross-validation, evaluation on test data
and an analysis of how much evidence each variable contributes to the model.

*The notebook and the published book are in Spanish.*

> [!IMPORTANT]
> This is an academic exercise and **not a clinical diagnostic tool**.

## Results

Measured on 61 test patients the model did not see during training:

| Accuracy | Precision | Recall | F1-score | AUC |
|:---:|:---:|:---:|:---:|:---:|
| 0.738 | 0.658 | **0.893** | 0.758 | **0.847** |

**Confusion matrix**

| | Predicted: absence | Predicted: presence |
|---|:---:|:---:|
| **Actual: absence** | 20 | 13 |
| **Actual: presence** | 3 | **25** |

The model detected 25 of the 28 patients with the disease. In exchange, it raised
13 false alarms. Cross-validation on the training set gave a mean accuracy of
0.740 (standard deviation 0.036), very close to the test result.

## Data

- **Source:** [Heart Disease, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)
- **Subset:** Cleveland, with 303 patients and 13 predictors.
- **Target variable:** `target` (0 = absence, 1 = presence), built from the
  original `num` diagnosis (values 1 to 4 grouped as presence).

## Methodology

```mermaid
flowchart LR
    A[Cleveland data<br/>303 patients] --> B[Exploratory<br/>analysis]
    B --> C[Stratified<br/>80/20 split]
    C --> D[Imputation and<br/>one-hot]
    D --> E[GaussianNB]
    E --> F[Cross-validation<br/>5 folds]
    F --> G[Test<br/>evaluation]
    G --> H[Per-variable<br/>interpretation]
```

1. **Exploratory analysis:** data types, missing values, duplicates, descriptive
   statistics and distribution of the diagnosis.
2. **Preprocessing:** imputation (median for numeric, mode for categorical) and
   one-hot encoding of categorical variables, combined in a `ColumnTransformer`.
3. **Model:** Pipeline with `GaussianNB`. Transformations are fitted on training
   data only, to avoid data leakage.
4. **Validation:** stratified 80/20 split and stratified 5-fold cross-validation
   on the training set.
5. **Evaluation:** confusion matrix, accuracy, precision, recall, F1, ROC curve
   and AUC.
6. **Interpretation:** log-odds breakdown by variable and analysis of the learned
   Gaussian densities.

## Limitations

- The model assumes conditional independence between variables and Gaussian
  distributions, which do not fully hold for categorical indicators.
- The sample is small and comes from a single center, so the performance cannot
  be assumed to hold in other populations.

## How to run it

```bash
git clone https://github.com/Nataly-Cardenas/heart-disease-gaussianNB.git
cd heart-disease-gaussianNB
pip install -r requirements.txt jupyter
```

Open `proyecto.ipynb` and run all the cells.

## Repository structure

```text
├── proyecto.ipynb          # Main notebook with the full analysis
├── heart+disease/          # Original UCI data
├── requirements.txt        # Versions used in the analysis
├── requirements-book.txt   # Dependencies to build the book
├── myst.yml                # Configuration of the published book
└── README.md
```

## Author

**Nátaly Cárdenas Izáquita** · [GitHub](https://github.com/Nataly-Cardenas) · [LinkedIn](https://www.linkedin.com/in/n%C3%A1taly-c%C3%A1rdenas-iz%C3%A1quita)
