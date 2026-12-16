# Trazabilidad P1 → P2/P3 → P4

El P1 revisado conserva 370998 reportes válidos, con 124889 confirmados exactamente como la limpieza P2/P3. Cuatro duplicados y una fila vacía se retiran antes de normalizar. El catálogo de confirmados es SOLO DANOS, CON LESIONADO, CON FALLECIDO y CON FALLECIDO (FORANEO).

| Población | Conteo |
|---|---:|
| Negativos | 246107 |
| Sin clasificar | 2 |
| Leves | 74029 |
| Graves (lesionados) | 47500 |
| Mortales | 3360 |

El objetivo binario agrupa graves y mortales: 50860 positivos. P2/P3 realiza imputación, codificación y modelado después de filtrar confirmados. P4 debe volver al CSV y ajustar transformaciones aprendidas dentro de CV, sin utilizar el parquet previamente transformado para la validación. El P1 no utiliza imputaciones predictivas ni variables derivadas de etiquetas futuras. La coincidencia de población se verificó con el CSV y las reglas originales de P2/P3. El 16 de diciembre de 2026, el grupo confirmó ejecución integral en PostgreSQL local: carga, validaciones, seis consultas y ocho visualizaciones. La fuente del CSV de nueve años debe confirmarse: el enlace aportado describe 2018–2020.
