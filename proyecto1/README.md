# Proyecto 1 — Bodega de datos (revisión alineada con P2/P3)
Universidad del Valle · Grupo 5

1. Instalar PostgreSQL, Python y pgAdmin (opcional).
2. Crear una base dedicada llamada `bodega_siniestralidad`.
3. Desde la raíz instalar `python -m pip install -r requirements.txt`. Copiar `.env.example` a `.env`, completar usuario y contraseña locales y autorizar la recarga exclusivamente en esa base.
4. Colocar el CSV histórico en `datos/siniestralidad_2016_2024.csv`.
5. Abrir Jupyter desde `proyecto1/entrega` y ejecutar cada notebook con Restart & Run All en orden B, C, D.
6. Comprobar en pgAdmin las seis dimensiones y la tabla de hechos.

Se conserva la población descriptiva completa: 370998 reportes después de retirar 4 duplicados y 1 fila vacía; 246107 negativos, 2 sin clasificar y 124889 confirmados. Entre confirmados: 74029 leves, 47500 graves (lesionado), 3360 mortales. Objetivo binario: 50860 graves o mortales. Estas cifras se verificaron aplicando las reglas del notebook original de P2/P3 al CSV. La nueva versión de los notebooks todavía requiere prueba integral en PostgreSQL; no se certifica que la carga y todas las consultas hayan ejecutado.

La normalización y categorías de P2/P3 se conservan. El diseño actualizado utiliza seis dimensiones y clave -1 para faltantes descriptivos. No se modifica el trabajo P2/P3 ya presentado. Los documentos PDF deben actualizarse para reflejar la revisión.
