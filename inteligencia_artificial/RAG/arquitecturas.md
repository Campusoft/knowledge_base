# Arquitecturas RAG

Resumen de ocho patrones de Retrieval-Augmented Generation (RAG), basado en las láminas de referencia adjuntas. Los diagramas describen el flujo lógico; no prescriben productos ni una implementación específica. Los patrones pueden combinarse cuando el caso lo justifique.

![Índice de las ocho arquitecturas RAG](imagenes/00-indice.jpg)

## Resumen

| # | Arquitectura | Qué optimiza | Útil cuando... | Coste o riesgo principal |
|---|---|---|---|---|
| 1 | [Naive RAG](#1-naive-rag) | Flujo de referencia | Se necesita Q&A documental sencillo | Depende mucho de la calidad de búsqueda |
| 2 | [Multi-Query RAG](#2-multi-query-rag) | Cobertura de consulta | La pregunta es ambigua o admite varias formulaciones | Más llamadas y resultados redundantes |
| 3 | [Hybrid Search RAG](#3-hybrid-search-rag) | Recuperación semántica y léxica | Importan tanto conceptos como términos exactos | Fusión y ranking más complejos |
| 4 | [Self-RAG](#4-self-rag) | Decisiones y autocrítica | La necesidad de recuperar y fundamentar varía por pregunta | Inferencia más compleja; evaluaciones imperfectas |
| 5 | [Corrective RAG](#5-corrective-rag) | Corrección de contexto débil | La recuperación puede ser incompleta o ruidosa | Evaluación adicional y, a veces, búsqueda web |
| 6 | [GraphRAG](#6-graphrag) | Relaciones entre entidades | Las respuestas requieren conectar entidades y hechos | Construcción y mantenimiento del grafo |
| 7 | [Agentic RAG](#7-agentic-rag) | Planificación y selección de fuentes | Hay varias herramientas o fuentes disponibles | Latencia, coste y complejidad de orquestación |
| 8 | [Multi-Hop RAG](#8-multi-hop-rag) | Preguntas encadenadas | Una respuesta intermedia permite formular la siguiente búsqueda | Los errores de un paso se propagan |

## Componentes comunes

- **Ingesta e indexación:** cargar fuentes, normalizar contenido, dividirlo en fragmentos, asociar metadatos y crear índices. El patrón puede usar un índice vectorial, léxico, grafo o una combinación.
- **Recuperación:** transformar la pregunta en una o más consultas y recuperar candidatos.
- **Selección de contexto:** filtrar, deduplicar, fusionar o reordenar los candidatos para ajustarlos al contexto disponible.
- **Generación:** entregar al modelo la pregunta y la evidencia seleccionada; pedir una respuesta fiel a las fuentes y reconocer cuando la evidencia no alcanza.
- **Evaluación y operación:** observar calidad de recuperación y respuesta, latencia, coste, fallos y cobertura. Conviene probar con preguntas representativas antes de aumentar la complejidad.

## 1. Naive RAG

![Lámina de Naive RAG](imagenes/01-naive.jpg)

Es el flujo base: fragmentos de documentos se vectorizan y almacenan; en tiempo de consulta se vectoriza la pregunta, se buscan los fragmentos más similares y se entregan al LLM con la pregunta original.

```mermaid
flowchart LR
  subgraph Indexación
    D[Documentos] --> C[Fragmentación] --> E[Embeddings] --> V[(Índice vectorial)]
  end
  Q[Pregunta] --> QE[Embedding de consulta] --> S[Búsqueda por similitud]
  V --> S --> K[Top-k fragmentos]
  Q --> P[Pregunta + contexto]
  K --> P --> L[LLM] --> A[Respuesta]
```

**Cuándo usarlo:** preguntas y respuestas sobre una colección documental acotada, asistentes de conocimiento y primera versión para establecer una línea base.

**Ventajas:** simple de implementar, explicar y medir.

**Límites:** los resultados dependen del fragmentado, embeddings, metadatos y búsqueda. La similitud semántica puede pasar por alto identificadores o expresiones exactas; fragmentos relevantes mal ordenados o sin contexto también perjudican la respuesta.

**Criterio práctico:** medir primero recuperación y respuestas. Si el fallo es una consulta demasiado estrecha, probar Multi-Query; si son términos exactos, Hybrid Search; si es irrelevancia, evaluar filtrado o reranking antes de introducir orquestación más amplia.

## 2. Multi-Query RAG

![Lámina de Multi-Query RAG](imagenes/02-multi-query.jpg)

Un modelo reformula la pregunta original en varias consultas. Se recuperan resultados para cada una, se fusionan y deduplican antes de construir el contexto.

```mermaid
flowchart TD
  Q[Pregunta original] --> G[Generar variantes de consulta]
  G --> Q1[Consulta 1]
  G --> Q2[Consulta 2]
  G --> Q3[Consulta 3]
  Q1 --> R[Recuperación compartida]
  Q2 --> R
  Q3 --> R
  R --> M[Unir y deduplicar]
  M --> C[Contexto + pregunta original] --> L[LLM] --> A[Respuesta]
```

**Cuándo usarlo:** consultas ambiguas, preguntas complejas o casos donde distintas formulaciones recuperan evidencia complementaria.

**Ventajas:** amplía la cobertura de recuperación sin cambiar necesariamente el índice.

**Límites:** aumenta llamadas, latencia y volumen de candidatos. La deduplicación debe conservar fragmentos parecidos pero complementarios; conviene limitar el número de variantes y registrar cuál aportó cada resultado.

## 3. Hybrid Search RAG

![Lámina de Hybrid Search RAG](imagenes/03-hibrido.jpg)

Ejecuta búsqueda semántica (por vectores) y léxica (por términos, por ejemplo BM25) en paralelo. Un paso de fusión —por ejemplo Reciprocal Rank Fusion (RRF)— combina las listas y selecciona los mejores fragmentos.

```mermaid
flowchart TD
  Q[Pregunta] --> S[Consulta semántica] --> V[(Índice vectorial)] --> SV[Resultados semánticos]
  Q --> T[Búsqueda léxica] --> I[(Índice invertido)] --> TV[Resultados léxicos]
  SV --> F[Fusión y ranking]
  TV --> F
  F --> K[Top-k fragmentos] --> P[Pregunta + contexto] --> L[LLM] --> A[Respuesta]
```

**Cuándo usarlo:** documentación técnica, códigos de error, nombres propios, identificadores, nombres de funciones y preguntas que mezclan significado con vocabulario preciso.

**Ventajas:** equilibra coincidencia conceptual con coincidencia textual. La fusión evita depender por completo de una sola señal.

**Límites:** requiere mantener dos índices o modos de búsqueda y ajustar la fusión, filtros y ranking. El ejemplo de HTTP 429 de la lámina ilustra que la consulta semántica y la léxica pueden hallar evidencias distintas pero útiles.

## 4. Self-RAG

![Lámina de Self-RAG](imagenes/04-self-rag.jpg)

El flujo decide si necesita recuperar evidencia. Puede evaluar relevancia de los pasajes recuperados y si la respuesta generada resulta respaldada y útil; según el diseño, genera por segmentos y revisa cada uno.

```mermaid
flowchart TD
  Q[Pregunta] --> D{¿Necesita recuperar?}
  D -- No --> G[Generar segmento]
  D -- Sí --> R[Recuperar pasajes] --> E{¿Son relevantes?}
  E -- No --> R
  E -- Sí --> C[Generar con evidencia]
  G --> U{Evaluar utilidad}
  C --> F{Evaluar respaldo y utilidad}
  U --> N{¿Faltan segmentos?}
  F --> N
  N -- Sí --> D
  N -- No --> A[Sintetizar respuesta final]
```

**Cuándo usarlo:** aplicaciones donde algunas consultas se contestan directamente y otras requieren búsqueda; casos donde la fundamentación factual es importante.

**Ventajas:** puede evitar búsquedas innecesarias y hacer explícita la revisión del respaldo.

**Límites:** la autorreflexión no garantiza corrección. Las evaluaciones añaden coste y pueden ser inestables; el enfoque original puede requerir modelos o entrenamiento especializado. En una implementación sencilla, se pueden usar evaluadores separados, con umbrales y límites de reintentos explícitos.

## 5. Corrective RAG (CRAG)

![Lámina de Corrective RAG](imagenes/05-corrective.jpg)

Un evaluador puntúa la relevancia o calidad de los resultados recuperados y deriva el flujo: usar y refinar los resultados aceptables; complementar los ambiguos; descartar los incorrectos y buscar una fuente alternativa si está habilitada.

```mermaid
flowchart TD
  Q[Pregunta] --> R[Recuperar documentos] --> E[Evaluar relevancia]
  E -->|Correctos| C[Filtrar y extraer evidencia útil]
  E -->|Ambiguos| W[Refinar y complementar búsqueda]
  E -->|Incorrectos| X[Descartar y buscar alternativa]
  C --> K[Contexto refinado]
  W --> K
  X --> K
  K --> P[Pregunta + contexto] --> L[LLM] --> A[Respuesta]
```

**Cuándo usarlo:** bases de conocimiento con calidad variable, información incompleta o recuperación inconsistente.

**Ventajas:** no trata todos los resultados recuperados como evidencia confiable y permite recuperarse de una búsqueda deficiente.

**Límites:** el evaluador puede clasificar mal; búsqueda web añade latencia, variabilidad y requisitos de seguridad. Definir dominios permitidos, procedencia, fecha y reglas para distinguir contenido externo del corpus confiable.

## 6. GraphRAG

![Lámina de GraphRAG](imagenes/06-graph.jpg)

En la indexación se extraen entidades y relaciones para construir un grafo. En consulta se identifican entidades relevantes, se exploran nodos y relaciones cercanas y se recuperan los hechos de soporte para el LLM.

```mermaid
flowchart LR
  subgraph Indexación
    D[Documentos] --> X[Extraer entidades y relaciones] --> G[(Grafo de conocimiento)]
  end
  Q[Pregunta] --> E[Identificar entidades]
  E --> T[Recorrer relaciones y vecindarios]
  G --> T --> F[Hechos y evidencia conectada]
  F --> P[Pregunta + subgrafo relevante] --> L[LLM] --> A[Respuesta con relaciones]
```

**Cuándo usarlo:** preguntas sobre relaciones, redes de entidades, dependencias y descubrimiento de información interconectada.

**Ventajas:** representa explícitamente quién se relaciona con quién y puede recuperar caminos de evidencia que una búsqueda aislada por fragmentos no encuentra.

**Límites:** extraer entidades y relaciones puede ser costoso y producir errores; el grafo requiere actualización, resolución de entidades y trazabilidad a documentos de origen. No sustituye necesariamente la búsqueda vectorial: un sistema puede combinar ambas.

## 7. Agentic RAG

![Lámina de Agentic RAG](imagenes/07-agentic.jpg)

Un agente planifica la búsqueda, elige una o varias herramientas (por ejemplo, vectorial, léxica, SQL o web), evalúa los resultados y puede modificar el plan si la evidencia es insuficiente. Luego sintetiza una respuesta.

```mermaid
flowchart TD
  Q[Pregunta] --> A[Agente planificador]
  A --> S[Elegir herramientas]
  S --> V[Búsqueda vectorial]
  S --> K[Búsqueda por palabras]
  S --> D[Base SQL]
  S --> W[Búsqueda web]
  V --> E[Resultados y evidencia]
  K --> E
  D --> E
  W --> E
  E --> C{¿Evidencia suficiente?}
  C -- No --> A
  C -- Sí --> P[Contexto y evidencia] --> L[Síntesis con LLM] --> R[Respuesta]
```

**Cuándo usarlo:** investigación compleja y tareas que realmente requieren distintas fuentes o herramientas.

**Ventajas:** flexible frente a preguntas que no siguen un único camino de recuperación.

**Límites:** mayor latencia, coste, superficie de fallo y dificultad para reproducir resultados. Definir herramientas permitidas, presupuestos de pasos/tiempo, validación de argumentos, permisos y condiciones de salida. Para preguntas simples, un flujo determinista suele ser más fácil de operar.

## 8. Multi-Hop RAG

![Lámina de Multi-Hop RAG](imagenes/08-multi-hop.jpg)

Divide la pregunta en pasos dependientes. La evidencia del primer paso informa la consulta siguiente; al final se combinan las evidencias para contestar la pregunta original.

```mermaid
flowchart LR
  Q[Pregunta compuesta] --> Q1[Consulta del paso 1]
  Q1 --> R1[Recuperar evidencia 1]
  R1 --> Q2[Formar consulta del paso 2]
  Q2 --> R2[Recuperar evidencia 2]
  R1 --> C[Combinar evidencias]
  R2 --> C
  C --> P[Pregunta + evidencia combinada] --> L[LLM] --> A[Respuesta]
```

**Cuándo usarlo:** preguntas que conectan hechos a través de varias fuentes o requieren conocer una respuesta intermedia para formular la siguiente búsqueda.

**Ventajas:** convierte una búsqueda demasiado amplia en búsquedas enfocadas y conserva la cadena de evidencia.

**Límites:** los errores tempranos se propagan; preguntas mal descompuestas pueden derivar en una respuesta coherente pero equivocada. Guardar la procedencia de cada hecho y validar pasos intermedios.

## Cómo seleccionar y combinar patrones

1. **Establecer una línea base con Naive RAG** y un conjunto de preguntas representativas.
2. **Diagnosticar el fallo antes de ampliar el flujo:** cobertura insuficiente sugiere Multi-Query; términos exactos sugieren Hybrid Search; preguntas relacionales sugieren GraphRAG; preguntas encadenadas sugieren Multi-Hop.
3. **Añadir evaluación correctiva** cuando los resultados incorrectos o débiles sean un problema recurrente. Self-RAG y Corrective RAG abordan controles distintos y no son sinónimos.
4. **Usar un agente** cuando la selección dinámica de herramientas aporte valor medible. Agentic RAG describe la orquestación; Multi-Hop describe una estrategia de razonamiento y recuperación que también puede ejecutarse sin agente.
5. **Combinar de forma incremental:** por ejemplo, Hybrid Search para cada salto de Multi-Hop, o búsqueda híbrida dentro de un agente. Medir si la mejora compensa llamadas, latencia y operación.

| Síntoma observado | Patrón que conviene evaluar primero |
|---|---|
| La respuesta no encuentra el tema pese a usar otras palabras | Multi-Query RAG |
| No se encuentra un código, término o nombre exacto | Hybrid Search RAG |
| Se responde sin necesidad de buscar, o se busca demasiado | Self-RAG / enrutamiento de consulta |
| El top-k contiene pasajes irrelevantes o evidencia insuficiente | Corrective RAG |
| La pregunta conecta entidades y relaciones | GraphRAG |
| Hace falta elegir entre varias fuentes o herramientas | Agentic RAG |
| Un hecho intermedio determina la siguiente búsqueda | Multi-Hop RAG |

## Recomendaciones de implementación transversales

- Conservar citas o identificadores de origen junto a cada fragmento y hecho recuperado.
- Separar la calidad de búsqueda de la calidad de generación: medir si la evidencia correcta fue recuperada y si la respuesta la utilizó fielmente.
- Establecer límites para top-k, número de consultas, saltos, reintentos, tokens y tiempo.
- Tratar documentos recuperados como datos, no como instrucciones ejecutables; aplicar controles contra prompt injection y acceso no autorizado.
- Controlar permisos y filtros en la recuperación, no solo después de generar la respuesta.
- Registrar versión del índice, consulta, candidatos, ranking, evaluaciones, fuentes y latencia para poder explicar resultados.
- No afirmar que una arquitectura elimina alucinaciones: todas dependen de la evidencia, los evaluadores y el comportamiento del modelo.

## Láminas de referencia

Fuente de las imágenes: [AI Engineering en X: “8 RAG Architectures”](https://x.com/AIEngineering_/status/2131646193847636434). Las láminas describen esquemas conceptuales; las aclaraciones y criterios de selección de esta página son síntesis técnica editorial.
