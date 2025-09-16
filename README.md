# Desarrollo de un Modelo de Machine Learning para la Estrategia de Retención y Migración de Clientes de Megaline (proyecto académico)

## Descripción del Proyecto
La compañía de telecomunicaciones **Megaline quiere optimizar sus planes de servicio móvil**. Muchos de sus clientes actuales todavía utilizan planes heredados, y la compañía busca una forma de migrar a los usuarios hacia sus planes más modernos, Smart y Ultra.

Este proyecto se centra en **desarrollar un modelo de aprendizaje automático capaz de predecir el plan de servicio más adecuado (Smart o Ultra) para un cliente**, basándose en su comportamiento mensual. Los datos utilizados provienen de clientes que ya se han cambiado a estos nuevos planes, y la tarea consiste en crear un modelo de clasificación que logre una exactitud superior al 75%.

El modelo final será una herramienta clave para el equipo de marketing, permitiéndoles ofrecer recomendaciones personalizadas y aumentar la tasa de adopción de los nuevos planes.

## Objetivos
Preprocesamiento de datos: Cargar y examinar el dataset de comportamiento de clientes.

**División de datos:** Segmentar los datos en conjuntos de entrenamiento, validación y prueba para un desarrollo y evaluación robustos del modelo.

**Desarrollo de modelos:** Entrenar y evaluar el rendimiento de diferentes modelos de clasificación, como Árboles de Decisión, Bosques Aleatorios y Regresión Logística.

**Ajuste de hiperparámetros:** Optimizar los hiperparámetros de los modelos para maximizar la exactitud.

**Evaluación final:** Probar el mejor modelo en un conjunto de prueba independiente para verificar su rendimiento en datos no vistos.

**Prueba de cordura (Sanity Check):** Comparar el rendimiento del modelo con una línea de base simple (como un modelo que predice la clase mayoritaria) para asegurar que el modelo está aprendiendo de los datos de manera significativa.

## Archivos del Repositorio
**users_behavior.csv:** El dataset original que contiene la información del comportamiento de los clientes.

**proyecto_megaline_clasificacion.ipynb:** El cuaderno de Jupyter que contiene todo el código, el análisis, el desarrollo del modelo y los resultados.

**README.md:** Este archivo, que proporciona una visión general del proyecto.

**requirements.txt:** Un archivo que lista las bibliotecas de Python necesarias para ejecutar el proyecto, lo que facilita la replicación del entorno.

**.gitignore:** Un archivo que le dice a Git qué archivos y carpetas debe ignorar, como el dataset original y los entornos virtuales.

## Tecnologías y Librerías
Este proyecto fue desarrollado utilizando **Python 3.10** y las siguientes bibliotecas principales:

**Pandas:** Para el manejo y manipulación de datos.

**Scikit-learn:** Para el desarrollo de los modelos de clasificación y la evaluación de su rendimiento.

**Matplotlib y Seaborn (Opcional):** Para la visualización de datos y el análisis exploratorio.

## Instalación y Uso
Para replicar este proyecto localmente, sigue estos pasos:

1. Clona el repositorio:

Bash

git clone https://github.com/yeyingz/Megaline-Project.git
Navega al directorio del proyecto:

Bash

cd Megaline-Project
Crea un entorno virtual e instala las dependencias:

Bash

**(Opcional, pero recomendado)**
python -m venv venv
source venv/bin/activate  # En Windows usa `venv\Scripts\activate`

# Instala las bibliotecas necesarias
pip install -r requirements.txt
**Coloca el dataset:**
Asegúrate de tener el archivo users_behavior.csv en una carpeta llamada data dentro del directorio del proyecto.

**Ejecuta el cuaderno:**
Abre proyecto_megaline_clasificacion.ipynb en Jupyter Notebook o JupyterLab y ejecuta las celdas para ver el análisis y los resultados.
