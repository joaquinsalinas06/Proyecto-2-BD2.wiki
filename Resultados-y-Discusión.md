# Resultados y Discusión

## Rendimiento en Textual


Nuestra implementación propia de indexación —basada en SPIMI, buckets con límite de tamaño y una fase de fusión externa— muestra un rendimiento fuertemente condicionado por la fragmentación del índice. Mientras que SPIMI permite una construcción inicial muy rápida gracias a la escritura secuencial, el incremento en el número de buckets introduce penalizaciones tanto en el merge como en las consultas. Cada búsqueda debe recorrer todos los buckets, reconstruir postings en memoria y calcular TF-IDF dinámicamente, lo que genera latencias entre 20 y 180 ms. En colecciones medianas, la necesidad de múltiples rondas de merge explica los picos de tiempo de construcción (≈45 s) y la variabilidad en el rendimiento.

En contraste, PostgreSQL mantiene estructuras maduras orientadas a consulta eficiente: claves ordenadas en B-Trees, postings optimizados mediante posting lists y posting trees, FastUpdate para inserciones masivas y estrategias como Bitmap Heap Scan cuando se esperan resultados amplios. Estas optimizaciones permiten accesos logarítmicos y latencias prácticamente constantes entre 0.4 y 3 ms. La diferencia central radica en que PostgreSQL conserva un índice permanentemente ordenado y optimizado, mientras que nuestra solución depende de estructuras fragmentadas y reconstruidas dinámicamente en cada consulta, lo que explica la brecha de rendimiento entre ambas arquitecturas.

## Justificación de los Resultados Obtenidos

La relación entre teoría e implementación se refleja claramente en los resultados experimentales. SPIMI ofrece un rendimiento secuencial muy eficiente, permitiendo una construcción rápida del índice mientras el número de buckets permanece bajo. Sin embargo, el límite de tamaño por bucket introduce una fragmentación controlada: evita archivos enormes, pero obliga a leer múltiples segmentos durante la búsqueda. Además, la fase de fusión externa penaliza fuertemente las colecciones medianas (8–16k documentos), lo que explica los picos de ~45 s en tiempos de construcción.

En cuanto a la búsqueda, el rendimiento es aceptable pero inferior al de estructuras maduras. Cada consulta recorre todos los buckets y reconstruye las posting lists en memoria, generando latencias que oscilan entre 20 y 180 ms. PostgreSQL mantiene una ventaja significativa gracias al diseño de sus índices GIN y posting trees, logrando accesos logarítmicos y tiempos de búsqueda muy estables.

### Diferencias Clave Frente a PostgreSQL

### Implementación Propia
- Lee múltiples buckets en cada consulta.
- Reconstruye las posting lists cada vez.
- Calcula TF-IDF dinámicamente sin estructuras permanentes.

### PostgreSQL
- Mantiene claves ordenadas en un B-Tree principal.
- Optimiza postings mediante posting lists y posting trees.
- Soporta búsquedas en O(log N).
- Usa Bitmap Heap Scan para resultados grandes.
- Utiliza FastUpdate para inserciones masivas.

Estas optimizaciones permiten que PostgreSQL mantenga latencias estables entre 1 y 3 ms, mientras que la implementación propia varía entre 50 y 180 ms según el número de buckets.

## Conclusión: Comparación de Rendimiento

| Técnica | Construcción | Búsqueda |
|---------|--------------|----------|
| **Implementación Propia (SPIMI)** | Rápida al inicio; se degrada por merges externos sucesivos | 20–180 ms (dependiente del número de buckets) |
| **PostgreSQL (GIN)** | Costosa pero estable y altamente optimizada | 0.4–3 ms (latencia prácticamente constante) |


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

## La Maldición de la Dimensionalidad en Multimedia

Los experimentos revelan un fenómeno contra-intuitivo: trabajar en espacios de 2000 dimensiones (histogramas TF-IDF) introduce desafíos fundamentales que limitan la efectividad de métodos de búsqueda tradicionales.
En dimensiones bajas (2D o 3D), la distancia euclidiana y la similitud coseno discriminan efectivamente entre puntos cercanos y lejanos. Sin embargo, al aumentar la dimensionalidad, todos los puntos tienden a ser equidistantes entre sí. Esto ocurre porque en espacios de alta dimensión, la mayoría del volumen se concentra en las "esquinas" del hipercubo, haciendo que la distancia entre cualquier par de puntos converja a un valor similar.
Para nuestros histogramas de 2000 dimensiones, esto significa que la diferencia entre el vecino más cercano y el décimo más cercano puede ser mínima, reduciendo la confiabilidad del ranking. El problema se agrava con vocabularios de palabras visuales comunes: si 1800 de las 2000 dimensiones tienen valores casi constantes (fondos blancos, texturas genéricas), solo 200 dimensiones realmente discriminan, pero el cálculo de distancia considera todas por igual.

La cuantización mediante K-Means mitiga parcialmente este problema al forzar representaciones sparse: la mayoría de las dimensiones del histograma tienen valor cero (palabras visuales ausentes), concentrando la información en dimensiones activas. La ponderación TF-IDF amplifica este efecto al reducir el peso de dimensiones poco informativas. Sin embargo, estas técnicas no eliminan completamente la maldición: incluso con sparsity, calcular similitud coseno sobre 2000 dimensiones introduce ruido que degrada la separabilidad.
PostgreSQL pgvector mitiga la maldición mediante indexación aproximada: HNSW construye grafos navegables que explotan estructura local del espacio, evitando comparaciones exhaustivas. En contraste, nuestro KNN secuencial sufre el costo completo de operar en 2000 dimensiones, explicando parcialmente por qué pgvector mantiene tiempos constantes mientras el secuencial crece linealmente.


## Generalización a Audio

Aunque los experimentos se enfocaron en imágenes, la arquitectura propuesta es inherentemente multimodal. El mismo pipeline de extracción → vocabulario → histograma TF-IDF → KNN se aplica a audio mediante MFCC, sugiriendo que los hallazgos sobre escalabilidad y puntos de inflexión se mantendrían para otras modalidades con ajustes en el tamaño de vocabulario y parámetros de cuantización.