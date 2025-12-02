# 1. Introducción

## Descripción del Proyecto

El proyecto consiste en el diseño e implementación de una Base de Datos Multimodal capaz de almacenar, indexar y recuperar eficientemente información proveniente de distintos tipos de datos: texto, imágenes y audio. Para ello se construye un sistema completo que combina técnicas clásicas de recuperación de información con componentes modernos de representación de características y estructuras de indexación especializadas.

La arquitectura implementada incluye:

- Un índice invertido propio basado en SPIMI, buckets por tamaño y fusión externa para colecciones de texto.
- Una comparación directa con PostgreSQL utilizando índices GIN y estrategias como Bitmap Heap Scan y FastUpdate.
- Un módulo de procesamiento multimedia que extrae descriptores SIFT para imágenes y MFCC para audio.
- La construcción de un diccionario visual o acústico mediante K-Means (Bag of Visual Words) para generar representaciones compactas de vectores.
- La aplicación de TF-IDF y normalización para mejorar la discriminación en búsquedas.
- Implementación de dos estrategias de recuperación multimedia:
  - KNN Secuencial, que compara directamente vectores TF-IDF.
  - KNN con Indexación Invertida, que reduce el costo computacional aprovechando la dispersión de los histogramas.
- Un frontend que permite realizar consultas de texto e imagen/audio y visualizar resultados.
- Un sistema de evaluación de rendimiento que compara velocidad, precisión y escalabilidad entre los diferentes módulos.

El resultado es una plataforma multimodal funcional que permite estudiar las diferencias entre enfoques tradicionales en bases de datos, algoritmos de IR y técnicas de visión computacional.

## Justificación de la Necesidad de una Base de Datos Multimodal

Los sistemas de información actuales requieren manejar datos cada vez más diversos: documentos extensos, catálogos de imágenes, grabaciones de audio, e incluso metadatos derivados. Un enfoque unidimensional (solo texto o solo tablas relacionales) no es suficiente para:

- integrar múltiples tipos de contenido,
- permitir consultas multimodales,
- mantener tiempos de búsqueda razonables,
- ofrecer representaciones compactas pero discriminativas,
- y soportar colecciones en crecimiento constante.

Una base de datos multimodal permite:

- Unificar texto, imagen y audio bajo un modelo de indexación común.
- Comparar enfoques de búsqueda tradicionales (índice invertido) con métodos algorítmicos (KNN).
- Evaluar ventajas y desventajas de estructuras de almacenamiento reales como las de PostgreSQL frente a implementaciones personalizadas.
- Aprovechar representaciones densas (descriptores SIFT/MFCC) transformadas en vectores TF-IDF para facilitar el cálculo de similitud.
- Realizar búsquedas eficientes utilizando estructuras dispersas y el principio de Bag of Visual Words.

De esta manera, el proyecto no solo resuelve una necesidad académica, sino que refleja los desafíos prácticos de sistemas modernos que combinan varias modalidades de datos.

## Alcance del Proyecto

El trabajo desarrollado abarca los siguientes componentes:

### Indexación de texto
- Implementación completa del índice invertido propio basado en SPIMI.
- Construcción, merge externo, buckets y serialización.
- Integración con TF-IDF.
- Comparación directa con PostgreSQL usando índices GIN.

### Procesamiento multimedia
- Extracción de características con SIFT (imágenes) y MFCC (audio).
- Generación del codebook visual/acústico mediante K-Means.
- Cuantización vectorial y creación de histogramas TF-IDF.
- Construcción de un índice invertido visual/acústico.

### Algoritmos de recuperación
- KNN secuencial (búsqueda directa sobre vectores TF-IDF).
- KNN con indexación invertida (optimización por dispersión del vector).
- Comparación de tiempos y escalabilidad.

### Frontend gráfico
- Interfaz para consultas de texto e imagen/audio.
- Visualización de resultados y vistas detalladas.

### Evaluación de desempeño
- Benchmarks para texto (implementación propia vs PostgreSQL).
- Benchmarks para multimedia (KNN vs KNN indexado vs PostgreSQL).
- Tablas comparativas, gráficos y análisis crítico.

### Documentación completa en wiki
- Explicación del pipeline completo.
- Conclusiones sobre eficiencia, trade-offs y limitaciones.

En conjunto, el proyecto entrega un sistema multimodal funcional y analizado rigurosamente, permitiendo comparar enfoques prácticos para problemas reales de recuperación de información.