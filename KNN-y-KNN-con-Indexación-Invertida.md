Con los histogramas TF-IDF pre-calculados, se implementa la búsqueda de K vecinos más cercanos (K-Nearest Neighbors). Se desarrollaron dos enfoques: un método secuencial y una versión (apróximada/optimizada) mediante indexación invertida.

### KNN Secuencial: Enfoque Exhaustivo

El método secuencial implementa una búsqueda exhaustiva comparando el vector de consulta contra todos los histogramas de la colección. Para cada documento, se calcula la similitud coseno con el vector query, manteniendo en una estructura heap los K documentos con mayor similitud encontrados hasta el momento.

Esta aproximación garantiza la recuperación exacta de los K vecinos más cercanos al examinar exhaustivamente la colección completa, con complejidad temporal O(N·d), donde N es el tamaño de la colección y d la dimensionalidad del espacio de características. La eficiencia del método se beneficia significativamente de la localidad espacial: los histogramas pre-calculados se almacenan secuencialmente en disco, permitiendo lecturas continuas que aprovechan el buffering del sistema operativo.

### KNN con Indexación Invertida
Para colecciones de gran escala, la búsqueda exhaustiva presenta limitaciones de escalabilidad. Se implementó una solución basada en índice invertido, estructura de datos ampliamente utilizada en sistemas de recuperación de información que invierte la relación de mapeo: en lugar de asociar documentos con términos, asocia cada término con la lista de documentos donde aparece (posting list) junto con sus pesos TF-IDF correspondientes.

El algoritmo propuesto consiste de dos fases. La fase de filtrado utiliza el índice invertido para identificar rápidamente un subconjunto de candidatos relevantes sin acceder a los histogramas completos. Se seleccionan las top-35 palabras visuales del vector query ordenadas por peso TF-IDF, recuperando las posting lists correspondientes del índice. Para cada documento en estas listas, se acumula un score aproximado mediante el producto punto parcial de los pesos query-documento.

Y por otro lado, la fase de refinamiento calcula la similitud coseno exacta entre el query y los histogramas de los documentos candidatos, accediendo a disco únicamente para este subconjunto filtrado en lugar de la colección completa.