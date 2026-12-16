# Proyecto 1 — Bodega de datos (RA1)
Universidad del Valle · Grupo 5

## Ejecución
Instalar dependencias desde la raíz del repositorio. Colocar el CSV original en `datos/siniestralidad_2016_2024.csv`. Abrir Jupyter desde `proyecto1/entrega/` y ejecutar, en este orden:

1. `fase_b_etl.ipynb`: extracción, limpieza, dimensiones, hechos y carga.
2. `fase_c_sql.ipynb`: seis consultas y exportación de conteos anuales.
3. `fase_d_visualizaciones.ipynb`: ocho visualizaciones.

Los notebooks se adaptaron de los originales del ZIP para admitir SQLite (sin servidor adicional) o PostgreSQL. Con PostgreSQL usar una base dedicada, `DATABASE_URL` y `RESET_WAREHOUSE=1` solo cuando se autorice reemplazar las tablas. No publicar la base generada ni el archivo de datos original.

## Validación local
La transformación y carga SQLite, las seis consultas y las ocho visualizaciones se ejecutaron sobre el CSV real. Resultado: 371.003 reportes de entrada, 370.998 hechos limpios y 124.889 siniestros confirmados (74.029 solo daños, 50.860 con lesionados o fallecidos). Se comprobó la igualdad de los conteos anuales con el EDA de P4. PostgreSQL no se ha probado en este entorno.

## Continuidad
La definición de gravedad y los hallazgos sobre vehículos, calendario y cambio de registro fundamentan las variables predictoras de P2/P3 y P4. P4 utiliza el CSV sin imputaciones previas para evitar fuga de información.
