# Clasificación de enfermedad cardíaca con Naive Bayes Gaussiano

Proyecto de clasificación binaria que predice la presencia o ausencia de
enfermedad cardíaca a partir de 13 indicadores clínicos, usando un Pipeline de
scikit-learn con `GaussianNB`. Incluye preprocesamiento, validación cruzada,
evaluación en datos de prueba y un análisis de cómo cada variable aporta
evidencia al modelo.

 **Ver el proyecto publicado:** https://nataly-cardenas.github.io/heart-disease-gaussianNB/

## Datos

- **Fuente:** [Heart Disease, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease)
- **Subconjunto:** Cleveland, con 303 pacientes y 13 predictores.
- **Variable objetivo:** `target` (0 = ausencia, 1 = presencia), construida a
  partir del diagnóstico original `num` (valores 1 a 4 agrupados como presencia).

## Metodología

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

## Resultados (muestra de prueba, 61 pacientes)

| Métrica | Valor |
|---|---|
| Accuracy | 0.738 |
| Precision | 0.658 |
| Recall | 0.893 |
| F1-score | 0.758 |
| AUC | 0.847 |

La validación cruzada sobre entrenamiento dio una accuracy media de 0.740
(desviación estándar 0.036). El modelo detectó 25 de 28 pacientes con
enfermedad, con 3 falsos negativos y 13 falsos positivos.

## Limitaciones

- El modelo supone independencia condicional entre variables y distribuciones
  gaussianas, que no se cumplen del todo en indicadores categóricos.
- La muestra es pequeña y de un solo centro, por lo que no se puede afirmar
  que el rendimiento se mantenga en otras poblaciones.
- Es un ejercicio académico y **no es una herramienta de diagnóstico clínico**.

## Estructura del repositorio

```
├── proyecto.ipynb        # Notebook principal con todo el análisis
├── heart+disease/        # Datos originales de UCI
└── README.md
```

## Cómo ejecutarlo

1. Clona el repositorio:
```bash
   git clone https://github.com/Nataly-Cardenas/heart-disease-gaussian-naive-bayes.git
   cd heart-disease-gaussian-naive-bayes
```
2. Instala las dependencias (versiones usadas en el proyecto):
```bash
   pip install numpy==2.0.2 pandas==2.3.3 scikit-learn==1.6.1 matplotlib==3.9.4 jupyter
```
3. Abre `proyecto.ipynb` y ejecuta todas las celdas.

## Autora

Nátaly Cárdenas Izáquita
