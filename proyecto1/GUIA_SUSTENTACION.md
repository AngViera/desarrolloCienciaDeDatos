# Guía de sustentación P1 — Universidad del Valle, Grupo 5
Revisión posterior a la entrega original. Duración sugerida: 8 minutos. Los resultados corresponden a la ejecución del grupo el 16 de diciembre de 2026.

## Preparar el computador
1. Iniciar PostgreSQL y abrir pgAdmin. Usar exclusivamente la base dedicada bodega_siniestralidad.
2. En PowerShell, desde la raíz del repositorio: `py -3.12 -m venv .venv312`, `.\.venv312\Scripts\Activate.ps1`, `python -m pip install -r requirements.txt`, `python -m pip check`. Si ya existe el entorno, reutilizarlo.
3. Colocar el CSV original en datos/siniestralidad_2016_2024.csv. Configurar .env a partir de .env.example; no mostrar credenciales. RESET_WAREHOUSE=1 autoriza la recarga de las siete tablas en la base dedicada.
4. En VS Code seleccionar el kernel Python 3.12. Ejecutar B, C y D desde proyecto1/entrega. Registrar el kernel con `python -m ipykernel install --user --name siniestralidad --display-name "Python 3.12 - Siniestralidad"` si hace falta.
5. Verificar previamente el tiempo de carga. En la defensa mostrar resultados previamente ejecutados y repetir una consulta corta; no dedicar los 8 minutos a instalar dependencias.

## Guion oral (8 minutos)
- 0:00–1:00: contexto, fuente y pregunta. Explicar que son reportes, no exclusivamente siniestros confirmados.
- 1:00–3:00: presentar el diagrama; granularidad de un reporte, 6 dimensiones, 1 hecho, PK/FK y miembro -1 para desconocidos. Mostrar las tablas en pgAdmin.
- 3:00–4:30: ETL, lectura del CSV, limpieza determinística y carga transaccional. Mostrar las 371003 filas originales, 4 duplicados y 1 fila sin identificador/fecha; 370998 hechos después de la limpieza.
- 4:30–6:00: consultas: JOIN, GROUP BY con tres dimensiones, ROW_NUMBER y LAG. Ejecutar un COUNT y una agregación por gravedad.
- 6:00–7:30: hallazgos: cambio en composición anual; proporción mayor en combinaciones con motocicletas; viernes mayor volumen, domingo mayor proporción (50,2 %). Correlación -0,07 no prueba ausencia de toda relación.
- 7:30–8:00: limitaciones (faltantes, cobertura por años, 2024 parcial, no exposición vial) y continuidad de la población confirmada de 124889 hacia P2/P3 y P4. Ajustar reparto para que los tres integrantes hablen.

## Consultas cortas de demostración
```sql
SELECT COUNT(*) FROM fact_siniestro;
SELECT g.gravedad_p1, g.es_siniestro_real, COUNT(*) AS total
FROM fact_siniestro f JOIN dim_gravedad g USING(gravedad_key)
GROUP BY g.gravedad_p1, g.es_siniestro_real;
```
Esperado: 370998 hechos; 74029 leves; 47500 graves; 3360 mortales; el resto no confirmado. La agrupación de no confirmados combina negativos y sin clasificar en la segunda consulta.

## Preguntas y respuestas
| Pregunta | Respuesta |
|---|---|
| ¿Qué diferencia hay entre un reporte y un siniestro confirmado? | El reporte puede ser negativo o no clasificable. Los confirmados son solo daños, lesionados o fallecidos. |
| ¿Por qué guardar los negativos? | Permiten estudiar el proceso de reporte. No pertenecen a la población objetivo del modelo de gravedad. |
| ¿Qué es una clave subrogada? | Identificador entero generado para una dimensión, independiente del valor descriptivo. |
| ¿Por qué -1? | Conserva el hecho aunque el atributo descriptivo sea desconocido, con integridad referencial. |
| ¿Qué es una transacción? | Operaciones atómicas: si falla la carga, se revierte el conjunto. |
| ¿Por qué no imputar en el ETL? | Separar la conservación de datos descriptivos del ajuste de transformaciones predictivas, que debe efectuarse dentro de los folds de entrenamiento. |
| ¿Qué hace LAG? | Recupera el registro de un año anterior según el orden definido para calcular variación. |
| ¿Qué hace ROW_NUMBER? | Numera filas dentro de cada año para seleccionar las tres calles más frecuentes. |
| ¿El 92,1 % de motocicletas es riesgo de accidentarse? | No, es proporción con víctimas entre los siniestros confirmados de esa combinación; no hay exposición vial. |
| ¿Por qué domingo no es primero en RANK? | RANK usa cantidad total de siniestros con víctimas, no porcentaje. |
| ¿Qué significa -0,07? | Asociación lineal casi nula entre conteo y proporción por combinación. No demuestra independencia ni causalidad. |
| ¿Por qué no aparecen calles 2018–2020? | No hay números de calle extraíbles en los confirmados para esos años con la regla actual. No significa que no haya accidentes. |
| ¿Por qué no comparar 2024 sin advertencia? | Solo hay 11 meses observados. Además, la cobertura y composición cambian con el tiempo. |
| ¿Cuál es el vínculo con el modelado? | Mismo CSV y reglas de inclusión: 124889 confirmados, 74029 solo daños y 50860 con víctimas. |
| ¿Qué faltaría para producción? | Documentar procedencia exacta del CSV, automatizar pruebas, controlar cambios de cobertura, validar temporalmente y monitorear datos. |

No afirmar que se conoce el origen exacto del archivo completo: el enlace de catálogo aportado cubre 2018–2020 y falta confirmar la distribución de 2016–2024.
