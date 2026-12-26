# Plataformas de IA gestionadas

> Documento revisado: 2026-12-07
> Alcance: qué es una plataforma gestionada de IA, qué componentes ofrece, casos de uso y productos de referencia.

## Descripción

Una **plataforma gestionada de IA** es un servicio de un proveedor cloud o de datos que da acceso a modelos de IA por API y las herramientas para construir, desplegar y gobernar aplicaciones con ellos. El proveedor opera la infraestructura (GPU, escalado, disponibilidad, parches). El cliente paga por uso o por capacidad reservada y no administra servidores.

Cubre IA generativa (LLM, imágenes, voz) y también IA clásica (visión, lenguaje, predicción, ML a medida). Se ubica entre dos extremos:

- **Más abajo**: infraestructura propia (GPU, vLLM, Ollama). Más control y más operación.
- **Más arriba**: aplicaciones de IA ya hechas (asistentes, copilotos). Menos control.

No son frameworks de agentes (LangChain), ni gateways de IA (LiteLLM, AI Gateway), ni modelos. Los frameworks y los gateways se usan sobre estas plataformas.

---

## Componentes

| Componente | Qué debe ofrecer |
|---|---|
| Catálogo de modelos | Modelos propios y de terceros accesibles con una API común. Versionado y política de retiro |
| Inferencia | Modos bajo demanda, por lotes (batch), capacidad reservada, y opciones de latencia o costo. Streaming |
| Despliegue y ubicación | Elección de región o zona de datos. Opción de endpoints dedicados o cómputo propio para modelos abiertos |
| Conocimiento y RAG | Ingesta de documentos, embeddings, almacén vectorial, reranking y citas |
| Agentes y herramientas | Ejecución de agentes con llamadas a herramientas, APIs y servidores MCP. Memoria y sesiones |
| Guardrails | Filtros de contenido, datos sensibles (PII), temas denegados y protección contra prompt injection |
| Personalización | Fine-tuning, destilación e importación de modelos propios |
| Evaluación | Comparación de modelos y prompts con métricas, jueces LLM y revisión humana |
| Observabilidad | Trazas, métricas de tokens, latencia y costo, registro de invocaciones |
| Seguridad y red | Identidad y permisos por proyecto o aplicación, endpoints privados, cifrado con claves propias |
| Gobierno y cumplimiento | Políticas por región, modelo y tipo de despliegue. Certificaciones y garantías sobre el uso de datos |
| Gestión de costos | Cuotas, presupuestos, etiquetado y reparto de costos por equipo |
| Herramientas de desarrollo | Portal, SDK, CLI, plantillas e infraestructura como código |
| Servicios de IA preconstruidos | APIs listas para voz, visión, lenguaje, traducción y extracción de documentos |

La profundidad de cada componente varía entre proveedores. Al elegir, conviene verificar los componentes que la aplicación realmente usa.

---

## Casos de uso

- Asistentes y chatbots corporativos con RAG sobre documentación interna.
- Agentes que ejecutan acciones en sistemas internos.
- Procesamiento de documentos: facturas, contratos, formularios.
- Clasificación, extracción de entidades y enrutamiento de tickets.
- Generación y revisión de código.
- Resumen de llamadas, reuniones y correos. Transcripción y voz en tiempo real.
- Búsqueda semántica con embeddings y reranking.
- Procesos masivos nocturnos (clasificación o enriquecimiento) con modo batch.
- Entornos con residencia de datos o cumplimiento estricto.
- Evaluación y comparación de varios modelos antes de elegir uno.

---

## Productos y proveedores

Solo se listan plataformas consolidadas. Los productos con enlace tienen documento en este repositorio.

| Proveedor | Producto | Documento |
|---|---|---|
| AWS | Amazon Bedrock | [AWS_Bedrock.md](../../cloud/amazon/AWS_Bedrock.md) |
| AWS | Amazon SageMaker AI (ML a medida) | |
| Microsoft Azure | Microsoft Foundry | [microsoft-foundry.md](../../cloud/azure/microsoft-foundry.md) |
| Microsoft Azure | Azure Machine Learning (ML a medida) | |
| Google Cloud | Vertex AI | |
| Cloudflare | Workers AI | [Servicios-Cloudflare.md](../../cloud/Cloudflare/Servicios-Cloudflare.md) |
| Databricks | Mosaic AI | |
| Snowflake | Snowflake Cortex AI | |
| IBM | watsonx | |
| Oracle | OCI Generative AI | |
| Hugging Face | Inference Endpoints | |

### Complementos que se usan sobre estas plataformas

- [AI Gateway](../ai-gateway/README.md): proxy para unificar proveedores, claves, costos y fallback.
- [LangChain](../LangChain/README.md): framework de agentes y RAG.
- [RAG](../RAG/README.md) y [MCP](../MCP.md): conceptos y protocolo de herramientas.
- [Observabilidad](../observabilidad/README.md): trazas y evaluación independientes del proveedor.
