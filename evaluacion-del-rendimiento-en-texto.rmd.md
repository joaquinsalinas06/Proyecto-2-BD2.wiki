# Rendimiento de la Implementación Propia del Índice Semántico

La siguiente tabla resume los resultados obtenidos en nuestra **implementación propia** del sistema de indexación semántica aplicado al dataset de canciones. Se evaluaron dos componentes principales:

- **Construcción del Índice**: tiempo necesario para procesar las canciones y generar las estructuras internas de búsqueda.  
- **Búsqueda Semántica**: tiempo requerido para responder una consulta de similitud.  
- **Total**: suma de ambos tiempos.

| Cantidad de Canciones | Construcción del Índice (s) | Búsqueda Semántica (s) | Total (s) |
|----------------------|-----------------------------|------------------------|-----------|
| 1,000   | 1.8902  | 0.0530  | 1.9432  |
| 2,000   | 2.8892  | 0.0228  | 2.9120  |
| 4,000   | 7.5014  | 0.0464  | 7.5676  |
| 8,000   | 13.8367 | 0.0641  | 13.9008 |
| 16,000  | 45.8369 | 0.1050  | 45.9419 |
| 32,000  | 60.3700 | 0.1765  | 60.5465 |
| 64,000  | 52.7502 | 0.1514  | 52.9010 |