# TFM-stroke-prediction

Trabajo Final de Máster en Bioinformática y Bioestadística - Centro Europeo de Másteres y Posgrados (CEMP) 

*Autora*: María Cristina Ahuja Lara 
*Año*: 2026 

## Descripción del proyecto 
El objetivo de este trabajo es identificar los factores asociados a la presencia de antecedentes de accidente cerebrovascular (ACV) y desarrollar y evaluar diferentes modelos de clasificación mediante técnicas de machine learning, priorizando la identificación de los casos positivos.

## Metodología 
* Análisis exploratorio de los datos
* Análisis estadístico y contrastes de hipótesis
* Preparación y preprocesamiento de los datos
* Selección de características
* Tratamiento del desbalanceo de clases mediante ROS y SMOTENC
* Validación cruzada estratificada
* Optimización de hiperparámetros
* Evaluación e interpretación de los modelos

## Modelos desarrollados
* regresión logística
* árbol de decisión
* Random Forest
* Perceptrón Multicapa (MLP)
* Máquinas de soporte vectorial (SVM)

## Herramientas utilizadas 
* Python
* Jupyter Notebook
* Visual Studio Code
* Pandas
* NumPy
* Seaborn
* SciPy
* Scikit-learn
* Imbalanced-learn

## Conjunto de datos 
El conjunto de datos stroke.csv fue proporcionado por CEMP para el desarrollo del Trabajo Final de Máster y contiene originalmente 5110 observaciones.
El conjunto de datos de referencia se encuentra disponible en Kaggle: 
https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset

El archivo CSV no está incluido en este repositorio. Para reproducir el análisis, es necesario disponer del conjunto de datos y guardarlo con el nombre stroke.csv

## Código

El notebook incluido en este repositorio contiene el código documentado, las gráficas, las tablas y los resultados obtenidos durante el desarrollo del proyecto.

## Instrucciones de ejecución 
## Instrucciones de ejecución

### Requisitos

- Python 3.13.7.
- Visual Studio Code con la extensión de Jupyter o un entorno compatible con Jupyter Notebook.
- Dependencias especificadas en el archivo `requirements.txt`.

### Estructura de carpetas

Organizar los archivos de la siguiente manera:

Proyecto/
├── Data/
│   └── stroke.csv
└── stroke-prediction-tfm/
    ├── README.md
    ├── requirements.txt
    └── TFM María Cristina Ahuja Lara.ipynb

### Ejecución del notebook

1. Descargar el repositorio.
2. Obtener el conjunto de datos y colocarlo en la carpeta `Data` con el nombre `stroke.csv`.
3. Crear y activar un entorno virtual de Python.
4. Desde la carpeta del repositorio, instalar las dependencias mediante el siguiente comando:
    pip install -r requirements.txt
5. Abrir el notebook y seleccionar el entorno de Python correspondiente.
6. Ejecutar todas las celdas de forma secuencial.

El notebook incluye los resultados de ejecución, por lo que también puede consultarse directamente desde GitHub sin necesidad de instalar las dependencias.

## Alcance del estudio

Este proyecto tiene fines académicos y de investigación. Los modelos desarrollados no están validados para su utilización en la práctica clínica.
