## **Cuadro Comparativo:  Implementación propia (SPIMI   TF‐IDF) vs. PostgreSQL (GIN   GiST   Full‐Text Search)**

| Categoría                | Implementación propia (SPIMI + TF-IDF)                          | PostgreSQL (GIN + Full-Text Search)                              |
|--------------------------|------------------------------------------------------------------|-------------------------------------------------------------------|
| Tipo de índice           | SPIMI: buckets + merge externo                                   | GIN: índice invertido optimizado en árbol                         |
| Representación           | Bag-of-Words (tf). Sin posiciones                                | tsvector: lexemas + posiciones + pesos                            |
| Consulta                 | bow(query). Sin operadores booleanos                             | tsquery: AND, OR, NOT, prefijos, frases                           |
| Ranking                  | TF-IDF + coseno                                                  | ts_rank / ts_rank_cd (proximidad, cobertura, pesos)               |
| Búsqueda                 | O(#buckets + P), lectura secuencial                              | O(log K + P), acceso indexado eficiente                           |
| Construcción del índice  | O(N log N), merges externos costosos                             | O(N)–O(N log N), bulk build optimizado                            |
| Espacio                  | Mayor: buckets fijos, sin compresión                             | Menor: compresión interna + posting trees                         |
| Escalabilidad            | Escala peor (más buckets → más merges)                           | Escala mejor (millones de documentos)                             |
