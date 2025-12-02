# Rendimiento de la Implementación Propia del Índice Semántico

La siguiente tabla resume los resultados obtenidos en nuestra **implementación propia** del sistema de indexación semántica aplicado al dataset de canciones. Se evaluaron dos componentes principales:

- **Construcción del Índice**: tiempo necesario para procesar las canciones y generar las estructuras internas de búsqueda.  
- **Búsqueda Semántica**: tiempo requerido para responder una consulta de similitud.  
- **Total**: suma de ambos tiempos.
- [para ver  todas las capturas de pantalla ir al siguiente pagina](capturdas.rmd)

| Cantidad de Canciones | Construcción del Índice (s) | Búsqueda Semántica (s) | Total (s) |
|----------------------|-----------------------------|------------------------|-----------|
| 1,000   | 1.8902  | 0.0530  | 1.9432  |
| 2,000   | 2.8892  | 0.0228  | 2.9120  |
| 4,000   | 7.5014  | 0.0464  | 7.5676  |
| 8,000   | 13.8367 | 0.0641  | 13.9008 |
| 16,000  | 45.8369 | 0.1050  | 45.9419 |
| 32,000  | 60.3700 | 0.1765  | 60.5465 |
| 64,000  | 52.7502 | 0.1514  | 52.9010 |



Ejecución - PostgreSQL
Cantidad de Canciones | Tipo de Scan | Tiempo de Planificación (ms) | Tiempo de Ejecución (ms) 
---------------------|--------------|-----------------------------|-------------------------
30                    | Bitmap Heap Scan | 0.175                     | 0.060                   
714                   | Seq Scan        | 0.135                     | 1.899                   
2000                  | Seq Scan        | 0.158                     | 2.424                   
4000                  | Bitmap Heap Scan| 0.371                     | 0.435                   
8000                  | Seq Scan        | 1.314                     | 2.075                   
16000                 | Seq Scan        | 1.343                     | 2.708                   
32000                 | Seq Scan        | 0.763                     | 1.845                   
64000                 | Bitmap Heap Scan| -                         | 0.482                   


Tipo de Scan | ¿Cómo funciona? | Ventajas | Desventajas
-------------|----------------|----------|-------------
Seq Scan     | Lee toda la tabla secuencialmente | Simple, bueno para tablas pequeñas | Ineficiente para tablas grandes
Index Scan   | Usa índice para acceder a filas específicas | Muy rápido para pocas filas | Costoso si hay que acceder a muchas filas
Bitmap Heap Scan | Combina múltiples entradas del índice en mapa de bits | Óptimo para consultas que devuelven muchas filas | Overhead de crear el mapa de bits



Justificación de los Resultados Obtenidos

La relación entre teoría e implementación se refleja en los resultados experimentales:

SPIMI ofrece excelente rendimiento secuencial, por lo que la construcción del índice es rápida mientras la cantidad de buckets permanece baja.

El límite de tamaño por bucket genera una fragmentación controlada:

evita archivos enormes,

pero obliga a leer múltiples segmentos durante la búsqueda.

La fusión externa introduce penalizaciones fuertes en colecciones medianas (8–16k documentos), explicando los picos de ~45 s en construcción.

La búsqueda resulta aceptable, pero no comparable con estructuras indexadas maduras:

cada consulta recorre todos los buckets,

las latencias oscilan entre 20 y 180 ms.

PostgreSQL mantiene ventaja gracias al diseño de sus índices (GIN + posting trees), logrando accesos logarítmicos y tiempos de búsqueda muy estables.

Diferencias Clave Frente a PostgreSQL

Nuestra implementación:

Lee múltiples buckets durante cada consulta.

Reconstruye las posting lists en memoria cada vez.

Calcula TF-IDF dinámicamente, sin estructuras auxiliares permanentes.

PostgreSQL:

Mantiene claves ordenadas en un B-Tree principal.

Almacena postings en posting lists y posting trees altamente optimizados.

Soporta búsquedas en O(log N).

Emplea Bitmap Heap Scan cuando el resultado esperado es grande.

Utiliza FastUpdate para optimizar inserciones masivas agrupando operaciones.

Estas optimizaciones permiten que PostgreSQL mantenga latencias estables entre 1 y 3 ms, mientras que nuestra solución varía entre 50 y 180 ms según el número de buckets.

Conclusión: Comparación de Rendimiento
Técnica	Construcción	Búsqueda
Implementación Propia (SPIMI)	Rápida al inicio; se degrada por merges externos sucesivos	20–180 ms (dependiente del número de buckets)
PostgreSQL (GIN)	Costosa pero estable y altamente optimizada	0.4–3 ms (latencia prácticamente constante)
