# Clasificación de enfermedad cardíaca con Naive Bayes Gaussiano

**Español** · [English](README.en.md)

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

> [!IMPORTANT]
> Es un ejercicio académico y **no es una herramienta de diagnóstico clínico**.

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
