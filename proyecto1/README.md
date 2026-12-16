# Proyecto 1 — Bodega de datos 
Universidad del Valle · Grupo 5

1. Instalar PostgreSQL, Python 3.12 y pgAdmin 
2. Crear una base dedicada llamada `bodega_siniestralidad`.
3. Desde la raíz instalar `python -m pip install -r requirements.txt`. Copiar `.env.example` a `.env`, completar usuario y contraseña locales y autorizar la recarga exclusivamente en esa base.
4. Colocar el CSV  en la carpeta `datos/siniestralidad_2016_2024.csv`.
5. Abrir Jupyter desde `proyecto1/entrega` y ejecutar cada notebook con Restart & Run All en orden B, C, D.
6. Comprobar en pgAdmin las seis dimensiones y la tabla de hechos.

Se conserva la población descriptiva completa: 370998 reportes después de retirar 4 duplicados y 1 fila vacía; 246107 negativos, 2 sin clasificar y 124889 confirmados. Entre confirmados: 74029 leves, 47500 graves (lesionado), 3360 mortales. Objetivo binario: 50860 graves o mortales.

