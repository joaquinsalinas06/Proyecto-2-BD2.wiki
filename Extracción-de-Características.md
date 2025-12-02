### SIFT para Imágenes

Para las imágenes usamos SIFT (Scale-Invariant Feature Transform), que básicamente busca puntos "interesantes" en una foto: esquinas, bordes, texturas distintivas. Lo genial de SIFT es que puede reconocer el mismo objeto aunque la foto esté rotada, más grande o pequeña, o tomada con diferente luz. Es como cuando reconoces a un amigo aunque lleve un sombrero o esté más lejos.

El algoritmo identifica automáticamente estos puntos clave y genera descriptores de 128 dimensiones para cada uno. Una imagen típica puede generar entre cientos y miles de descriptores locales. Por ejemplo, en una fotografía de una prenda de vestir, los puntos clave se concentran en elementos estructurales como botones, costuras, texturas del tejido y contornos. Esta representación distribuida captura simultáneamente detalles finos y la estructura global de la imagen. Con ello se puede distinguir entre diferentes tipos de tejidos (denim, seda, lana) al capturar patrones de gradientes locales que son característicos de cada material.

### MFCC para Audio

Para el audio usamos MFCC (coeficientes cepstrales en frecuencias mel). La idea es simple: capturar cómo "suena" un archivo de audio de una forma que imite cómo nosotros escuchamos. El proceso divide el audio en pequeñas ventanas de tiempo (como fotogramas de un video) y extrae características de cada parte. Así podemos capturar no solo qué frecuencias están presentes, sino también cómo cambian con el tiempo. Es como describir una canción no solo por sus notas, sino también por su ritmo y evolución.
