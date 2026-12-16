# Diseño implementado: esquema estrella
Una fila por reporte en fact_siniestro. Las dimensiones tienen claves sustitutas; el registro 0 representa ausencia de información donde corresponde.

```mermaid
erDiagram
    DIM_FECHA ||--o{ FACT_SINIESTRO : fecha
    DIM_UBICACION ||--o{ FACT_SINIESTRO : ubicacion
    DIM_GRAVEDAD ||--o{ FACT_SINIESTRO : gravedad
    DIM_CLASE_ACCIDENTE ||--o{ FACT_SINIESTRO : clase
    DIM_MEDIO_REPORTE ||--o{ FACT_SINIESTRO : medio
    DIM_VEHICULOS ||--o{ FACT_SINIESTRO : vehiculos
```

Las dimensiones se corresponden con los campos disponibles del CSV. El hecho conserva el código del reporte y el número de vehículos. El conteo de hechos se realiza con COUNT(*). El diseño histórico consideraba atributos adicionales (por ejemplo nivel ordinal de gravedad y número de carrera) que no se materializaron en la implementación original. No se dispone de comuna, barrio, género ni hora. Se conservan los reportes negativos en la bodega; los modelos posteriores los excluyen.
