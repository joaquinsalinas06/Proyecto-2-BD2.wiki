Para esta parte hemos comparado nuestras implementaciones contra PostgreSQL con la extensión pgvector, que es una de las soluciones más populares para manejar búsquedas de similitud en bases de datos relacionales. Básicamente, guardamos nuestros vectores TF-IDF de 2000 dimensiones directamente en PostgreSQL usando su tipo de dato VECTOR.

| Cantidad de Datos | KNN Secuencial (ms) | KNN Indexado (ms) | NKK PostgreSQL - PGVECTOR (ms) |
|-------------------|---------------------|-------------------|--------------------------------|
| N=1000            | 10.01               | 22.29             | 51.73                          |
| N=2000            | 19.57               | 27.63             | 47.70                          |
| N=4000            | 39.67               | 54.13             | 50.68                          |
| N=8000            | 108.07              | 144.16            | 49.56                          |
| N=16000           | 146.18              | 159.21            | 52.94                          |
| N=32000           | 286.99              | 233.53            | 55.70                          |
| N=44000           | 381.97              | 232.98            | 49.61                          |

#### Análisis 
**Colecciones pequeñas (hasta 4000 imágenes)**: Aquí claramente el método secuencial es mejor. Procesa 1000 imágenes en apenas 10ms y llega a 40ms con 4000 imágenes. El índice invertido empieza más lento (22ms para 1000 imágenes) porque tiene que cargar y procesar el índice, lo que añade overhead inicial. PostgreSQL, por su parte, se mantiene muy regular (casi constante) alrededor de 50ms sin importar el tamaño principalmente porque tiene que lidiar con la comunicación y el procesamiento de las queries, que consume tiempo fijo.

**Colecciones medianas (entre 4000 y 16000 imágenes)**: En este rango la comparación entre KNN's es un poco mas pareja. Pero PostgreSQL muestra un buen comportamiento en estas cantidades de datos, donde se mantiene en su rango "constante" con 53 ms, mostrando que sus índices realmente funcionan bien.

**Colecciones grandes (más de 16000 imágenes)**: Aquí es donde el índice invertido muestra ser mejor opción frente al KNN secuancial. Pero PostgreSQL,  demuestra ser aún mejor manteniendo sus 50ms promedio, demostrando que sus índices vectoriales está diseñada precisamente para este tipo de escenarios.