# Frontend – Interfaz Gráfica

## Diseño de la Interfaz

El frontend implementa una aplicación web que integra capacidades de consulta para las tres modalidades: texto, imágenes y audio. La interfaz se estructura en tres secciones principales accesibles mediante pestañas: "Consultas" para búsquedas textuales SQL, "Tablas" para gestión de datos, y "Archivos" para búsqueda multimedia por similitud.

## Funcionalidades

### Consulta SQL para Texto

La pestaña "Consulta SQL" proporciona un editor de código para ejecutar queries PostgreSQL sobre la base de datos textual. El sistema soporta el operador `@@` de full-text search, habilitando consultas semánticas sobre el contenido de las canciones.

Ejemplo de consulta soportada:

```sql
SELECT artista, cancion, letra FROM canciones1
WHERE letra @@ 'Hey'
LIMIT 10;
```

El operador `@@` realiza coincidencia de texto procesado mediante tokenización y stemming, permitiendo encontrar variaciones morfológicas de los términos buscados. Los resultados se presentan en una tabla con columnas configurables mostrando artista, canción y fragmentos relevantes de la letra.

La interfaz incluye botones para ejecutar la consulta y guardar rutas de consulta frecuentes, facilitando la experimentación iterativa con diferentes queries. Los tiempos de ejecución se muestran en la respuesta, permitiendo comparar rendimiento entre diferentes estrategias de indexación.

## Busqueda textual
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/7116ec6c-653a-4c7e-b8c9-b2001de347c5" />

### Búsqueda Multimedia por Similitud

La sección "Archivos" implementa búsqueda por contenido para imágenes y audio mediante un flujo de tres pasos:

**1. Selección de Archivo Query**

El panel lateral izquierdo permite cargar archivos multimedia desde el sistema local mediante drag-and-drop o selección por click. Los archivos subidos se visualizan como miniaturas con nombre y tamaño, permitiendo seleccionar cuál usar como consulta. El archivo seleccionado se marca visualmente con un borde destacado y la etiqueta "Seleccionado para query KNN".

**2. Configuración de la Consulta**

El área principal muestra un editor SQL donde el usuario especifica la tabla a consultar y el número de resultados deseados:

```sql
SELECT * FROM fashion
WHERE image_path ↔ 'data/api/uploads/5491ee97.jpg'
LIMIT 5;
```

El operador `↔` representa búsqueda por similitud mediante distancia coseno entre vectores de características. El sistema soporta dos métodos de búsqueda seleccionables mediante botones:

- **Buscar similares**: Ejecuta KNN con índice invertido (método aproximado)
- **Insertar ruta**: Permite especificar manualmente la ruta del archivo query

**3. Visualización de Resultados**

Los resultados se presentan en una tabla con tres columnas:

- **ID**: Identificador del documento en la base de datos
- **IMAGE_PATH**: Miniatura visual del resultado con ruta del archivo
- **_DISTANCE**: Similitud coseno con el query (valores cercanos a 1 indican mayor similitud)

Los resultados se ordenan automáticamente por distancia ascendente, mostrando primero los vecinos más cercanos. Las miniaturas permiten inspección visual rápida de la calidad de los resultados sin abrir archivos externos.

## Busqueda Multimedia
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/999c011a-c7d0-4c8d-b983-da6167e21898" />
