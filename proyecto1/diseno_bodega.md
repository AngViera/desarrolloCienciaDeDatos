# Diseño dimensional revisado
Granularidad: un reporte por fila, clave subrogada de hecho y código original único. Seis dimensiones con claves subrogadas y miembro -1 para ausencia de información descriptiva; fecha obligatoria.

```mermaid
erDiagram
 DIM_FECHA ||--o{ FACT_SINIESTRO : fecha
 DIM_UBICACION ||--o{ FACT_SINIESTRO : ubicacion
 DIM_GRAVEDAD ||--o{ FACT_SINIESTRO : gravedad
 DIM_CLASE_ACCIDENTE ||--o{ FACT_SINIESTRO : clase
 DIM_MEDIO_REPORTE ||--o{ FACT_SINIESTRO : medio
 DIM_VEHICULOS ||--o{ FACT_SINIESTRO : vehiculos
```

| Dimensión | Grano | Atributos principales |
|---|---|---|
| Fecha | Día | año, mes, día, trimestre, día de semana, fin de semana |
| Ubicación | Dirección normalizada | tipo de vía, calle, carrera, intersección |
| Gravedad | Categoría confirmada | es_siniestro_real, gravedad_p1, nivel_gravedad, es_grave |
| Clase | Categoría normalizada | clase_accidente |
| Medio | Categoría normalizada | medio_reporte |
| Vehículos | Combinación normalizada | tipos, conteos por familia, total listado |

Hechos: número de vehículos, medida aditiva num_siniestros=1, código degenerado y seis FK. Los negativos y no clasificados permanecen en la bodega; el objetivo binario solo se define en confirmados. No se dispone de edad, género, comuna, barrio ni hora. La revisión conserva las seis dimensiones del diseño documentado y aclara la diferencia respecto al diseño preliminar de cuatro dimensiones mencionado en P2/P3.
