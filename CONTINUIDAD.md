# Trazabilidad de P1 a P4

| Etapa | Entrada | Salida | Relación |
|---|---|---|---|
| P1 | CSV original (371003 reportes) | Bodega en estrella (370998 hechos) y conteos por año | Define gravedad y población confirmada |
| P2/P3 | Mismo CSV original | EDA, variables, parquet limpio y modelos históricos | Clasificación binaria y multiclase |
| P4 | Mismo CSV original, sin transformaciones aprendidas previamente | Pipeline, CV, búsqueda y evaluación | Evalúa rigurosamente la misma pregunta binaria |

La población confirmada consta de 124889 registros. De ellos 74029 corresponden a solo daños y 50860 a lesionados o fallecidos. El conteo anual obtenido directamente de la bodega coincide con el EDA de P4 (comprobación local). Los reportes negativos y los no clasificados se excluyen del objetivo predictivo.

El P4 no utiliza datos_limpios.parquet como entrada de aprendizaje porque ese archivo histórico incluye transformaciones ajustadas antes de la nueva validación cruzada. El vínculo entre proyectos se mantiene por el CSV, las reglas de inclusión, la variable objetivo y el análisis de actores viales y calendario. Las métricas anteriores de test no se presentan como nuevas métricas de CV.
