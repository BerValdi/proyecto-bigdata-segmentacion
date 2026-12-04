# Proyecto Big Data - Segmentación de Usuarios

Curso: INF3862 - Plataformas Big Data para Data Science

## Objetivo

Diseñar una plataforma de datos que integre información de actividad física de dispositivos wearables con registros de recetas preparadas de Food.com, para analizar y segmentar usuarios según sus patrones de comportamiento.

## Entregas

- E1: Diseño de datos - [Informe PDF](entregas/E1/informe.pdf)
- E2: Ingesta y procesamiento
  - [Informe PDF](entregas/E2/E2_informe_segmentacion_usuarios.pdf)
  - [Notebook GitHub](entregas/E2/E2_segmentacion_usuarios.ipynb)
  - [Notebook Google Colab](https://colab.research.google.com/drive/1dsN3AxGIoycmOXeNvxQv8t6jdl0vuMgc?usp=sharing)
- E3: Datos para ML y arquitectura final (pendiente)

## Tecnologías utilizadas

- Python
- DuckDB
- Pandas
- PyArrow
- Parquet
- Google Colab

## Datos

Los archivos originales se encuentran disponibles en Canvas del curso y no se incluyen en este repositorio.

## Ejecución del proyecto

1. Descargar el archivo datos_proyecto_INF3862.zip desde Canvas.
2. Crear la carpeta Proyecto_INF3862 en Mi unidad de Google Drive.
3. Subir el archivo ZIP a dicha carpeta sin descomprimir.
4. Abrir el notebook de la E2 en Google Colab.
5. Ejecutar las celdas en orden y autorizar la conexión con Google Drive.

El notebook realiza la extracción de los datos, limpieza, transformación, almacenamiento en Parquet, segmentación de usuarios, consultas analíticas y análisis de rendimiento y escalabilidad.

## Resultados principales E2

- 300 usuarios y 315 dispositivos.
- 15.540.132 mediciones originales.
- 15.194.533 mediciones después de la limpieza.
- 22.058 registros de comidas válidos.
- 17.497 registros en la tabla de hechos de actividad diaria.
- Reducción del almacenamiento de un 95,38 % utilizando Parquet frente a CSV.
- Tiempo promedio de consulta: 4,861 segundos en CSV y 0,0616 segundos en Parquet.
