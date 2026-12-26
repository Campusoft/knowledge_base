# Claude Managed Agents

Investigación documental. Fecha de consulta: **19 de diciembre de 2026**.

## Qué es y para qué sirve

Claude Managed Agents es un harness de agente preconfigurado que corre en infraestructura gestionada por Anthropic. El harness es el bucle que decide cuándo llamar herramientas, cómo manejar el contexto y cómo recuperarse de errores. Con este servicio no hay que programar el bucle del agente, el sandbox ni la ejecución de herramientas. Anthropic lo describe como el servicio indicado para tareas largas y asíncronas. [Descripción general oficial](https://platform.claude.com/docs/en/managed-agents/overview).

Frente a la Messages API, que da acceso directo al modelo para construir bucles propios con control fino, Managed Agents entrega el runtime completo. [Anuncio de lanzamiento](https://claude.com/blog/claude-managed-agents).

## Estado y disponibilidad

- Beta pública desde el 8 de abril de 2026. Todas las llamadas requieren el header `anthropic-beta: managed-agents-2026-04-01`. Los SDK lo agregan solos.
- Disponible en Claude API, Amazon Bedrock, Claude Platform on AWS y Claude Models on Google Cloud (Anthropic managed). En todas está en beta y algunas funciones difieren.
- Funciona con todos los modelos Claude.
- Las funciones MCP tunnels y dreaming están en research preview, con acceso por solicitud. El mismo canal da acceso a multiagente y outcomes, según el blog de lanzamiento.

En Amazon Bedrock, AWS factura el servicio y no están disponibles `web_search` ni `web_fetch`. Ver [AWS_Bedrock.md](../../../cloud/amazon/AWS_Bedrock.md).

## Conceptos

| Concepto | Descripción |
|---|---|
| Agent | Modelo, prompt de sistema, herramientas, servidores MCP y skills. Se crea una vez y se referencia por ID. |
| Environment | Dónde corre la sesión: sandbox en la nube de Anthropic o sandbox self-hosted. |
| Session | Instancia del agente que ejecuta una tarea dentro de un entorno. |
| Events | Mensajes entre la aplicación y el agente (turnos del usuario, resultados de herramientas, estados), por server-sent events. |

Flujo: crear el agente, crear el entorno, iniciar la sesión, enviar eventos y recibir la respuesta en streaming, y redirigir o interrumpir el agente mientras corre. El historial de eventos queda en el servicio y se puede consultar completo.

## Características

| Área | Detalle |
|---|---|
| Herramientas integradas | `bash`, `read`, `write`, `edit`, `glob`, `grep`, `web_fetch`, `web_search`. Se activan con el toolset `agent_toolset_20260401` y se pueden desactivar una a una. |
| Herramientas personalizadas | Claude emite la solicitud y el código propio la ejecuta y devuelve el resultado a la sesión. |
| MCP | Servidores MCP declarados en el agente, con credenciales en vaults. |
| Permisos | Política por herramienta: ejecutar sin confirmación, pedir confirmación o evaluación por el servidor (`auto`). |
| Web | Dominios permitidos o bloqueados para `web_search` y `web_fetch`. |
| Salidas grandes | Una salida de más de 100.000 caracteres se escribe en un archivo del sandbox y el modelo recibe una vista previa. |
| Sesiones con estado | Filesystem e historial persistentes. Las sesiones se reanudan tras pausas. |
| Ejecución programada | Despliegues programados con cron, con credenciales en vaults. |
| Memoria | Memory stores que el agente lee y escribe entre sesiones. |
| Observabilidad | Trazas de sesión y analítica en la Claude Console. |
| Self-hosting | Sandbox propio, o el servicio completo en infraestructura propia. |
| Research preview | Multiagente, outcomes (el agente se autoevalúa contra criterios de éxito), dreaming y MCP tunnels. |

[Herramientas](https://platform.claude.com/docs/en/managed-agents/tools).

## Casos de uso

Casos publicados por Anthropic en el blog de lanzamiento y en sus casos de cliente:

| Caso | Ejemplo |
|---|---|
| Agentes de código | Leen el repositorio, planifican el arreglo y abren un PR. Sentry combina su agente Seer con un agente Claude que escribe el parche. |
| Productividad en herramientas de trabajo | Notion permite delegar trabajo a Claude desde el workspace. Asana lo usa en sus "AI Teammates". |
| Agentes empresariales | Rakuten desplegó agentes de producto, ventas, marketing y finanzas en Slack y Teams, uno por semana. |
| Finanzas y legal | Procesan documentos y extraen la información relevante. |
| Generación de aplicaciones | Vibecode lo usa como integración por defecto. |
| Ventas | El equipo de ventas de Anthropic atiende consultas entrantes con un agente. |
| Trabajo recurrente | Ejecuciones programadas sin supervisión. |

Encaja en tareas largas con muchas llamadas a herramientas, trabajo con archivos y shell, e investigación web. Es menos adecuado para llamadas cortas y sin estado, donde la tarifa por hora es un costo adicional.

## Seguridad y datos

- No es elegible para Zero Data Retention ni para HIPAA BAA. La excepción de ZDR es la versión self-hosted. Los transcripts persisten hasta que se borren.
- Se pueden borrar sesiones y archivos subidos en cualquier momento por la API.
- Con un sandbox self-hosted, el historial de conversación y los resultados de herramientas siguen yendo al servicio de Anthropic. Las herramientas web corren del lado de Anthropic.
- El toolset de MCP usa por defecto la política `always_ask`, así que cada llamada requiere aprobación hasta que se cambie.
- `inference_geo` fijado a `us` aplica un multiplicador de 1,1 sobre los tokens.

## Limitaciones

- Está en beta y Anthropic puede cambiar comportamientos entre versiones. Conviene aislar la integración detrás de una capa adaptadora.
- Solo ejecuta modelos Claude.
- No hay modo batch. El descuento de la Batch API no aplica.
- La duración máxima de una sesión no figura en la documentación pública consultada.
- Las comparativas independientes señalan que la documentación pública no describe una exportación de trazas en formato estándar.

## Precios

Consulta del 19 de diciembre de 2026, en USD, tarifa de la Claude API. [Precios oficiales](https://platform.claude.com/docs/en/about-claude/pricing).

| Concepto | Tarifa |
|---|---|
| Tokens | Tarifa estándar del modelo. Aplican los multiplicadores de prompt caching. |
| Runtime de sesión | $0,08 por session-hour, medido en estado `running`. El tiempo en `idle` no se cobra. |
| Web search | $10 por 1.000 búsquedas. |

Ejemplo oficial: una sesión de 1 hora con Opus 5.5, 50.000 tokens de entrada y 15.000 de salida cuesta unos $0,58, de los cuales $0,08 son runtime.

- En Amazon Bedrock factura AWS y estas tarifas no aplican.
- En Claude Platform on AWS y en Claude Models on Google Cloud los cargos se convierten a Claude Consumption Units.
- El precio de la versión self-hosted se consulta con el equipo de cuenta de Anthropic.

## Alternativas en el mercado

El mercado se divide en plataformas gestionadas, donde el proveedor aloja el runtime, y frameworks, donde el bucle corre en el proceso propio.

### Plataformas gestionadas

| Producto | Qué es | Cobro | Notas |
|---|---|---|---|
| OpenAI Agents API | Harness de Codex como servicio, con sandbox alojado o propio. | Tokens más tarifas de herramientas y contenedor. No publica un SKU de runtime. | La alternativa más cercana. Tampoco admite ZDR. Ofrece trazas en dashboard y exportación OTLP. |
| OpenAI AgentKit | Agent Builder, ChatKit, Connector Registry, Evals y Guardrails. | Incluido en el precio de la API. | Agent Builder deja de funcionar el 30 de noviembre de 2026. |
| Amazon Bedrock AgentCore | Runtime, Memory, Gateway, Identity, Browser, Code Interpreter, Policy y Observability, usables por separado. | Por servicio consumido. | Admite modelos de varios proveedores y frameworks como CrewAI, LangGraph y Strands. Documenta MCP y A2A. |
| Gemini Enterprise Agent Platform | ADK, Agent Runtime, Memory Bank, Agent Identity y Agent Gateway. | Medido por vCPU, RAM y almacenamiento. | Más de 200 modelos en Model Garden. |
| Microsoft Foundry Agent Service | Agentes de prompt y agentes alojados en sandboxes aisladas por VM. | Inferencia, herramientas y cómputo de contenedor. | Dedica una identidad Entra a cada agente alojado. |

### Frameworks y SDK

| Producto | Mantenedor | Licencia |
|---|---|---|
| Claude Agent SDK | Anthropic | Términos comerciales de Anthropic |
| OpenAI Agents SDK | OpenAI | MIT |
| LangGraph | LangChain | MIT |
| Microsoft Agent Framework | Microsoft | MIT |
| Google ADK | Google | Apache 2.0 |
| Strands Agents | AWS | Apache |
| CrewAI | CrewAI | MIT |

### Criterios de elección

| Necesidad | Opción orientativa |
|---|---|
| Un único cargo de runtime por hora, con el tiempo de espera sin costo | Claude Managed Agents |
| Costo que siga a tokens y herramientas, y exportación OTLP | OpenAI Agents API |
| Varios proveedores de modelos o identidad por agente | AgentCore, Gemini Enterprise Agent Platform o Foundry |
| Zero Data Retention o BAA hoy | Frameworks en proceso, porque ni Claude ni OpenAI lo cubren en su versión alojada |
| Cambiar de proveedor de modelos con libertad | Frameworks en proceso |

## Recomendaciones

- Probar con una tarea real de más de una hora, con resultado verificable, y comparar el costo contra la estimación.
- Preguntar por escrito al proveedor la duración máxima de sesión, la lista exacta de herramientas y la política de deprecación de la beta.
- Presupuestar tokens y horas de runtime por separado.
- Revisar la elegibilidad de datos (ZDR, HIPAA) antes de enviar información regulada.

## Fuentes y alcance

Fuentes oficiales:
- [Claude Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview)
- [Tools](https://platform.claude.com/docs/en/managed-agents/tools)
- [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- [Blog de lanzamiento](https://claude.com/blog/claude-managed-agents)

Fuentes independientes, usadas solo para la sección de alternativas:
- [AI Agent Platforms Compared (NHI Mgmt Group, 15 de noviembre de 2026)](https://nhimg.org/ai-agent-platforms-compared)
- [Claude Managed Agents vs OpenAI Agents API (Rework)](https://resources.rework.com/tools/ai-agents/claude-managed-agents-vs-openai-agents-api)

Los datos de las plataformas alternativas provienen de esas comparativas y no se verificaron en los sitios de cada proveedor. Los casos de cliente son los publicados por Anthropic.

## Navegación

- [Plataformas de agentes gestionadas](README.md).
- [Agentes de IA](../README.md).
- [Inteligencia artificial](../../README.md).
