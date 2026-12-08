📊 Análisis de clientes y comportamiento de uso – ConnectaTel

🎯 Objetivo del proyecto

El objetivo de este proyecto es analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, mediante el uso de herramientas de análisis de datos con Python.

A través de la exploración y limpieza de datos, se busca identificar patrones de consumo de los servicios de llamadas y mensajes, analizar las características de los clientes, detectar comportamientos atípicos y construir segmentos de usuarios según su edad y nivel de uso.

Los resultados permiten obtener información útil para comprender el comportamiento de los clientes, identificar oportunidades comerciales y proponer mejoras en los planes de servicios ofrecidos por la empresa.

📁 Datasets utilizados

Para desarrollar el análisis se utilizaron tres conjuntos de datos en formato CSV:

Dataset

Descripción

plans.csv

Contiene información de los planes disponibles, incluyendo precios, minutos y GB incluidos, así como costos adicionales.

users_latam.csv

Contiene información de los clientes, como edad, ciudad, fecha de registro, plan contratado y fecha de cancelación.

usage.csv

Contiene los registros de uso de los servicios, incluyendo llamadas, mensajes, duración y fechas de actividad.

🔎 Etapas del análisis

El proyecto se desarrolló mediante las siguientes etapas:

1. Exploración inicial de los datos

Carga de los tres datasets utilizando Pandas.

Revisión de dimensiones, columnas y tipos de datos.

Inspección de los primeros registros.

2. Identificación de problemas de calidad

Detección y análisis de valores nulos.

Identificación de valores inválidos y datos atípicos.

Revisión de valores inconsistentes y fechas fuera del periodo de análisis.

3. Limpieza y preparación de datos

Corrección de valores sentinel, como -999 en la columna de edad.

Sustitución de valores desconocidos en la columna de ciudad.

Identificación y tratamiento de fechas fuera de rango.

Evaluación de valores faltantes en los registros de llamadas y mensajes.

4. Análisis estadístico por usuario

Agrupación de registros de uso por usuario.

Cálculo de la cantidad total de mensajes.

Cálculo de la cantidad total de llamadas.

Cálculo de los minutos totales de llamadas.

Integración de las métricas de uso con la información de los clientes.

5. Visualización y detección de valores atípicos

Elaboración de histogramas para analizar las distribuciones de edad y consumo.

Comparación del comportamiento según el plan contratado.

Construcción de diagramas de caja (boxplots).

Identificación de valores atípicos mediante el método IQR.

6. Segmentación de clientes
Se construyeron dos clasificaciones:

Por nivel de uso: Bajo uso, Uso medio y Alto uso.

Por edad: Jóvenes, Adultos y Adultos mayores.

Posteriormente, se visualizaron las distribuciones de los segmentos identificados.

7. Análisis ejecutivo y recomendaciones

Interpretación de los principales hallazgos.

Identificación de segmentos de clientes relevantes.

Análisis de patrones de consumo.

Propuestas de estrategias comerciales y posibles mejoras en los planes de ConnectaTel.

🛠️ Herramientas y tecnologías

Python: lenguaje de programación utilizado para el análisis.

Pandas: manipulación, limpieza y análisis de datos.

Seaborn: elaboración de visualizaciones estadísticas.

Matplotlib: creación y personalización de gráficos.

Google Colab / Jupyter Notebook: entorno de ejecución del proyecto.

GitHub: almacenamiento y documentación del proyecto.

▶️ Cómo ejecutar el proyecto

Puedes reproducir el análisis utilizando Google Colab siguiendo estos pasos:

Clona o descarga este repositorio desde GitHub.

Descarga el notebook S7 Version-Estudiante-Project-ConnectaTel.ipynb.

Abre Google Colab.

Selecciona Archivo → Subir notebook y carga el archivo descargado.

Sube los tres archivos CSV (plans.csv, users_latam.csv y usage.csv) al entorno de ejecución.

Verifica que las rutas de los archivos coincidan con las utilizadas en el notebook (/datasets/) y ajústalas si es necesario.

Ejecuta las celdas en orden, desde el inicio hasta el final, para reproducir el análisis.

📌 Guía de reproducción

Para obtener los mismos resultados es importante:

Utilizar los tres datasets originales.

Mantener los nombres de las columnas y archivos.

Ejecutar las etapas de exploración, limpieza y preparación antes de realizar las agrupaciones y visualizaciones.

Respetar los criterios de segmentación definidos en el notebook.

Ejecutar las celdas en orden para asegurar que todas las transformaciones se apliquen correctamente.

📈 Resultados esperados

Al finalizar el proyecto se obtiene:

Una visión general de la calidad y estructura de los datos.

Un perfil estadístico de los clientes.

Métricas de consumo de llamadas y mensajes por usuario.

Visualizaciones de las distribuciones y valores atípicos.

Segmentación de clientes por edad y nivel de uso.

Insights y recomendaciones para apoyar la toma de decisiones comerciales.

👩‍💻 Autora

Proyecto desarrollado como parte de mi formación en análisis de datos, aplicando herramientas de Python para la exploración, limpieza, análisis y visualización de información.

Repositorio: https://colab.research.google.com/github/citlali-ach/Poryecto-Sprint-7/blob/main/S7%20Version-Estudiante-Project-ConnectaTel.ipynb
