# Proyecto 1 — Bodega de datos (revisión alineada con P2/P3)
Universidad del Valle · Grupo 5

1. Instalar PostgreSQL, Python 3.12 y pgAdmin (opcional).
2. Crear una base dedicada llamada `bodega_siniestralidad`.
3. Desde la raíz instalar `python -m pip install -r requirements.txt`. Copiar `.env.example` a `.env`, completar usuario y contraseña locales y autorizar la recarga exclusivamente en esa base.
4. Colocar el CSV histórico en `datos/siniestralidad_2016_2024.csv`.
5. Abrir Jupyter desde `proyecto1/entrega` y ejecutar cada notebook con Restart & Run All en orden B, C, D.
6. Comprobar en pgAdmin las seis dimensiones y la tabla de hechos.

Se conserva la población descriptiva completa: 370998 reportes después de retirar 4 duplicados y 1 fila vacía; 246107 negativos, 2 sin clasificar y 124889 confirmados. Entre confirmados: 74029 leves, 47500 graves (lesionado), 3360 mortales. Objetivo binario: 50860 graves o mortales. Estas cifras se verificaron aplicando las reglas del notebook original de P2/P3 al CSV. El 16 de diciembre de 2026, el grupo confirmó la ejecución completa de B, C y D en PostgreSQL local con Python 3.12: carga y validaciones correctas, seis consultas y ocho gráficos, correlación -0,07. No se accedió directamente al servidor del grupo.

La normalización y categorías de P2/P3 se conservan. El diseño actualizado utiliza seis dimensiones y clave -1 para faltantes descriptivos. No se modifica el trabajo P2/P3 ya presentado. Los documentos PDF de entrega reflejan la revisión. [Guía de sustentación](GUIA_SUSTENTACION.md). El enlace de catálogo original cubre 2018–2020; queda por confirmar la procedencia exacta del CSV 2016–2024.
