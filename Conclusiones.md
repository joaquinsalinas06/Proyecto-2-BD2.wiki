# Conclusiones

El proyecto demuestra que la indexación de datos no estructurados requiere estrategias diferenciadas según la modalidad y escala de la colección. Los hallazgos principales se sintetizan en tres conclusiones fundamentales:

## Escalabilidad Condicional del Índice Invertido

La adaptación del índice invertido al dominio multimedia es efectiva únicamente en colecciones grandes. Para datasets pequeños, el overhead de construcción y consulta del índice supera los beneficios del filtrado, haciendo que búsquedas exhaustivas sean más eficientes. Este comportamiento contrasta con índices textuales, donde el punto de inflexión ocurre con colecciones mucho menores debido a la mayor selectividad léxica.

La selectividad del vocabulario determina el rendimiento del índice invertido. En nuestro dataset de imágenes de moda, la prevalencia de palabras visuales comunes (fondos blancos, texturas básicas) limita severamente el filtrado, recuperando hasta 90% de la colección. Vocabularios más discriminativos, ajustados al dominio específico, adelantarían el punto de inflexión y ampliarían las ganancias de rendimiento.

Además de ello, es importante destacar no solo la forma de analizar sino de extraer las caracteristicas. SIFT no es un metodo que identifique objetos, por lo que en una busqueda de un reloj puede salir una cartera, por tener una textura punteada. Otras opciones como ResNet50 con DeepLearning e imagenes preentrenadas nos 

## Arquitectura Multimodal Unificada

El pipeline propuesto (extracción de características → vocabulario mediante clustering → histogramas TF-IDF → búsqueda KNN) demuestra ser general. La misma arquitectura que procesa imágenes con SIFT se aplica a audio con MFCC, sugiriendo extensibilidad a video mediante descriptores espacio-temporales o texto mediante embeddings densos.

La representación mediante Bag of Words, aunque introduce pérdida de información estructural, reduce efectivamente la dimensionalidad mientras preserva capacidad discriminativa. La ponderación TF-IDF captura automáticamente relevancia discriminativa, penalizando elementos comunes y priorizando patrones distintivos sin intervención manual.

## Recomendaciones Finales
El preprocesamiento y construcción del vocabulario son críticos: invertir esfuerzo en K-Means con K óptimo, limpieza de descriptores ruidosos y ajuste de esquemas de ponderación produce mayores ganancias que optimizaciones algorítmicas del método de búsqueda.
