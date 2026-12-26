# Amazon Bedrock

Servicio gestionado de AWS que da acceso por API a modelos fundacionales (FM) de varios proveedores, más las herramientas para construir aplicaciones de IA generativa (RAG, agentes, guardrails, evaluación, personalización). No hay servidores que administrar. AWS no usa tus prompts ni respuestas para entrenar los modelos base.

**Fecha de corte de precios y datos: 2026-11-24.** Los precios cambian con frecuencia y por región; validar siempre antes de presupuestar.

Fuentes:
- Precios (página): https://aws.amazon.com/bedrock/pricing/
- Precios (lista oficial JSON, usada para las cifras de este documento): https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrockFoundationModels/current/index.json (publicada 2026-11-23) y `.../AmazonBedrock/current/index.json`
- Documentación: https://docs.aws.amazon.com/bedrock/
- Calculadora: https://calculator.aws/

---

## 1. Características

| Capacidad | Qué ofrece |
|---|---|
| Catálogo de modelos | Anthropic (Claude), Amazon (Nova, Titan), Meta (Llama), Mistral, Cohere, DeepSeek, Google (Gemma), OpenAI (gpt-oss), Qwen, Moonshot (Kimi), MiniMax, NVIDIA, Writer, AI21, Stability AI, Luma AI, TwelveLabs, xAI, Z AI |
| APIs de inferencia | `Converse` / `ConverseStream` (API unificada entre modelos), `InvokeModel` / `InvokeModelWithResponseStream` (formato nativo del proveedor), endpoints compatibles con OpenAI según modelo |
| Knowledge Bases | RAG gestionado: ingesta desde S3, SharePoint, Confluence, etc., embeddings, almacén vectorial, reranking, recuperación (`Retrieve`, `RetrieveAndGenerate`) |
| Agents / AgentCore | Agentes que planifican y llaman herramientas (action groups, Lambda, MCP). AgentCore aporta runtime, gateway, memoria y observabilidad para agentes |
| Claude Managed Agents (preview) | Agente Claude autónomo con sesiones de larga duración, herramientas que corren en tu cuenta (AgentCore Runtime o máquina propia) y MCP vía AgentCore Gateway. Ver subsección más abajo |
| Guardrails | Filtros de contenido, temas denegados, filtros de palabras, datos sensibles (PII), contextual grounding, protección contra prompt attack. Aplicables a cualquier modelo, incluso fuera de Bedrock con `ApplyGuardrail` |
| Personalización | Fine-tuning, continued pre-training, reinforcement fine-tuning (según modelo), distillation, Custom Model Import |
| Prompt management | Prompt Manager, optimización de prompts, Intelligent Prompt Routing, prompt caching |
| Flows | Orquestación visual de prompts, modelos, KB y Lambda |
| Evaluación | Evaluación automática, con jueces LLM, RAG y humana |
| Data Automation | Extracción estructurada desde documentos, imágenes, audio y video |
| Marketplace | Modelos de terceros de nicho con despliegue en endpoints dedicados |

### Modos de inferencia

| Modo | Uso | Cobro |
|---|---|---|
| On-demand (Standard) | Carga variable, sin compromiso | Por tokens |
| Priority | Menor latencia garantizada | Standard + 75 % |
| Flex | Cargas tolerantes a latencia | Standard − 50 % |
| Batch | Procesos offline masivos, modelos seleccionados | Standard − 50 % |
| Reserved | Capacidad reservada 1 o 3 meses (modelos seleccionados) | Por TPM reservado |
| Provisioned Throughput | Rendimiento dedicado, obligatorio para algunos modelos personalizados | Por hora de model unit (contactar a AWS) |

### Cross-Region Inference (CRIS)
Perfiles de inferencia que enrutan la solicitud a varias regiones para ganar capacidad.
- **Global**: cualquier región comercial. Es la tarifa base.
- **Geo** (US, EU, APAC, etc.): se queda dentro de un área geográfica. Cuesta aproximadamente **10 % más** que Global en los modelos Claude revisados.
- **In-region**: solo la región del endpoint, para residencia de datos estricta.

### Claude Managed Agents (preview)

Servicio de Anthropic disponible en Bedrock que ejecuta Claude como agente autónomo para tareas largas de varios pasos (investigar un repositorio, procesar documentos, generar archivos). No hay que programar el bucle del agente ni la ejecución de herramientas. En Bedrock está en **preview** (beta en la API de Anthropic) y se rige por los términos de servicios beta de AWS.

Fuentes:
- AWS: https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html
- Limitaciones del preview: https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html
- Anthropic: https://platform.claude.com/docs/en/managed-agents/overview y https://platform.claude.com/docs/en/managed-agents/amazon-bedrock

**Conceptos**

| Concepto | Qué es |
|---|---|
| Agent | Definición versionada: modelo, prompt de sistema, herramientas, skills, servidores MCP y el rol IAM con el que corren sus sesiones |
| Environment | Dónde corren las herramientas: un sandbox de **AgentCore Runtime** en tu cuenta (un contenedor por sesión) o un sandbox **self-hosted** en una máquina propia. No hay API de entornos: la sesión indica el ARN del runtime |
| Session | Conversación con estado entre un agente y un entorno. Corre con el rol IAM del agente |
| Events | Mensajes que se envían a la sesión (`user.message`, `user.interrupt`) y lo que ella reporta (mensajes, llamadas a herramientas, cambios de estado). Se listan o se reciben en streaming |
| Memory stores | Memoria que los agentes leen y escriben, y que la aplicación también puede manejar |
| Project | Proyecto de Bedrock al que pertenecen agentes y sesiones. Se indica en el header `anthropic-workspace-id` (por defecto, `default`) |

**Dónde corre cada parte**

| Parte | Dónde |
|---|---|
| API, bucle del agente, historial de sesión e inferencia | Amazon Bedrock (operado por AWS) |
| Herramientas `bash` y de archivos | Tu cuenta: AgentCore Runtime o máquina propia. A Bedrock solo vuelven los resultados |
| Herramientas MCP | Tu AgentCore Gateway, con los permisos del rol de sesión (`bedrock-agentcore:InvokeGateway`) |
| Herramientas personalizadas y skills | Tu aplicación y tu entorno (imagen o almacenamiento montado) |

**Acceso**
- Endpoint por región: `https://bedrock.<región>.amazonaws.com/anthropic/v1`, con headers `anthropic-version: 2023-06-01` y `anthropic-beta: managed-agents-2026-04-01`.
- Solicitudes firmadas con SigV4 y credenciales de **rol IAM**. No se usa API key de Anthropic. Usuarios IAM o root reciben HTTP 403.
- Los SDK de Anthropic (`AnthropicBedrock`) firman por ti. El modelo se indica con el ID del perfil de inferencia (por ejemplo `us.anthropic.claude-sonnet-5-5`), no con el nombre corto.
- Regiones: us-east-1, us-east-2, us-west-2, ca-central-1, sa-east-1, eu-central-1, eu-west-1, eu-west-2, eu-north-1, ap-south-1, ap-northeast-2, ap-southeast-1, ap-southeast-2, ap-northeast-1.

**Cuándo usarlo**: tareas largas con muchas llamadas a herramientas, herramientas y datos que deben quedarse en tu cuenta AWS, sesiones con estado, ejecuciones programadas con EventBridge Scheduler. Si se necesita control fino del bucle, usar la API `Converse` o Bedrock Agents/AgentCore.

**Precio (preview)**: sin cargo adicional por el servicio. Se paga el uso de modelos Claude a tarifa Bedrock, AgentCore Runtime por el tiempo de sesión, y S3, ECR (imagen del tool runner) y CloudWatch Logs. Las llamadas con política de permisos `auto` también consumen tokens, porque Claude revisa cada llamada. El precio puede cambiar en la disponibilidad general.

**Limitaciones del preview**
- Es preview: la API, los nombres de acciones IAM y los endpoints pueden cambiar. No hay derechos de auditoría para el cliente hasta la disponibilidad general.
- El `bash` corre con el usuario del sistema operativo del tool runner, sin sandbox adicional. Puede leer sus archivos, usar su red y sus credenciales. Hay que limitar el rol y la red del runtime.
- Respecto a la API de Anthropic no están: API de entornos, vaults, presupuestos de sesión, API de archivos, herramientas `web_search` y `web_fetch` (usar Web Search Tool vía AgentCore Gateway), servidores MCP por URL (solo vía AgentCore Gateway), API de skills, recursos de sesión de archivos y repositorios GitHub, scheduled deployments (usar EventBridge Scheduler), outcomes y webhooks.
- Sin aislamiento entre usuarios dentro de un proyecto. Los permisos IAM sobre el proyecto deciden quién ve agentes, sesiones y memoria. El almacenamiento montado en un runtime es visible para todas sus sesiones.
- Los creates no son idempotentes: antes de reintentar hay que listar para ver si ya se creó.
- Las transcripciones, eventos y memorias se conservan hasta que se eliminen. Borrar una sesión no borra los archivos que el agente escribió en S3, repositorios o máquinas propias.
- Identidad de usuario final (JWT, on-behalf-of) solo en preview privado. La sesión actúa con el rol de sesión.
- En la API de Anthropic el servicio no es apto para Zero Data Retention ni HIPAA. No se confirmó la regla equivalente para Bedrock. Verificar antes de usar datos regulados.

---

## 2. Arquitectura

### Vista general

```
Aplicación (.NET / Python / Node, Lambda, ECS, EKS)
        │  IAM (SigV4) o API key de Bedrock
        ▼
  Endpoint bedrock-runtime  ◄── VPC Endpoint (PrivateLink)
        │
        ├─ Guardrails (entrada / salida)
        ├─ Knowledge Base ──► Vector store (OpenSearch Serverless, Aurora pgvector, S3 Vectors, etc.)
        ├─ Agents / AgentCore ──► Lambda, APIs, MCP servers
        └─ Foundation Model (inference profile: in-region / Geo / Global)
        │
        ▼
 CloudWatch Logs / S3 (invocation logging), CloudTrail, Cost Explorer
```

### Patrón RAG

1. Documentos en S3 (o conectores).
2. Knowledge Base los parte en chunks, genera embeddings y los guarda en un vector store.
3. La app llama `RetrieveAndGenerate` (o `Retrieve` y luego `Converse`).
4. Guardrails valida entrada y salida.
5. La respuesta incluye citas a las fuentes.

### Patrón agente
Modelo con tool use (`Converse` con `toolConfig`) o Bedrock Agents/AgentCore. Las herramientas son Lambdas, APIs o servidores MCP. Se recomienda un Guardrail y trazas habilitadas.

### Patrón gateway corporativo
Para varios equipos o proveedores, poner un gateway delante (LiteLLM, Cloudflare AI Gateway, API Gateway propio) para centralizar llaves, cuotas, costos y fallback entre proveedores. Ver:
- `inteligencia_artificial/ai-gateway/README.md`
- `inteligencia_artificial/ai-gateway/litellm.md`
- `cloud/Cloudflare/AI-Gateway.md`

### Seguridad y red
- IAM: permisos `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream`, `bedrock:Converse*`. Restringir por ARN de modelo y de inference profile. Con CRIS hay que permitir también el perfil y los modelos en las regiones destino.
- Acceso a modelos: según el modelo puede requerir aceptar la EULA o enviar un formulario de caso de uso (Anthropic). Algunos modelos están restringidos por aprobación.
- PrivateLink (VPC endpoints) para no salir a internet. KMS para cifrar modelos personalizados, KB y logs.
- Invocation logging a CloudWatch o S3 (desactivado por defecto). Contiene prompts y respuestas: tratar como dato sensible.
- Cumplimiento: HIPAA, SOC, ISO, GDPR, entre otros (verificar el alcance por modelo y región en AWS Artifact).

---

## 3. Casos de uso

- Asistentes y chatbots corporativos con RAG sobre documentación interna (ver `chatbot/`).
- Generación y revisión de código, resumen de PRs.
- Procesamiento inteligente de documentos: extracción de facturas, contratos, formularios (Data Automation, Nova, Claude con visión).
- Clasificación, extracción de entidades y enrutamiento de tickets.
- Resumen de llamadas y reuniones (Nova Sonic, transcripción más LLM).
- Agentes que ejecutan acciones en sistemas internos.
- Generación de imágenes y contenido (Nova Canvas, Stability AI).
- Búsqueda semántica con embeddings y reranking.
- Procesos batch nocturnos (clasificación o enriquecimiento masivo) con Batch al 50 %.

---

## 4. Precios (corte 2026-11-24)

Todos los precios en USD por **1 millón de tokens** salvo indicación. Región de referencia: **us-east-1**. Modo Standard on-demand. Fuente: lista oficial de precios de AWS.

### 4.1 Anthropic Claude, tarifa Global (la más barata)

| Modelo | Input | Output | Cache read | Cache write (5 min) |
|---|---|---|---|---|
| Claude Opus 5.5 | 4.00 | 20.00 | 0.20 | 5.00 |
| Claude Opus 5 / 4.8 / 4.7 / 4.6 | 5.00 | 25.00 | 0.50 | 6.25 |
| Claude Sonnet 5.5 | 2.00 | 10.00 | ver nota | ver nota |
| Claude Sonnet 5 | 2.00 | 10.00 | 0.20 | 2.50 |
| Claude Sonnet 4.6 / 4.5 | 3.00 | 15.00 | 0.30 | 3.75 |
| Claude Haiku 5.5 | 0.10 | 0.50 | 0.01 | 0.125 |
| Claude Haiku 4.5 | 1.00 | 5.00 | 0.10 | 1.25 |

Notas:
- Sonnet 5.5: AWS anuncia que desde el 7 de octubre de 2026 el precio de cache read se reduce 50 % respecto al anterior. Consultar el valor vigente en la página oficial.
- Haiku 5.5 tiene una tarifa distinta para contexto largo (`long_ctx`): input 0.50 y output 2.50.
- Los modelos "Fable 5.2" y "Mythos 5.2" cuestan 8.00 input y 40.00 output. Mythos requiere aprobación de Anthropic para acceder en Bedrock (no GA).
- Cache write de 1 hora cuesta más (por ejemplo Sonnet 4.6: 6.00).

### 4.2 Claude con CRIS Geo / regional (us-east-1)

Es la tarifa Global multiplicada por 1.1. Ejemplos: Sonnet 4.6 3.30 / 16.50; Opus 5.5 4.40 / 22.00; Sonnet 5.5 2.20 / 11.00; Haiku 4.5 1.10 / 5.50.

### 4.3 Modelos Claude anteriores (referencia, us-east-1)

| Modelo | Input | Output |
|---|---|---|
| Claude 3.7 Sonnet / 3.5 Sonnet v2 | 3.00 | 15.00 |
| Claude 3.5 Haiku | 0.80 | 4.00 |
| Claude 3 Haiku | 0.25 | 1.25 |
| Claude 3 Opus / Opus 4 / Opus 4.1 | 15.00 | 75.00 |

### 4.4 Amazon Nova (us-east-1, in-region)

| Modelo | Input | Output |
|---|---|---|
| Nova Micro | 0.035 | 0.14 |
| Nova Lite | 0.06 | 0.24 |
| Nova Pro | 0.80 | 3.20 |
| Nova Premier | 2.50 | 12.50 |
| Nova 2.0 Lite | 0.33 (Global 0.30) | 2.75 (Global 2.50) |
| Nova 2.0 Pro (texto) | 1.375 (Global 1.25) | 11.00 (Global 10.00) |
| Nova 2.0 Omni (texto) | 0.30 | 2.80 (Global 2.50) |
| Nova 2.5 Sonic (voz) | speech 3.00 / texto 0.33 | speech 12.00 / texto 2.75 |

Otros Nova: Canvas 0.04 por imagen 1024 Standard, 0.06 Premium. Grounding (búsqueda web): 0.03 por solicitud.

### 4.5 Modelos abiertos y de terceros (us-east-1, Standard)

| Modelo | Input | Output |
|---|---|---|
| DeepSeek v3.2 | 0.62 | 1.85 |
| Mistral Large 3 | 0.50 | 1.50 |
| Ministral 3B / 8B / 14B | 0.10 / 0.15 / 0.20 | 0.10 / 0.15 / 0.20 |
| Devstral 2 123B | 0.40 | 2.00 |
| Qwen3 Next 80B A3B | 0.15 | 1.20 |
| Qwen3 Coder Next | 0.50 | 1.20 |
| Kimi K2.5 | 0.60 | 3.00 |
| Kimi 3 (Global CRIS) | 3.00 | 15.00 |
| MiniMax M2.5 | 0.30 | 1.20 |
| NVIDIA Nemotron 3 Super 120B | 0.15 | 0.65 |
| Gemma 4 31B | 0.14 | 0.40 |
| gpt-oss-safeguard 20B / 120B | 0.07 / 0.15 | 0.20 / 0.60 |
| Cohere Rerank 3.5 | 2.00 por 1000 consultas | |

La página no mostró todos los precios de Llama, gpt-oss ni los modelos GPT de OpenAI en us-east-1 en el texto extraído. Verificar en la página oficial.

### 4.6 Multiplicadores de modo

- Priority: +75 %. Flex: −50 %. Batch: −50 % (modelos seleccionados).
- Reserved Claude, ejemplo Sonnet 4.5 Global: 0.18 por unidad de input TPM a 1 mes y 0.162 a 3 meses (ver página para la unidad exacta).

### 4.7 Servicios complementarios

| Servicio | Precio |
|---|---|
| Knowledge Base gestionada: almacenamiento de índice | 5.00 USD por GB de datos crudos al mes |
| Knowledge Base gestionada: `Retrieve` | 1.00 USD por 1000 llamadas |
| Knowledge Base gestionada: Agentic Retrieval | 4.00 USD por 1000 llamadas, más 1.00 por 1000 `Retrieve` subyacentes |
| KB gestionada: parser, embeddings y reranker administrados | 0 |
| Knowledge Base autogestionada | Se paga el vector store, embeddings y modelos por separado |
| Intelligent Prompt Routing | 1.00 USD por 1000 solicitudes |
| Optimizador de prompt simple | 0.03 USD por 1000 tokens |
| Evaluación humana | 0.21 USD por tarea completada, más inferencia |
| Guardrails | Por filtro usado y por text unit (1000 caracteres). Ver tabla vigente en la página de precios |
| Fine-tuning | Entrenamiento por tokens o por hora, más almacenamiento del modelo (ejemplo: 1.95 USD por modelo al mes; reinforcement fine-tuning con gpt-oss-20b o Qwen3 32B: 80 USD por hora de entrenamiento) |
| Custom Model Import | Por copia del modelo activa y por minuto, sin cobro por importar |

### 4.8 Ejemplo de cálculo

Resumen con Claude Sonnet 4.6 (Global): 11 000 tokens de entrada y 4 000 de salida.
- Entrada: 11 000 / 1 000 000 × 3.00 = 0.033 USD
- Salida: 4 000 / 1 000 000 × 15.00 = 0.060 USD
- Total por solicitud: 0.093 USD. Un millón de solicitudes al mes: unos 93 000 USD. Con Haiku 5.5 (Global) la misma solicitud cuesta 0.0011 + 0.0020 = 0.0031 USD, es decir unos 3 100 USD por millón de solicitudes.

---

## 5. Recomendaciones

**Selección de modelo**
- Empezar con el modelo pequeño (Haiku, Nova Lite/Micro) y subir de nivel solo donde la evaluación lo justifique.
- Tareas de clasificación, extracción y enrutamiento: Haiku 5.5 o Nova Lite/Micro.
- Razonamiento complejo, código y agentes: Sonnet o Opus.
- Alto volumen sin sensibilidad regulatoria: modelos abiertos (Qwen, Mistral, gpt-oss, DeepSeek) suelen costar una fracción.
- Mantener un conjunto de evaluación propio y comparar modelos con Model Evaluation antes de cambiar.

**Costo**
- Usar el perfil **Global** si no hay requisito de residencia de datos. Ahorra cerca de 10 % frente a Geo.
- Activar **prompt caching** con prompts largos y repetidos (cache read cuesta una décima parte del input).
- Usar **Batch** para trabajos que no necesiten respuesta inmediata (−50 %). Usar **Flex** si la latencia no importa.
- Limitar `maxTokens` y pedir respuestas concisas. El output cuesta 5 veces el input en la mayoría de los modelos.
- Etiquetar con **application inference profiles** y tags para asignar costos por equipo o aplicación en Cost Explorer.
- Presupuestos y alarmas en AWS Budgets sobre el servicio Bedrock.
- Antes de contratar Provisioned Throughput o Reserved, medir un mes de consumo estable.

**Seguridad y gobierno**
- Un rol IAM por aplicación con permisos mínimos y limitado a ARN de modelos concretos.
- Guardrails en toda aplicación expuesta a usuarios. Probar el efecto en latencia y falsos positivos.
- VPC endpoints y SCPs que limiten regiones y modelos permitidos.
- Habilitar invocation logging solo con cifrado KMS y retención definida, por el contenido sensible.
- Tratar el contenido recuperado (RAG, herramientas) como no confiable. Hay riesgo de prompt injection indirecto.

**Ingeniería**
- Usar la API `Converse` para poder cambiar de modelo sin reescribir código.
- Reintentos con backoff exponencial y jitter ante `ThrottlingException`.
- Streaming para mejorar la latencia percibida.
- Versionar prompts (Prompt Manager o repositorio) y pinear la versión del modelo.
- Infraestructura como código (CDK / Terraform / CloudFormation) para guardrails, KB y perfiles.

---

## 6. Limitaciones

- **Disponibilidad desigual**: no todos los modelos están en todas las regiones. Las regiones de mayor catálogo son us-east-1, us-west-2 y us-east-2. Los modelos nuevos suelen llegar primero por perfiles CRIS.
- **Cuotas por modelo y región** (tokens por minuto y solicitudes por minuto), con valores iniciales bajos en cuentas nuevas. Se solicitan aumentos en Service Quotas, con aprobación no inmediata. Consultar los valores vigentes de la cuenta.
- **Throttling** en horas pico en on-demand. Para latencia estable hay que usar Priority, Reserved o Provisioned Throughput.
- **Ciclo de vida de modelos**: AWS declara modelos *Legacy* y los retira con un aviso previo. Hay que planificar migraciones de modelo.
- **Retraso frente a la API del proveedor**: algunas funciones nuevas de un proveedor (betas, herramientas) llegan a Bedrock más tarde o con diferencias.
- **Acceso restringido** a ciertos modelos (por ejemplo Claude Mythos, que requiere aprobación).
- **Residencia de datos con CRIS**: Geo y Global procesan en otras regiones. Los datos en reposo se quedan en la región de origen, pero la inferencia puede ejecutarse fuera. Revisar normativa.
- **Tamaño de solicitud y contexto** limitados por modelo (ventana de contexto, tamaño de documentos e imágenes por solicitud).
- **Costos indirectos** en Knowledge Bases autogestionadas: OpenSearch Serverless tiene un costo mínimo mensual por unidades de cómputo (OCU) aun sin tráfico.
- **Personalización limitada** a ciertos modelos y regiones. El modelo personalizado suele exigir Provisioned Throughput.
- **Vendor lock-in** en Knowledge Bases, Agents, Flows y Guardrails. La API `Converse` y un gateway reducen el acoplamiento solo para la inferencia.
- No reemplaza las API directas de cada proveedor si se necesita la última funcionalidad el día de lanzamiento.

---

## 7. Ejemplos de código

### AWS CLI

```bash
aws bedrock list-foundation-models --region us-east-1 --by-provider anthropic
aws bedrock list-inference-profiles --region us-east-1
```

### Python (boto3, API Converse)

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-east-1")

resp = client.converse(
    modelId="global.anthropic.claude-sonnet-4-6",  # id de inference profile; verificar el id vigente
    messages=[{"role": "user", "content": [{"text": "Resume en 3 puntos qué es RAG."}]}],
    inferenceConfig={"maxTokens": 500, "temperature": 0.2},
)
print(resp["output"]["message"]["content"][0]["text"])
print(resp["usage"])  # inputTokens, outputTokens
```

### .NET

Paquete NuGet `AWSSDK.BedrockRuntime`, cliente `AmazonBedrockRuntimeClient`, método `ConverseAsync`. SDK: https://aws.amazon.com/sdk-for-net/

---

## 8. Documentos relacionados

- `cloud/amazon/AWS.md`: conceptos generales de AWS e IAM.
- `cloud/amazon/AWS_Lambda.md` (`AWS-Lambda.md`): ejecución de herramientas de agentes.
- `cloud/amazon/AWS_S3.md`: fuente de datos para Knowledge Bases.
- `inteligencia_artificial/ai-gateway/`: gateways de IA (LiteLLM).
- `inteligencia_artificial/modelos_llm/`: catálogo de modelos.
