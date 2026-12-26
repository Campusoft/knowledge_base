# Langfuse

> Alcance: conceptos, características, componentes, arquitectura, casos de uso, formas de registrar información y recomendaciones para observar, evaluar y gestionar aplicaciones LLM con Langfuse.

## Resumen

**Langfuse** es una plataforma de código abierto para ingeniería de aplicaciones LLM. Combina observabilidad (trazas), evaluación, gestión de prompts, conjuntos de datos y métricas. Puede usarse como servicio administrado (Langfuse Cloud) o autoalojarse en infraestructura propia.

A diferencia de una herramienta APM general, entiende conceptos propios de IA: tokens, costo por modelo, pares prompt/respuesta, scores de calidad y versiones de prompts.

Las versiones de SDK y servidor cambian con frecuencia (al revisar este documento: Python SDK v5 y JS/TS SDK v6, que requieren Langfuse v4). Verificar la [documentación oficial](https://langfuse.com/docs) y la [matriz de compatibilidad](https://langfuse.com/docs/compatibility) antes de implementar.

## Conceptos

| Concepto | Descripción |
|---|---|
| **Observation** | Paso individual de la aplicación: llamada a un LLM, herramienta, recuperación o lógica propia. Se anidan para reflejar la estructura de la ejecución. Equivale a un span de OpenTelemetry. |
| **Tipos de observation** | `span`, `generation` (llamada a un modelo, con tokens y costo), `event`, y otros específicos para agentes, herramientas, recuperación, etc. |
| **Trace** | Una solicitud u operación completa (por ejemplo, una interacción de chat de la pregunta a la respuesta). Agrupa las observations que comparten el mismo `trace_id`. |
| **Session** | Agrupación opcional de traces de una misma interacción, típicamente una conversación multi-turno. |
| **Atributos** | `user_id`, `session_id`, `tags`, `metadata`, `environment`, `release` y `version`. Se propagan a todas las observations del trace. |
| **Score** | Valor de calidad asociado a un trace, observation o sesión. Puede ser numérico, categórico o booleano, y proviene de código, usuarios, anotadores o un LLM como juez. |
| **Prompt** | Plantilla versionada, almacenada en Langfuse, con etiquetas (por ejemplo `production`) para cambiar de versión sin redesplegar. |
| **Dataset** | Conjunto de casos de entrada y salida esperada para evaluar cambios de forma repetible. |
| **Experiment** | Ejecución de una aplicación sobre un dataset, con scores para comparar prompts, modelos o configuraciones. |

Modelo de datos simplificado:

```text
Session (opcional)
  └── Trace
        └── Observation (span / generation / event ...)
              └── Observation anidada ...
Score → asociado a trace, observation o sesión
```

## Características

- **Trazado de aplicaciones LLM:** entradas, salidas, latencia, errores, tokens y costo, con vista jerárquica de cada ejecución.
- **Seguimiento de uso y costo:** cálculo por modelo a partir de tokens, con definición de precios para modelos propios o no reconocidos.
- **Sesiones y usuarios:** análisis de conversaciones y de actividad por usuario final.
- **Scores y evaluación:** scores manuales, por API/SDK, por anotación humana y LLM como juez sobre trazas de producción o experimentos.
- **Gestión de prompts:** versionado, etiquetas, caché en el cliente y vínculo entre prompt y trazas generadas.
- **Datasets y experimentos:** comparación repetible de cambios antes de pasar a producción.
- **Dashboards, métricas y alertas:** análisis de costo, latencia, volumen y calidad; avisos al cruzar umbrales.
- **Playground:** probar prompts y modelos con datos reales de trazas.
- **API pública, CLI y exportación:** acceso programático a trazas, prompts, datasets y scores.
- **Envío asíncrono:** los SDK encolan y envían por lotes en segundo plano, por lo que el impacto en la latencia de la aplicación es mínimo. Los errores del SDK se capturan y no deberían romper la aplicación.
- **Control de acceso:** organizaciones, proyectos y roles. Algunas funciones empresariales (por ejemplo SSO avanzado, auditoría) pueden requerir licencia.

Las funciones disponibles varían según versión y edición (Cloud, autoalojado abierto o con licencia).

## Componentes y servicios

Langfuse autoalojado se compone de dos contenedores de aplicación y cuatro servicios de almacenamiento.

| Componente | Imagen / tecnología | Responsabilidad |
|---|---|---|
| **Langfuse Web** | `langfuse/langfuse` | Interfaz web y API. Recibe datos de SDK y OpenTelemetry. |
| **Langfuse Worker** | `langfuse/worker` | Procesamiento asíncrono de eventos, evaluaciones y tareas en segundo plano. |
| **PostgreSQL** | Base transaccional | Usuarios, proyectos, prompts, configuración, datasets. |
| **ClickHouse** | Base analítica | Trazas, observations y scores (consultas y agregaciones rápidas). |
| **Redis / Valkey** | Caché y cola | Colas de trabajo entre Web y Worker, y caché. |
| **S3 / Blob storage** | Almacenamiento de objetos | Eventos crudos y adjuntos multimodales. |
| **Proveedor LLM** (opcional) | API externa | Usado por evaluaciones LLM como juez y por el Playground. |

## Arquitectura

```text
Aplicación / agente / pipeline RAG
    └── SDK Langfuse, integración nativa u OpenTelemetry (OTLP)
        └── Cola y lotes en segundo plano
            └── Langfuse Web (API / ingesta)
                ├── S3 / Blob: evento crudo
                └── Redis / Valkey: cola
                    └── Langfuse Worker
                        ├── ClickHouse: trazas, observations, scores
                        └── PostgreSQL: metadatos y configuración
Usuarios ── Langfuse Web (UI) ── PostgreSQL / ClickHouse
```

Flujo de una traza:

1. La aplicación crea observations con un SDK, una integración o instrumentación OpenTelemetry.
2. El cliente envía los datos de forma asíncrona y por lotes a Langfuse Web.
3. Web guarda el evento crudo en almacenamiento de objetos y lo encola.
4. El Worker procesa la cola y escribe los datos en ClickHouse.
5. La interfaz y la API consultan ClickHouse para trazas y métricas, y PostgreSQL para configuración.

### Opciones de despliegue

| Opción | Uso recomendado | Responsabilidad |
|---|---|---|
| **Langfuse Cloud** | Inicio rápido, sin operar infraestructura | Administrada por Langfuse |
| **Docker Compose** | Desarrollo local y pruebas | Una sola VM, sin alta disponibilidad, escalamiento ni respaldos |
| **Kubernetes (Helm)** o plantillas para AWS, Azure y GCP | Producción autoalojada | Infraestructura propia |

## Casos de uso

1. **Depuración de respuestas incorrectas:** recorrer la traza para ubicar si el fallo está en recuperación, prompt, herramienta o modelo.
2. **Control de costo y latencia:** identificar los modelos, prompts, usuarios o funcionalidades que más consumen.
3. **Observación de agentes:** reconstruir la secuencia de decisiones y llamadas a herramientas.
4. **Análisis de RAG:** inspeccionar documentos recuperados y su efecto en la respuesta.
5. **Evaluación continua en producción:** aplicar LLM como juez o anotación humana sobre una muestra de trazas y seguir los scores en el tiempo.
6. **Pruebas de regresión:** ejecutar experimentos sobre un dataset antes de cambiar prompt o modelo.
7. **Gestión de prompts sin redespliegue:** publicar una versión nueva mediante etiquetas, con trazabilidad de cuál se usó.
8. **Análisis de conversaciones:** revisar sesiones multi-turno y feedback de usuarios.
9. **Observabilidad detrás de un gateway:** recibir trazas desde LiteLLM u otro gateway de IA (ver [LiteLLM](../ai-gateway/litellm.md)).

## Formas de registrar información (adaptadores)

| Forma | Cómo funciona | Cuándo usarla |
|---|---|---|
| **SDK Python / JS-TS** | Decoradores o funciones (`observe`, `startObservation`, etc.) para crear observations y trazas personalizadas. Basados en OpenTelemetry. | Instrumentación propia y control fino de datos. También necesario para prompts y evaluación desde código. |
| **Integraciones nativas** | Reemplazo de cliente o callback para librerías conocidas: OpenAI SDK, LangChain/LangGraph, LlamaIndex, Vercel AI SDK, entre otras. | Obtener trazas con pocos cambios de código. |
| **OpenTelemetry (OTLP)** | Langfuse expone un endpoint OTLP. Se usan exportadores y librerías de auto-instrumentación de OpenTelemetry. | Otros lenguajes (por ejemplo .NET, Java, Go), o estándares corporativos de telemetría. |
| **Gateways de IA** | LiteLLM y gateways similares envían trazas mediante callback o integración. | Registro centralizado de todas las llamadas a modelos, sin tocar cada aplicación. |
| **Frameworks de agentes y no-code** | Integraciones para frameworks de agentes y herramientas como Flowise, Langflow o Dify. | Plataformas que ya no permiten instrumentación manual. |
| **API pública** | Endpoints REST y CLI para scores, datasets y prompts. | Registrar scores o feedback de usuario desde el backend o el frontend, y automatizaciones. |

Notas:

- El endpoint de ingesta propio (`/api/public/ingestion`) está en proceso de retiro en Langfuse Cloud para todo excepto scores. Para integraciones nuevas, usar SDK u OpenTelemetry.
- Con cualquiera de las formas, el SDK o exportador debe vaciar su cola (`flush`/`shutdown`) antes de terminar procesos de corta vida, como funciones serverless, scripts y jobs.
- Para .NET no existe un SDK oficial de Langfuse. La vía habitual es OpenTelemetry con exportador OTLP hacia el endpoint de Langfuse, y la API REST para scores.

### Ejemplo mínimo con Python (referencial)

```python
from langfuse import observe, get_client

@observe()  # crea un trace/observation por ejecución
def responder(pregunta: str) -> str:
    # llamada al modelo, recuperación, herramientas...
    return "respuesta"

responder("¿Qué es Langfuse?")
get_client().flush()  # imprescindible en procesos de corta vida
```

Variables de entorno típicas: `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY` y `LANGFUSE_BASE_URL` (o `LANGFUSE_HOST` en versiones anteriores). Confirmar nombres y API en la documentación de la versión usada, porque cambian entre versiones mayores.

## Qué no resuelve por sí solo

- No garantiza que las respuestas del modelo sean correctas. Aporta datos y herramientas para medirlas.
- No instrumenta automáticamente todo. Hay que elegir qué observations registrar.
- No reemplaza el monitoreo de infraestructura, disponibilidad ni la auditoría de seguridad.
- No define criterios de evaluación ni valida a los jueces LLM. Eso lo hace el equipo.
- No aplica por sí solo políticas de privacidad sobre el contenido registrado.

## Limitaciones y riesgos

- **Datos sensibles:** prompts y respuestas pueden contener datos personales o confidenciales. Se almacenan en Langfuse.
- **Costo operativo del autoalojamiento:** requiere operar PostgreSQL, ClickHouse, Redis y almacenamiento de objetos, con respaldos, actualizaciones y escalamiento.
- **Volumen:** trazas con entradas y salidas grandes aumentan el almacenamiento y el costo.
- **Cambios entre versiones mayores:** SDK y servidor tienen requisitos de compatibilidad (por ejemplo, SDK recientes requieren servidor v4).
- **Costos calculados:** el costo se estima con tokens y tabla de precios. Puede diferir de la factura real del proveedor.
- **Funciones con licencia:** algunas capacidades empresariales requieren clave de licencia en autoalojamiento.

## Recomendaciones

### Instrumentación

1. Usar un trace por solicitud de negocio y observations anidadas por paso relevante (modelo, recuperación, herramienta).
2. Asignar siempre `session_id` en aplicaciones conversacionales y `user_id` cuando sea posible, usando un identificador seudónimo.
3. Separar datos con `environment` (`development`, `staging`, `production`) y usar proyectos distintos por aplicación o nivel de aislamiento requerido.
4. Registrar `release` o `version` de la aplicación y vincular las trazas con la versión del prompt.
5. Usar `tags` para categorías de baja cardinalidad (funcionalidad, endpoint) y `metadata` para detalles.
6. Nombrar observations de forma estable y descriptiva para poder filtrar y agregar.
7. Preferir OpenTelemetry cuando ya exista una estrategia de telemetría corporativa o el lenguaje no tenga SDK de Langfuse.

### Seguridad y privacidad

1. Enmascarar o excluir datos personales y secretos antes de enviarlos (funciones de masking del SDK o filtros en el exportador).
2. Guardar las claves públicas y secretas en un gestor de secretos, nunca en el código ni en el repositorio. Usar claves distintas por entorno.
3. Definir retención de datos y roles de acceso por proyecto.
4. En autoalojamiento: restringir el acceso de red a PostgreSQL, ClickHouse, Redis y almacenamiento; habilitar TLS y respaldos.

### Evaluación y operación

1. Empezar con scores simples (feedback de usuario, validaciones por código) y añadir LLM como juez después de validarlo contra anotaciones humanas.
2. Mantener un dataset de casos representativos, incluyendo fallos reales de producción, y ejecutar experimentos antes de cambiar prompt o modelo.
3. Revisar dashboards de costo, latencia y calidad con regularidad y definir alertas sobre los umbrales importantes.
4. Para producción autoalojada, usar Kubernetes/Helm o las plantillas de nube. No usar Docker Compose para cargas productivas.
5. En procesos de corta vida, ejecutar `flush` antes de salir.
6. Hacer una PoC con datos no sensibles antes de decidir entre Cloud y autoalojamiento.

### Cuándo elegir Langfuse frente a alternativas

- **Langfuse:** se prefiere código abierto, autoalojamiento, gestión de prompts y evaluación integrados con la observabilidad.
- **Phoenix:** se prioriza el análisis local o basado en OpenTelemetry (ver [Phoenix y OpenTelemetry](phoenix-opentelemetry.md)).
- **LangSmith:** el stack se basa en LangChain/LangGraph y se acepta una plataforma gestionada (ver [LangSmith](../LangChain/LangSmith.md)).

## Referencias

- [Documentación de Langfuse](https://langfuse.com/docs)
- [Conceptos y modelo de datos](https://langfuse.com/docs/observability/data-model)
- [Autoalojamiento](https://langfuse.com/docs/self-hosting)
- [SDKs de Langfuse](https://langfuse.com/docs/observability/sdk/overview)
- [Integración con OpenTelemetry](https://langfuse.com/integrations/native/opentelemetry)
