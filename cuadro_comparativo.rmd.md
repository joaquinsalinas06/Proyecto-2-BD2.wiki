Título: Comparación de complejidad entre implementación propia y GIN
<html>
<body>
<!--StartFragment--><html><head></head><body>
Operación / Métrica | Implementación propia (buckets + merge externo) | GIN (PostgreSQL)
-- | -- | --
Búsqueda por término | O(B + P). B = número de buckets; requiere lectura secuencial. | O(log K + P). Árbol B interno permite búsqueda logarítmica.
Inserción de documento | O(T) para tokenizar. O(1)–O(T) para insertar según espacio disponible; si hay overflow, escritura del bucket completo. | Con fastupdate: O(T) amortizado (inserción en pending list). Sin fastupdate: O(T · log K).
Actualización del índice | Costosa: overflow → escritura completa de bucket y potenciales merges posteriores. | Con fastupdate: la mayor parte del costo se difiere al VACUUM. Sin fastupdate: costo directo O(T · log K).
Construcción completa del índice | O(N log N). Requiere merges externos multi-ronda y alto I/O. | O(N)–O(N log N) según maintenance_work_mem. Optimizado para bulk-build.
Espacio para postings | Serialización por bucket (pickle). Alto overhead; sin compresión interna. | Posting lists compactas y posting trees para términos frecuentes; menor tamaño total.
Espacio total del índice | Mayor debido a duplicación interna y fragmentación entre buckets. | Menor: estructuras compactas, páginas optimizadas, reuso y compresión interna.
Acceso a claves | O(B). Las claves están repartidas en bloques fijos; no existe índice global. | O(log K). Todas las claves están en un solo B-Tree ordenado.
Escaneo de postings grandes | O(P) con deserialización costosa. | O(P) optimizado; posting trees reducen niveles de I/O.
Términos muy frecuentes | Buckets enormes, serialización pesada y merges lentos. | Posting trees: división jerárquica O(log P), sin explosión de espacio.
Uso de memoria | Fijo por BUCKET_LIMIT y MEMORY_LIMIT; si se exceden, el índice se fragmenta. | Administrado por PostgreSQL: buffers, páginas, WAL y cache interno.
Partial match / prefijos | No soportado nativamente; requeriría escaneo completo. | Implementado mediante extractQuery + comparePartial. O(log K + R).
Latencia de búsqueda | Inestable: depende del número de buckets y su distribución. | Estable: limitada por altura del B-Tree.
Coste de fusión | Elevado: merges externos repetidos O(N log N). | Bajo: fastupdate + VACUUM realizan la fusión con técnicas de bulk.
Escalabilidad con muchos documentos | Degrada rápido por cantidad de buckets y merges grandes. | Escala mejor: posting trees, compresión y merges en background.

</body></html><!--EndFragment-->
</body>
</html>