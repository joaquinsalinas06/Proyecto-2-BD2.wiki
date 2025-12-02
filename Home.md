# Índice del Proyecto "Mapeando el Caos: Indexación y Organización de Datos No Estructurados para Datos Multimedia"

1. Introducción
    - Descripción del Proyecto
    - Justificación de la Necesidad de una Base de Datos Multimodal
    - Alcance del Proyecto

2. Arquitectura del Proyecto
    - Visión General
    - Flujo de Datos

3. Backend – Indexación y Recuperación de Información
    - 3.1 Índice Invertido para Texto 

        - [Implementación propia ]( implementación_propia.rmd )
        - [Implementación postgres](implementación_postgres.rmd)
        - [cuadro comparativo ](cuadro_comparativo.rmd)




     
    - 3.2 Indexación para Multimedia
        - [Extracción de Características](Extracción-de-Características)
        - [Construcción del Diccionario Visual o Acústico](Construcción-del-Diccionario-Visual-o-Acústico)
        - [KNN y KNN con Indexación Invertida](KNN-y-KNN-con-Indexación-Invertida)

4. Frontend – Interfaz Gráfica
    - Diseño de la Interfaz
    - Funcionalidades
    - Capturas de Pantalla

5. Experimentos y Evaluación de Desempeño
    - [5.1 Evaluación del Rendimiento en Texto](evaluacion-del-rendimiento-en-texto.rmd)
        - Comparación con PostgreSQL
        - Métricas de Evaluación
    - 5.2 Evaluación del Rendimiento en Multimedia
        - Algoritmos KNN Secuencial vs KNN Indexado
        - PostgreSQL vs KNN
        - Impacto de la Dimensionalidad

6. Resultados y Discusión
    - Resultados Experimentales
    - Análisis Crítico

7. Conclusión
    - Resumen de Logros
    - Áreas de Mejora y Trabajo Futuro

8. Documentación Técnica y Código
    - GitHub Repositorio
    - Docker Compose

9. [Bibliografía](#bibliografia)
