| Cantidad de Datos | KNN Secuencial (ms) | KNN Indexado (ms) |
|-------------------|---------------------|-------------------|
| N=1000            | 10.01               | 22.29             |
| N=2000            | 19.57               | 27.63             |
| N=4000            | 39.67               | 54.13             |
| N=8000            | 108.07              | 144.16            |
| N=16000           | 146.18              | 159.21            |
| N=32000           | 286.99              | 233.53            |
| N=44000           | 381.97              | 232.98            |

Cuando trabajamos con colecciones pequeñas, el método secuencial claramente gana: procesa 1000 imágenes en apenas 10ms, mientras el índice invertido tarda 22ms (más del doble). Esta diferencia se mantiene hasta colecciones medianas: con 8000 imágenes, el secuencial toma 108ms versus 144ms del indexado.

Sin embargo, el punto de inflexión ocurre alrededor de las 16000 imágenes, donde ambos métodos no difieren por mucho (146ms vs 159ms). Pero cuando llegamos a colecciones realmente grandes, por ejemplo con 32000 imágenes, el índice invertido (234ms) ya supera al secuencial (287ms) por primera vez. Y con 44000 imágenes, la diferencia es aún mas notoria, porque el índice invertido se mantiene estable en 233ms mientras el secuencial se dispara a 382ms, logrando una mejora de aproximadamente 39%.

El método secuencial crece linealmente con N (tiene que revisar cada imagen), mientras el índice invertido crece más lentamente porque solo examina un subconjunto de candidatos filtrados. El problema es que nuestro dataset tiene una particularidad: muchas palabras visuales comunes (fondos blancos, texturas básicas) aparecen en la gran mayoría de las imágenes, entonces el índice invertido termina recuperando (por ejemplo) 7200 de 8000 documentos, lo que limita mucho su selectividad en colecciones pequeñas.

La conclusión es que para colecciones menores a 16k imágenes (aproximadamente), el método secuencial es más eficiente. Pero si se desea aplicar KNN para datasets mas grandes, entonces será mas conveniente usar el índice invertido.