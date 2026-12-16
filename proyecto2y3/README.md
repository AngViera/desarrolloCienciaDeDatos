# Proyectos 2 y 3 — Preparación y modelado (RA2/RA3)
Universidad del Valle · Grupo 5

## Continuidad
El Proyecto 1 define el reporte vial y la dimensión de gravedad. Aquí se usa el mismo CSV original, se excluyen los reportes negativos y se construye la clasificación de siniestros confirmados: solo daños frente a lesionados o fallecidos. También se estudia la gravedad multiclase y la segmentación de intersecciones.

## Reproducción
Instalar las dependencias desde la raíz con `python -m pip install -r requirements.txt`. Colocar el CSV en `datos/siniestralidad_2016_2024.csv` o configurar `DATA_PATH`. Abrir Jupyter desde esta carpeta.

1. `fase_a_eda.ipynb`: análisis exploratorio y visualizaciones.
2. `fase_b_limpieza.ipynb`: limpieza y exportación de `datos_limpios.parquet`.
3. `fase_c_modelos.ipynb`: modelos, métricas, multiclase y agrupación.

Las tablas CSV corresponden a la entrega original (evaluación en test 80/20). No son métricas CV del P4. Se conserva la metodología histórica, incluido el preprocesamiento previo a la CV de 3 folds; el P4 vuelve al CSV para ajustar las transformaciones dentro de cada fold. Se conservan los archivos originales completos de la entrega calificada, incluyendo las salidas de los notebooks, las figuras, los PDF, la presentación y el parquet. La ejecución completa de estos notebooks en el nuevo entorno aún no se ha certificado; requiere PyArrow y el CSV.
