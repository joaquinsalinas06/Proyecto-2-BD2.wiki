### SIFT para Imágenes

Para las imágenes usamos SIFT (Scale-Invariant Feature Transform), que básicamente busca puntos "interesantes" en una foto: esquinas, bordes, texturas distintivas. Lo genial de SIFT es que puede reconocer el mismo objeto aunque la foto esté rotada, más grande o pequeña, o tomada con diferente luz. Es como cuando reconoces a un amigo aunque lleve un sombrero o esté más lejos.

SIFT encuentra estos puntos clave automáticamente y los describe usando 128 números. Una foto normal puede tener cientos o miles de estos puntos. Por ejemplo, una imagen de una camisa podría tener puntos clave en los botones, el cuello, las costuras, etc. Esto nos da una descripción muy beneficiosa de la imagen que captura tanto los detalles pequeños como la forma general.

### MFCC para Audio

Para el audio usamos MFCC (coeficientes cepstrales en frecuencias mel). La idea es simple: capturar cómo "suena" un archivo de audio de una forma que imite cómo nosotros escuchamos. El proceso divide el audio en pequeñas ventanas de tiempo (como fotogramas de un video) y extrae características de cada parte. Así podemos capturar no solo qué frecuencias están presentes, sino también cómo cambian con el tiempo. Es como describir una canción no solo por sus notas, sino también por su ritmo y evolución.
