# Resultados y Discusión

## Rendimiento en Indexación de Texto

...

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