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

## Alcance del estudio

Este proyecto tiene fines académicos y de investigación. Los modelos desarrollados no están validados para su utilización en la práctica clínica.
