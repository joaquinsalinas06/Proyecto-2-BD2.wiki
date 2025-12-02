# Resultados y Discusión

## Rendimiento en Indexación de Texto

Los experimentos realizados sobre nuestra implementación propia —basada en SPIMI, buckets limitados por tamaño y una fase final de fusión externa— muestran un comportamiento fuertemente determinado por la arquitectura interna del índice. A diferencia de sistemas maduros como PostgreSQL, que mantienen estructuras ordenadas y optimizadas permanentemente, nuestra solución privilegia la escritura secuencial y la construcción por lotes. Esto impacta de forma diferente la fase de indexación y la fase de consulta.

Interpretación General del Funcionamiento

Durante la búsqueda, el sistema debe recorrer todos los buckets, ya que cada término puede aparecer en cualquiera de los archivos parciales producidos por SPIMI. Como consecuencia:

La complejidad depende del número de buckets, no directamente del número total de documentos.

Cuando la fase de fusión reduce la cantidad de buckets (como sucede alrededor de los 64k documentos), los tiempos de consulta mejoran ligeramente.



La consulta es rápida gracias al cálculo eficiente de TF-IDF y coseno.

La latencia depende de la fragmentación del índice, no del tamaño total de la colección.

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