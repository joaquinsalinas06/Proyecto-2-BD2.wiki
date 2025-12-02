### SIFT para Imágenes

Para las imágenes usamos SIFT (Scale-Invariant Feature Transform), que básicamente busca puntos "interesantes" en una foto: esquinas, bordes, texturas distintivas. Lo genial de SIFT es que puede reconocer el mismo objeto aunque la foto esté rotada, más grande o pequeña, o tomada con diferente luz. Es como cuando reconoces a un amigo aunque lleve un sombrero o esté más lejos.

SIFT encuentra estos puntos clave automáticamente y los describe usando 128 números. Una foto normal puede tener cientos o miles de estos puntos. Por ejemplo, una imagen de una camisa podría tener puntos clave en los botones, el cuello, las costuras, etc. Esto nos da una descripción muy beneficiosa de la imagen que captura tanto los detalles pequeños como la forma general.

### MFCC para Audio

Para el audio usamos MFCC (coeficientes cepstrales en frecuencias mel). La idea es simple: capturar cómo "suena" un archivo de audio de una forma que imite cómo nosotros escuchamos. El proceso divide el audio en pequeñas ventanas de tiempo (como fotogramas de un video) y extrae características de cada parte. Así podemos capturar no solo qué frecuencias están presentes, sino también cómo cambian con el tiempo. Es como describir una canción no solo por sus notas, sino también por su ritmo y evolución.

## Construcción del Diccionario Visual o Acústico

La extracción de características genera un volumen considerable de descriptores locales por cada archivo multimedia: una imagen típica produce cientos o miles de vectores SIFT individuales. Comparar archivos directamente a este nivel de granularidad resulta computacionalmente ineficiente y plantea desafíos de escalabilidad. Se requiere, por tanto, una representación más compacta que preserve el poder discriminativo mientras reduce la dimensionalidad del problema.

### Del Vocabulario Visual al Histograma

La solución implementada se inspira en el modelo Bag of Words del procesamiento de lenguaje natural, adaptado al dominio visual mediante el concepto de Bag of Visual Words (BoVW). La metodología consiste en construir un vocabulario finito de patrones visuales representativos mediante clustering de los descriptores extraídos de toda la colección. 

Aplicando el algoritmo K-Means sobre el conjunto completo de descriptores (por ejemplo, 5 millones de vectores SIFT de 128 dimensiones provenientes de 10,000 imágenes), se identifican K=2000 centroides que representan los patrones visuales más frecuentes y distintivos de la colección. Estos centroides constituyen las "codewords" o palabras visuales del vocabulario, representando patrones como esquinas con contrastes específicos, texturas direccionales o gradientes característicos. El valor de K se selecciona considerando el balance entre poder discriminativo y eficiencia computacional.

Mediante cuantización vectorial, cada descriptor local se asigna a la codeword más próxima en el espacio de características. De esta forma, una imagen se representa mediante un histograma de K dimensiones que contabiliza la frecuencia de aparición de cada palabra visual, reduciendo efectivamente miles de descriptores individuales a un único vector de dimensión fija K=2000.

### Ponderación TF-IDF

Para mejorar la calidad de las búsquedas, se aplica el esquema de ponderación TF-IDF (Term Frequency-Inverse Document Frequency), ampliamente utilizado en recuperación de información. El componente TF mide la frecuencia de aparición de cada palabra visual en un documento específico, mientras que IDF cuantifica la especificidad de dicha palabra en el contexto de la colección completa, penalizando aquellas que aparecen en un alto porcentaje de documentos.

En el dataset de imágenes de moda utilizado, palabras visuales correspondientes a fondos blancos presentan valores bajos de IDF al aparecer en aproximadamente el 90% de las imágenes, reduciendo su contribución a la similitud. En contraste, palabras visuales capturando elementos distintivos como "botones dorados" exhiben IDF alto, siendo críticas para la discriminación entre productos.

El resultado es un vector TF-IDF normalizado de dimensión K, pre-calculado para toda la colección y almacenado persistentemente, permitiendo realizar búsquedas sin volver a calcular o extraer estas características.