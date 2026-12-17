# Proyecto 4 — Siniestralidad vial en Cali
Universidad del Valle · Grupo 5 | CRISP-DM | revisión 16 de diciembre de 2026

## Reproducción
1. Usar Python 3.12 de 64 bits. Activar el entorno virtual del repositorio o crear uno nuevo.
2. Instalar `python -m pip install -r requirements.txt`.
3. Extraer el ZIP dentro de la carpeta proyecto4 del repositorio. Ubicar el CSV original en datos/siniestralidad_2016_2024.csv (carpeta hermana de proyecto4). Alternativamente, definir la variable DATA_PATH con su ruta absoluta.
4. Abrir notebook_final.ipynb en Jupyter o VS Code, seleccionar el kernel Python 3.12 y ejecutar Restart & Run All. Puede tardar varios minutos por el Grid Search anidado.
5. El notebook crea resultados_p4/ con métricas agregadas, gráficos y resultados de la grilla.

No se incluye el CSV crudo: usar el mismo archivo suministrado al grupo, con 371003 reportes. Fuente: https://datos.cali.gov.co/dataset/reporte-de-accidentes-segun-tipo-ano-2018-al-2020 (el recurso actual se llama Siniestralidad_2016_2024.csv). No se requiere PostgreSQL para P4; la continuidad se garantiza por la misma fuente y reglas de inclusión y normalización del P1/P2/P3. La ejecución de todas las celdas de código, concatenadas en orden, fue comprobada en Python 3.12 con scikit-learn 1.8.0; confirmar en Jupyter local antes de entregar.

## Protocolo
- Población 124889 siniestros confirmados: 74029 solo daños, 50860 con víctimas.
- Desarrollo/prueba estratificados (80/20), semilla 42. CV externa de 5 folds, Grid Search interno de 5 folds para el árbol; las métricas externas comparan modelos.
- Pipeline con imputación, indicadores de nulos, escalado, codificación y estimación. No se emplean el parquet histórico, texto del resultado, identificador, clínica o frecuencia histórica global.
- La familia del modelo se selecciona solo con CV del conjunto de desarrollo. Se evalúan disparidades de error por actor y periodo. La prueba temporal es exploratoria y no una validación prospectiva independiente.
- Uso académico retrospectivo; no desplegar para decisiones en vivo sin validación prospectiva y verificación de disponibilidad de predictores.

Resultados de referencia: árbol max_depth=12, min_samples_leaf=100; CV F1 0.7461 ± 0.0019; test F1 0.7492, ROC-AUC 0.8641. La ejecución en otro computador puede variar levemente por dependencias y hardware; tiempo de ajuste no es comparable entre equipos.
