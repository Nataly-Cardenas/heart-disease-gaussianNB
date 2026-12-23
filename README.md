# Clasificación de enfermedad cardíaca con Naive Bayes Gaussiano

<details>
<summary><b>🇬🇧 Read in English</b></summary>
<br>

**Heart Disease Classification with Gaussian Naive Bayes**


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

> **Important:** This is an academic exercise and **not a clinical diagnostic tool**.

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

**Steps:** Cleveland data (303 patients) → exploratory analysis → stratified 80/20 split → imputation and one-hot → GaussianNB → 5-fold cross-validation → evaluation on test → interpretation by variable.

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

</details>

<details open>
<summary><b>🇪🇸 Español</b></summary>
<br>

<p align="center">
  <a href="https://nataly-cardenas.github.io/heart-disease-gaussianNB/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/heart-disease.svg" width="100%" alt="Enfermedad cardíaca con Naive Bayes Gaussiano"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/heart-disease-gaussianNB/"><img src="https://img.shields.io/badge/Ver%20proyecto%20publicado-2044FA?style=for-the-badge&logo=jupyter&logoColor=white" alt="Ver proyecto publicado"/></a>
  <img src="https://img.shields.io/badge/Python%203-0601AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3"/>
  <img src="https://img.shields.io/badge/scikit--learn%201.6-0601AB?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn 1.6"/>
  <a href="https://archive.ics.uci.edu/dataset/45/heart+disease"><img src="https://img.shields.io/badge/Datos%20UCI-776EFE?style=for-the-badge" alt="Datos UCI"/></a>
</p>

Proyecto de clasificación binaria que predice la presencia o ausencia de
enfermedad cardíaca a partir de **13 indicadores clínicos**, con un Pipeline de
scikit-learn y `GaussianNB`. Incluye preprocesamiento, validación cruzada,
evaluación en datos de prueba y un análisis de cuánta evidencia aporta cada
variable al modelo.

> **Importante:** Es un ejercicio académico y **no es una herramienta de diagnóstico clínico**.

## Resultados

Medidos en 61 pacientes de prueba que el modelo no vio al entrenar:

| Accuracy | Precision | Recall | F1-score | AUC |
|:---:|:---:|:---:|:---:|:---:|
| 0.738 | 0.658 | **0.893** | 0.758 | **0.847** |

**Matriz de confusión**

| | Predicho: ausencia | Predicho: presencia |
|---|:---:|:---:|
| **Real: ausencia** | 20 | 13 |
| **Real: presencia** | 3 | **25** |

El modelo detectó 25 de los 28 pacientes con enfermedad. A cambio, dio 13 falsas
alarmas. La validación cruzada sobre entrenamiento dio una accuracy media de
0.740 (desviación estándar 0.036), muy cercana a la de prueba.

## Datos

- **Fuente:** [Heart Disease, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)
- **Subconjunto:** Cleveland, con 303 pacientes y 13 predictores.
- **Variable objetivo:** `target` (0 = ausencia, 1 = presencia), construida a
  partir del diagnóstico original `num` (valores 1 a 4 agrupados como presencia).

## Metodología

```mermaid
flowchart LR
    A[Datos de Cleveland<br/>303 pacientes] --> B[Análisis<br/>exploratorio]
    B --> C[División<br/>estratificada 80/20]
    C --> D[Imputación y<br/>one-hot]
    D --> E[GaussianNB]
    E --> F[Validación cruzada<br/>5 particiones]
    F --> G[Evaluación<br/>en prueba]
    G --> H[Interpretación<br/>por variable]
```

1. **Análisis exploratorio:** tipos de datos, valores faltantes, duplicados,
   estadísticos descriptivos y distribución del diagnóstico.
2. **Preprocesamiento:** imputación (mediana en numéricas, moda en categóricas)
   y codificación one-hot de variables categóricas, integrados en un
   `ColumnTransformer`.
3. **Modelo:** Pipeline con `GaussianNB`. Las transformaciones se ajustan solo
   con datos de entrenamiento, para evitar fuga de información.
4. **Validación:** división estratificada 80/20 y validación cruzada
   estratificada de 5 particiones sobre entrenamiento.
5. **Evaluación:** matriz de confusión, accuracy, precision, recall, F1,
   curva ROC y AUC.
6. **Interpretación:** descomposición de las log-odds por variable y análisis
   de las densidades gaussianas aprendidas.

## Limitaciones

- El modelo supone independencia condicional entre variables y distribuciones
  gaussianas, que no se cumplen del todo en indicadores categóricos.
- La muestra es pequeña y de un solo centro, por lo que no se puede afirmar
  que el rendimiento se mantenga en otras poblaciones.

## Cómo ejecutarlo

```bash
git clone https://github.com/Nataly-Cardenas/heart-disease-gaussianNB.git
cd heart-disease-gaussianNB
pip install -r requirements.txt jupyter
```

Abre `proyecto.ipynb` y ejecuta todas las celdas.

## Estructura del repositorio

```text
├── proyecto.ipynb          # Notebook principal con todo el análisis
├── heart+disease/          # Datos originales de UCI
├── requirements.txt        # Versiones usadas en el análisis
├── requirements-book.txt   # Dependencias para construir el libro
├── myst.yml                # Configuración del libro publicado
└── README.md
```

## Autora

**Nátaly Cárdenas Izáquita** · [GitHub](https://github.com/Nataly-Cardenas) · [LinkedIn](https://www.linkedin.com/in/n%C3%A1taly-c%C3%A1rdenas-iz%C3%A1quita)

</details>
