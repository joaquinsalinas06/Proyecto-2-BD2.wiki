# Resultados y Discusión

## Rendimiento en Textual


Nuestra implementación propia de indexación —basada en SPIMI, buckets con límite de tamaño y una fase de fusión externa— muestra un rendimiento fuertemente condicionado por la fragmentación del índice. Mientras que SPIMI permite una construcción inicial muy rápida gracias a la escritura secuencial, el incremento en el número de buckets introduce penalizaciones tanto en el merge como en las consultas. Cada búsqueda debe recorrer todos los buckets, reconstruir postings en memoria y calcular TF-IDF dinámicamente, lo que genera latencias entre 20 y 180 ms. En colecciones medianas, la necesidad de múltiples rondas de merge explica los picos de tiempo de construcción (≈45 s) y la variabilidad en el rendimiento.

En contraste, PostgreSQL mantiene estructuras maduras orientadas a consulta eficiente: claves ordenadas en B-Trees, postings optimizados mediante posting lists y posting trees, FastUpdate para inserciones masivas y estrategias como Bitmap Heap Scan cuando se esperan resultados amplios. Estas optimizaciones permiten accesos logarítmicos y latencias prácticamente constantes entre 0.4 y 3 ms. La diferencia central radica en que PostgreSQL conserva un índice permanentemente ordenado y optimizado, mientras que nuestra solución depende de estructuras fragmentadas y reconstruidas dinámicamente en cada consulta, lo que explica la brecha de rendimiento entre ambas arquitecturas.


## Rendimiento en Indexación Multimedia

Los experimentos revelan que la elección del método de búsqueda depende críticamente del tamaño de la colección. El KNN secuencial domina en datasets pequeños por ejemplo, donde la cantidad de elementos es < a 16K siendo con tiempos de 10-146ms, mientras que el índice invertido se vuelve superior para colecciones > 16K, manteniendo tiempos estables de ~233ms versus los 382ms del secuencial con 44,000 imágenes.

PostgreSQL pgvector demuestra ser la solución más robusta con tiempos constantes de ~50ms independientes del tamaño, superando ambas implementaciones propias por 4-7x en colecciones grandes. Esta estabilidad evidencia la madurez de índices vectoriales especializados como HNSW o IVF, siendo tecnicas mucho más especializadas para el area de multimedia.

La limitación principal identificada es la baja selectividad del vocabulario visual: palabras comunes (fondos blancos, texturas básicas) aparecen en ~90% de los documentos, reduciendo la efectividad del filtrado del índice invertido. Esto explica el punto de inflexión tardío comparado con índices textuales tradicionales. Para eso, buscamos tener 

## Trade-offs Observados

El análisis comparativo revela tres dimensiones clave de decisión:

**Simplicidad vs Escalabilidad**: La búsqueda secuencial ofrece implementación directa y rendimiento óptimo para colecciones pequeñas, mientras que estructuras indexadas requieren mayor complejidad pero escalan mejor asintóticamente.

**Control vs Madurez**: Implementaciones propias permiten optimizaciones específicas del dominio (vocabulario adaptativo, fase de filtrado personalizada), mientras que soluciones industriales (PostgreSQL, pgvector) ofrecen robustez y estabilidad probadas a costa de menor flexibilidad.

**Precisión vs Velocidad**: El índice invertido implementa búsqueda aproximada mediante filtrado top-35, sacrificando garantías de optimalidad por ganancias de velocidad. En contraste, el método secuencial garantiza recuperación exacta de los K vecinos más cercanos.

## Impacto del Preprocesamiento

El esquema TF-IDF sobre histogramas visuales demuestra ser efectivo para capturar relevancia discriminativa. Palabras visuales raras (botones dorados, patrones específicos) obtienen altos valores IDF, dominando correctamente el cálculo de similitud, mientras que elementos comunes se penalizan automáticamente.

La reducción de miles de descriptores SIFT a vectores de 2000 dimensiones mediante cuantización vectorial preserva poder discriminativo mientras hace viable el almacenamiento y la búsqueda. Este balance es fundamental: vocabularios muy pequeños pierden capacidad de distinción, mientras que vocabularios excesivamente grandes incrementan dimensionalidad sin ganancias proporcionales.

## Generalización a Audio

Aunque los experimentos se enfocaron en imágenes, la arquitectura propuesta es inherentemente multimodal. El mismo pipeline de extracción → vocabulario → histograma TF-IDF → KNN se aplica a audio mediante MFCC, sugiriendo que los hallazgos sobre escalabilidad y puntos de inflexión se mantendrían para otras modalidades con ajustes en el tamaño de vocabulario y parámetros de cuantización.