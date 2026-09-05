# Clasificación de enfermedades cardíacas con GaussianNB

[Leer el Jupyter Book](https://nataly-cardenas.github.io/clasificacion-cardiaca-bayes/) · [Abrir el notebook](proyecto.ipynb)

Proyecto de clasificación binaria sobre los 303 pacientes del subconjunto Cleveland de Heart Disease UCI. El notebook integra preprocesamiento y GaussianNB mediante un Pipeline de scikit-learn.

## Contenido

El libro presenta las cinco secciones del notebook:

1. Carga y análisis exploratorio del dataset.
2. Preprocesamiento y codificación.
3. Definición del Pipeline con GaussianNB.
4. Evaluación de resultados y visualizaciones.
5. Reflexión crítica y conclusiones.

`proyecto.ipynb` es la fuente del libro y conserva las salidas de las celdas y los gráficos. La construcción del sitio utiliza esas salidas guardadas, sin volver a entrenar el modelo.

## Construcción del Jupyter Book

En un entorno Python 3.12 con Node.js 24 disponible:

```bash
python -m pip install -r requirements-book.txt
jupyter book build --html
```

El sitio se genera en `_build/html`. Para consultar una vista previa local:

```bash
jupyter book start
```

## Publicación en GitHub Pages

El flujo `.github/workflows/book.yml` construye y publica el libro después de cada cambio en la rama `main`. En la configuración del repositorio, GitHub Pages debe tener seleccionada la fuente **GitHub Actions**. El flujo calcula la ruta base del sitio a partir de esa configuración.

## Ejecución del análisis

```bash
python -m pip install -r requirements.txt jupyterlab
jupyter lab proyecto.ipynb
```

La ejecución se realiza desde la raíz del repositorio, conservando la carpeta `heart+disease`. Después de modificar el análisis, se ejecutan las celdas en orden y se guarda el notebook con sus resultados antes de reconstruir el libro.

## Datos

Fuente: [Heart Disease, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease).

Se incluyen únicamente `processed.cleveland.data`, la descripción original `heart-disease.names` y el aviso `WARNING`. El archivo procesado contiene 303 registros y 14 columnas, incluido el diagnóstico. El responsable del conjunto Cleveland identificado en su documentación es Robert Detrano.

El análisis es académico. Sus resultados no establecen validez clínica ni sustituyen el juicio profesional.
