# Microsoft Foundry

Plataforma de Azure para construir, desplegar y gobernar agentes y aplicaciones de IA generativa. Reúne en un solo recurso de Azure el catálogo de modelos (Foundry Models), el servicio de agentes (Foundry Agent Service), las herramientas y el conocimiento (Foundry Toolbox, Foundry IQ), y los controles de observabilidad, seguridad y gobierno (RBAC, red, políticas). Antes se llamó Azure AI Studio y luego Azure AI Foundry. Los antiguos Azure AI Services pasaron a llamarse **Foundry Tools**.

**Fecha de corte de precios y datos: 2026-12-07.** Los precios cambian con frecuencia y por región; validar siempre antes de presupuestar.

Fuentes:
- Qué es Foundry: https://learn.microsoft.com/en-us/azure/foundry/what-is-foundry
- Resumen de Foundry Models: https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview
- Tipos de despliegue: https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/deployment-types
- Hosted agents: https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents
- Precios (página): https://azure.microsoft.com/en-us/pricing/details/microsoft-foundry/ y https://azure.microsoft.com/en-us/pricing/details/foundry-agent-service/
- Precios (API pública de precios de Azure, usada para las cifras de este documento): `https://prices.azure.com/api/retail/prices?$filter=serviceName eq 'Foundry Models' and armRegionName eq 'eastus2'` (serviceName `Foundry Models` y `Foundry Tools`)
- Calculadora: https://azure.microsoft.com/pricing/calculator/
- Portal: https://ai.azure.com

---

## 1. Características

| Capacidad | Qué ofrece |
|---|---|
| Catálogo de modelos (Foundry Models) | Más de 10 000 modelos, unos 50 nuevos al mes. Dos categorías: *vendidos por Azure* (OpenAI, Microsoft MAI y Phi, y otros que Microsoft hospeda y soporta con SLA) y *de socios y comunidad* (Anthropic Claude, Meta Llama, Mistral, Cohere, DeepSeek, xAI Grok, Moonshot Kimi, Hugging Face, entre otros) |
| Agentes (Foundry Agent Service) | **Prompt agents**: declarativos, se definen con instrucciones, modelo y herramientas; Foundry los aloja sin código. **Voice-based prompt agents**: agentes de voz en tiempo real con Voice Live. **Hosted agents**: tu propio código en contenedor (Microsoft Agent Framework, LangChain/LangGraph, Semantic Kernel) con endpoint, escalado, identidad y observabilidad gestionados |
| Herramientas y conocimiento | Foundry Toolbox (forma recomendada de añadir herramientas), File Search, Code Interpreter, Web Search, Custom Search, Grounding with Bing, conectores de Logic Apps, Fabric, SharePoint, MCP. Foundry IQ para recuperación (usa Azure AI Search). Memoria (preview) |
| Foundry Tools | APIs listas para usar: Speech, Language, Vision, Translator, Document Intelligence, Content Safety |
| Personalización | Fine-tuning gestionado (SFT, RFT) y entrenamiento programado (preview) según modelo, con despliegue serverless o managed compute |
| Observabilidad y evaluación | Trazas, evaluaciones de agentes y modelos, paneles de monitoreo (preview), integración con Application Insights |
| Gobierno y seguridad | Microsoft Entra ID, RBAC unificado, filtros de contenido, aislamiento de red, Azure Policy, plano de control de Foundry |
| Superficies de desarrollo | Portal de Foundry, SDK (Python, C#, JavaScript, Java), Azure Developer CLI (`azd`), extensión de VS Code, MCP y Skill para agentes de código |
| Instant access (preview) | Llamar a modelos soportados por nombre, sin crear un despliegue |

### Cambios respecto a Azure AI Foundry y Azure OpenAI

| Antes | Ahora |
|---|---|
| Hub + Azure OpenAI + Azure AI Services | Un solo **recurso Foundry** con proyectos |
| Assistants API (Agents v0.5/v1) | **Responses API** (Agents v2) |
| Parámetro mensual `api-version` | Rutas estables v1 (`/openai/v1/`) |
| Paquetes `azure-ai-inference`, `azure-ai-generative`, `AzureOpenAI()` contra 5 o más endpoints | Cliente de proyecto `azure-ai-projects` 2.x y `OpenAI()` contra un solo endpoint de proyecto |
| Threads, Messages, Runs, Assistants | Conversations, Items, Responses, Agent Versions |

Un recurso Azure OpenAI se puede actualizar a recurso Foundry conservando endpoint, claves y estado. Los proyectos basados en hub siguen disponibles en el portal Foundry (classic), pero las nuevas funciones se construyen sobre los proyectos Foundry.

### Tipos de despliegue (Foundry Models, opción serverless)

| Tipo | SKU | Procesamiento de datos | Cobro | Uso |
|---|---|---|---|---|
| Global Standard | `GlobalStandard` | Cualquier región de Azure | Por tokens | Valor por defecto: modelos nuevos primero, precio más bajo, mayor cuota |
| Global Provisioned | `GlobalProvisionedManaged` | Cualquier región | PTU reservadas | Alto rendimiento predecible |
| Global Batch | `GlobalBatch` | Cualquier región | −50 %, objetivo 24 h | Trabajos asíncronos masivos |
| Data Zone Standard | `DataZoneStandard` | Dentro de la zona (US, UE o APAC) | Por tokens | Cumplimiento por zona de datos |
| Data Zone Provisioned | `DataZoneProvisionedManaged` | Dentro de la zona | PTU reservadas | Zona de datos y rendimiento predecible |
| Data Zone Batch | `DataZoneBatch` | Dentro de la zona | −50 % | Batch con zona de datos |
| Standard | `Standard` | Dentro de la geografía de Azure | Por tokens | Cumplimiento por geografía, volumen bajo |
| Regional Provisioned | `ProvisionedManaged` | Dentro de la geografía | PTU reservadas | Geografía y rendimiento predecible |
| Developer | `DeveloperTier` | Cualquier región | Por tokens | Solo evaluar modelos fine-tuned (vida de 24 h, sin SLA) |

Dentro de Global Standard hay procesamiento a nivel de solicitud: **Priority** (más rápido, pago por uso) y **Flex** (más barato, tolera demora).

Los modelos de socios y comunidad se despliegan como **serverless** o como **managed compute** (máquinas virtuales dedicadas, cobro por hora de núcleo; requiere proyecto basado en hub del portal classic).

---

## 2. Arquitectura

### Vista general

```
Aplicación (.NET / Python / JS / Java, App Service, Functions, AKS, Container Apps)
        │  Microsoft Entra ID (Managed Identity) o API key
        ▼
  Endpoint del proyecto Foundry  ◄── Private Endpoint (Private Link)
  (recurso Foundry → proyectos)
        │
        ├─ Filtros de contenido / Guardrails (entrada y salida)
        ├─ Foundry Agent Service (prompt agents, hosted agents) ──► Toolbox, MCP, Logic Apps, APIs
        ├─ Foundry IQ ──► Azure AI Search (índice vectorial), SharePoint, Fabric, Bing
        └─ Foundry Models: despliegue (Global / Data Zone / Standard / Provisioned / Batch)
        │
        ▼
 Application Insights / Azure Monitor (trazas y métricas), Microsoft Defender, Azure Policy, Cost Management
```

### Jerarquía de recursos

- **Recurso Foundry**: contenedor de nivel superior. Concentra RBAC, red y políticas, bajo el proveedor de recursos `Microsoft.CognitiveServices`.
- **Proyecto**: agrupa agentes, despliegues, conexiones y evaluaciones de un equipo o aplicación. Tiene su propio endpoint.
- **Despliegue**: instancia de un modelo con un tipo de despliegue y una cuota.

### Patrón RAG

1. Documentos en Blob Storage, SharePoint u otra fuente.
2. Azure AI Search (Foundry IQ) los parte en chunks, genera embeddings y los indexa.
3. El agente consulta el índice como herramienta de conocimiento, o la app hace la búsqueda y luego llama al modelo.
4. Los filtros de contenido validan entrada y salida.
5. La respuesta incluye citas a las fuentes.

### Patrón agente

- **Prompt agent**: se define en el portal o con el SDK. Foundry lo aloja y ejecuta. Es la opción con menos operación.
- **Hosted agent**: código propio empaquetado como contenedor. Cada sesión corre en su propio sandbox aislado por máquina virtual, con almacenamiento persistente en `$HOME`. Se escala por sesión, no por réplica.
- Se puede empezar declarativo y pasar a código cuando haga falta.

### Patrón gateway corporativo
Para varios equipos o proveedores, poner un gateway delante (Azure API Management como AI gateway, LiteLLM, Cloudflare AI Gateway) para centralizar llaves, cuotas, costos y fallback. Ver:
- `inteligencia_artificial/ai-gateway/README.md`
- `inteligencia_artificial/ai-gateway/litellm.md`
- `cloud/Cloudflare/AI-Gateway.md`

### Seguridad y red
- **Identidad**: Microsoft Entra ID y Managed Identity con roles RBAC por proyecto. Evitar claves de API compartidas.
- **Red**: Private Endpoint y desactivar el acceso público (`public network access`). Los hosted agents pueden usar una red virtual propia para salida a recursos privados. Los proyectos creados después del 25 de junio de 2026 admiten un Azure Container Registry privado para la imagen del agente.
- **Contenido**: filtros de Azure AI Content Safety integrados en la inferencia de modelos serverless (no aplican a embeddings ni a series de tiempo). Se facturan aparte. Con APIs distintas a la OpenAI v1 el filtro no se activa solo.
- **Gobierno**: Azure Policy permite bloquear tipos de despliegue (por ejemplo `GlobalStandard`) con una regla sobre `Microsoft.CognitiveServices/accounts/deployments/sku.name`.
- **Datos**: los datos en reposo se quedan en la geografía designada. La inferencia Global puede procesarse en cualquier región.
- **Cumplimiento**: certificaciones y alcance por modelo y región en el Service Trust Portal de Microsoft. Verificar antes de usar datos regulados.

---

## 3. Casos de uso

- Asistentes y chatbots corporativos con RAG sobre documentación interna (ver `chatbot/`).
- Agentes que operan sobre Microsoft 365, SharePoint, Fabric, Logic Apps y APIs internas.
- Agentes de voz en tiempo real (centros de contacto, asistentes telefónicos) con Voice Live.
- Procesamiento inteligente de documentos: extracción de facturas, contratos y formularios (Document Intelligence, Mistral OCR, modelos con visión).
- Generación y revisión de código (modelos Codex y Codestral, integración con GitHub Copilot).
- Clasificación, extracción de entidades y enrutamiento de tickets con modelos pequeños.
- Búsqueda semántica con embeddings y reranking (Azure AI Search, Cohere Rerank).
- Procesos batch de clasificación o enriquecimiento masivo con Global Batch al 50 %.
- Fine-tuning de modelos para dominio específico.
- Escenarios en entornos Microsoft con requisito de residencia (Data Zone UE o EE. UU.) y Entra ID existente.

---

## 4. Precios (corte 2026-12-07)

Todos los precios en USD por **1 millón de tokens** salvo indicación. Región de referencia: **East US 2** (`eastus2`). Tipo **Global Standard**, pago por uso. Fuente: API pública de precios de Azure (`prices.azure.com`), servicios `Foundry Models` y `Foundry Tools`.

Aviso sobre la fuente: los nombres de medidor son internos y abreviados. Las abreviaturas `ShortCo` y `LoCo` aparecen en los modelos recientes y se interpretaron como contexto corto y contexto largo; esa lectura es una inferencia. Algunas marcas internas de modelos nuevos no coinciden con nombres comerciales conocidos. Confirmar el nombre y la versión en el portal antes de presupuestar.

### 4.1 Modelos OpenAI, Global Standard (East US 2)

| Modelo (medidor) | Input | Output | Cache read |
|---|---|---|---|
| GPT-5 | 1.25 | 10.00 | |
| GPT-5 mini | 0.25 | 2.00 | |
| GPT-5 nano | 0.05 | 0.40 | |
| GPT-5.1 | 1.25 | 10.00 | 0.125 |
| GPT-5.2 | 1.75 | 14.00 | 0.175 |
| GPT-5.4 | 2.50 | 15.00 | 0.25 |
| GPT-5.4 mini | 0.75 | 4.50 | 0.075 |
| GPT-5.4 nano | 0.20 | 1.25 | 0.02 |
| GPT-5.4 pro | 30.00 | 180.00 | |
| GPT-5.5 (contexto corto) | 5.00 | 30.00 | 0.50 |
| GPT-5.6 sol (contexto corto) | 4.00 | 20.00 | 0.40 |
| GPT-5.6 terra (contexto corto) | 2.00 | 12.00 | 0.20 |
| GPT-5.6 luna (contexto corto) | 0.20 | 1.20 | 0.02 |
| GPT-6 sol (contexto corto) | 2.00 | 10.00 | 0.20 |
| GPT-6 luna (contexto corto) | 0.10 | 0.50 | 0.01 |
| GPT-6 astra (contexto corto) | 10.00 | 50.00 | 1.00 |
| GPT-6.1 terra (contexto corto) | 1.00 | 5.00 | 0.05 |
| GPT-6.2 sol (contexto corto / largo) | 2.00 / 4.00 | 10.00 / 15.00 | 0.10 / 0.20 |
| GPT-6.2 astra (contexto corto / largo) | 8.00 / 16.00 | 40.00 / 60.00 | 0.40 / 0.80 |

Notas:
- Las variantes con escritura de caché (`Cd Wr`) tienen un cobro adicional por token escrito. Ejemplo GPT-6.2 sol contexto corto: 2.50 por escritura estándar y 5.00 con caché de 12 horas.
- Los modelos más antiguos (GPT-4o, GPT-4.1, o-series) siguen con medidores propios. Ejemplos de input: GPT-4.1 mini 0.40, GPT-4.1 nano 0.10, cache read de GPT-4.1 0.50. Revisar la página de precios si se usan.
- Modelos de embeddings: ver 4.3.

### 4.2 Modelos de socios y otros (Global, East US 2)

| Modelo | Input | Output |
|---|---|---|
| gpt-oss-120b | 0.15 | 0.60 |
| Llama 3.3 70B | 0.71 | 0.71 |
| Llama 4 Maverick 17B | 0.25 | 1.00 |
| Mistral Large 4 | 0.70 | 2.10 |
| Codestral | 0.30 | 0.90 |
| DeepSeek R1 | 1.35 | 5.40 |
| DeepSeek V4.1 Flash | 0.30 | 1.20 |
| Grok 4 Fast | 0.20 | 0.50 |
| Kimi K2.6 Thinking | 0.95 | 4.00 |
| Kimi 3.1 Pro | 2.30 | 11.50 |
| Cohere Command A | 2.50 | 10.00 |
| Cohere Command A Plus | 0.80 | 3.20 |
| Phi-4-mini-reasoning | 0.075 | 0.30 |
| MAI-Cyber-1-Flash | 0.60 | 3.50 |
| Microsoft Decision 1.1 | 0.042 | |

Notas:
- **Anthropic Claude**: es un modelo de socio y se factura por **Azure Marketplace**. No aparece en la API pública de precios de Azure usada aquí. Consultar el precio en el portal Foundry al desplegar. El soporte lo da Microsoft. La privacidad de datos de Claude en Foundry figura como preview.
- Los modelos de socios con facturación Marketplace no usan los medidores de Azure y no consumen los compromisos de gasto de la misma forma. Verificar con el equipo de compras.
- Algunos modelos tienen tarifa regional ligeramente superior a la Global (por ejemplo Llama 3.3 70B: 0.781 regional frente a 0.71 Global).

### 4.3 Embeddings, reranking y documentos

| Servicio | Precio |
|---|---|
| text-embedding-3-small | 0.02 por 1M tokens |
| text-embedding-3-large | 0.13 por 1M tokens |
| text-embedding-ada-002 | 0.10 por 1M tokens |
| Cohere Embed v4 (texto) | 0.12 por 1M tokens |
| Cohere Rerank v4 Pro / Fast | 2.50 / 2.00 por 1000 búsquedas |
| Mistral OCR | 1.00 por 1000 páginas |
| Mistral Document AI | 3.00 por 1000 páginas |
| Web Grounding (MAI) | 14.00 por 1000 llamadas |

### 4.4 Modos de procesamiento y capacidad

| Modo | Efecto sobre el precio |
|---|---|
| Global / Data Zone / Standard (regional) | Global es la tarifa base más baja. Data Zone y regional cuestan algo más según el modelo (en los medidores revisados, Data Zone suele ser unos 10 % mayor) |
| Priority | Aproximadamente 2 veces la tarifa Standard en GPT-5.4 y GPT-5.6, y 2.5 veces en GPT-5.5 (según medidores `pp`) |
| Flex | Aproximadamente 50 % de la tarifa Standard en GPT-5.6 (según medidores `Fl`) |
| Batch (Global o Data Zone) | −50 %, objetivo de entrega 24 h, cuota propia |
| Provisioned (PTU) | Tarifa por PTU-hora. Azure OpenAI regional: 2.00 USD por PTU-hora. Modelos de socios: 2.00 regional, 1.10 Data Zone, 1.00 Global (medidores revisados). Se reserva mediante compromisos con descuento. El mínimo de PTU depende del modelo |
| Managed compute | Por hora de máquina: A100 80 GB 3.95, H100 80 GB 7.91, H200 141 GB 9.10, MI300X 192 GB 7.91 (medidores `Mngd … Gl`; confirmar si el valor incluye o no la VM) |

### 4.5 Fine-tuning (medidores revisados)

| Concepto | Precio |
|---|---|
| gpt-oss-120b, entrenamiento SFT (Global) | 6.00 por 1M tokens de entrenamiento |
| gpt-oss-120b, entrenamiento RFT (Global) | 80.00 por hora de entrenamiento |
| GPT-4.1 fine-tuned, entrenamiento (Developer) | 12.50 por 1M tokens |
| Hosting de modelo fine-tuned (ejemplo gpt-oss-20b, Llama 3.3 70B) | 0.30 a 0.33 USD por hora de despliegue |

### 4.6 Foundry Agent Service y complementos

| Concepto | Cobro |
|---|---|
| Prompt agents y workflows nativos | Sin cargo por crear ni ejecutar el agente. Se paga el consumo de tokens del modelo |
| Hosted agents | Por **vCPU-hora** y **GiB-hora de memoria** asignados a cada sesión activa (no por uso real). La página oficial muestra los valores solo con la región seleccionada. Consultarlos allí |
| File Search | Por GB de almacenamiento vectorial por día (1 GB gratis) |
| Code Interpreter | Por sesión |
| Web Search / Custom Search | Por 1000 transacciones |
| Voice agents | Se cobran con la tarifa de Azure Speech (Foundry Tools) |
| Foundry IQ, Logic Apps, Fabric, SharePoint, Grounding with Bing | Licencias y cargos separados. Foundry IQ usa Azure AI Search, que se factura por unidad de búsqueda |
| Azure AI Content Safety | Cargo separado según el volumen analizado |
| Application Insights | Por GB ingerido |
| Foundry Tools (Speech, Language, Vision, Translator) | Precios propios por servicio. Algunos tienen niveles de compromiso mensual |

### 4.7 Ejemplo de cálculo

Resumen con GPT-5.4 (Global Standard): 11 000 tokens de entrada y 4 000 de salida.
- Entrada: 11 000 / 1 000 000 × 2.50 = 0.0275 USD
- Salida: 4 000 / 1 000 000 × 15.00 = 0.060 USD
- Total por solicitud: 0.0875 USD. Un millón de solicitudes al mes: unos 87 500 USD.

Con GPT-5.4 mini (0.75 / 4.50): 0.00825 + 0.018 = 0.02625 USD por solicitud, unos 26 250 USD por millón.
Con GPT-5 nano (0.05 / 0.40): 0.00055 + 0.0016 = 0.00215 USD por solicitud, unos 2 150 USD por millón.
Con Global Batch (−50 %), el costo de GPT-5.4 baja a unos 43 750 USD por millón si el trabajo admite 24 h de espera.

---

## 5. Recomendaciones

**Selección de modelo**
- Empezar con el modelo pequeño (mini, nano, luna) y subir de nivel solo donde la evaluación lo justifique.
- Clasificación, extracción y enrutamiento: familia mini, nano o luna.
- Razonamiento complejo, código y agentes: modelos de gama alta, medidos contra un conjunto de evaluación propio.
- Alto volumen sin sensibilidad regulatoria: modelos abiertos (gpt-oss, Llama, DeepSeek, Mistral) suelen costar una fracción.
- Comparar modelos con las evaluaciones y el comparador del catálogo antes de cambiar.

**Costo**
- Usar **Global Standard** si no hay requisito de residencia de datos.
- Usar **Global Batch** para trabajos sin urgencia (−50 %) y **Flex** para cargas tolerantes a latencia.
- Aprovechar el **cache** de prompts largos y repetidos (cache read cuesta una décima parte del input en los modelos revisados).
- Limitar `max_output_tokens`. El output cuesta de 5 a 8 veces el input en la mayoría de los modelos.
- Contratar PTU solo después de medir un mes de consumo estable.
- En hosted agents, dimensionar CPU y memoria con datos reales, bajar el tiempo de inactividad y detener las sesiones al terminar. Se factura lo asignado, incluida la inactividad antes de la suspensión.
- Presupuestos y alertas en Microsoft Cost Management sobre el recurso Foundry, con tags por proyecto.

**Seguridad y gobierno**
- Managed Identity y RBAC de mínimo privilegio por proyecto en lugar de claves compartidas.
- Private Endpoint y acceso público desactivado en producción.
- Azure Policy para limitar regiones, modelos y tipos de despliegue permitidos.
- Filtros de contenido activos en toda aplicación expuesta a usuarios. Medir latencia y falsos positivos.
- Tratar el contenido recuperado (RAG, herramientas, MCP) como no confiable. Hay riesgo de prompt injection indirecto.
- Habilitar trazas con cifrado y retención definida. Contienen prompts y respuestas.

**Ingeniería**
- Usar el SDK unificado (`azure-ai-projects` 2.x) y la Responses API sobre rutas v1 para cambiar de modelo sin reescribir código.
- Reintentos con backoff exponencial y jitter ante errores 429.
- Streaming para mejorar la latencia percibida.
- Versionar agentes (cada versión es inmutable) y fijar la versión del modelo. Planificar la actualización automática solo donde sea aceptable.
- Infraestructura como código (Bicep, Terraform o `azd`) para recursos, proyectos y despliegues.
- Si hay un gateway, centralizar allí cuotas y fallback entre despliegues y regiones.

---

## 6. Limitaciones

- **Producto en transición**: el nombre, el portal y las APIs cambiaron varias veces (Azure AI Studio, Azure AI Foundry, Microsoft Foundry; portal classic y portal nuevo; Assistants y Responses). Gran parte de la documentación y de los ejemplos antiguos ya no aplica. Para migrar, ver "Navigate from classic to the new experience" en la documentación.
- **Funciones en preview**: paneles de observabilidad, memoria de agentes, instant access, Programmed Training y la privacidad de datos de Claude figuran como preview. Revisar el estado en "general availability overview" antes de usarlas en producción.
- **Dos mundos de proyecto**: los modelos de managed compute (por ejemplo Hugging Face) requieren un proyecto basado en hub del portal classic. Las funciones nuevas se centran en los proyectos Foundry.
- **Disponibilidad desigual**: no todos los modelos admiten todos los tipos de despliegue ni están en todas las regiones. Los tipos nuevos llegan en orden: Global, luego Data Zone, luego geografía, esta última sin fecha garantizada.
- **Cuotas por modelo, región y tipo de despliegue** (tokens por minuto). Se solicitan aumentos por portal, sin aprobación inmediata. Consultar los valores vigentes en la página de cuotas y límites.
- **Latencia variable** en Standard y Global con volumen alto y constante. Para latencia estable hay que usar Provisioned. No hay SLA de tiempo real en Batch (objetivo de 24 h, puede tardar más). Developer no tiene SLA.
- **Interrupciones regionales**: en Global Standard y Data Zone Standard, si la región principal falla, el tráfico que le fue asignado se ve afectado. Hay que planificar alta disponibilidad con despliegues en varias regiones.
- **Residencia de datos**: Global puede procesar la inferencia en cualquier región. Data Zone (US, UE, APAC) y Standard limitan la ubicación. Microsoft puede añadir regiones a una zona sin aviso previo.
- **Ciclo de vida de modelos**: los modelos se deprecian y retiran con aviso. Hay que planificar migraciones de versión.
- **Hosted agents**: disponibles solo en una lista de regiones. Tiempo de inactividad configurable de 2 a 240 minutos (15 por defecto). Las sesiones se borran tras 30 días sin actividad. Límites de CPU (hasta 16 vCPU), memoria, tamaño de imagen y almacenamiento según el nivel. La capacidad de sesiones concurrentes depende del tamaño de la subred delegada.
- **Facturación mixta**: modelos vendidos por Azure usan medidores de Azure. Los de socios, como Claude, se facturan por Marketplace. Content Safety, Azure AI Search, Application Insights y las herramientas de conocimiento se cobran aparte. El costo total no se ve en una sola línea.
- **Filtros de contenido**: no se aplican a embeddings ni a series de tiempo. En modelos serverless con APIs distintas a la OpenAI v1 no se activan automáticamente.
- **Vendor lock-in** en Agent Service, Foundry IQ, Toolbox y evaluaciones. El uso de un gateway y de frameworks abiertos (LangChain, Microsoft Agent Framework) en hosted agents reduce el acoplamiento solo en parte.
- **Cuenta y país**: el pago por token de un modelo está disponible solo si la cuenta de facturación está en un país donde el proveedor ofrece ese modelo.

---

## 7. Ejemplos de código

### Azure CLI

```bash
# Listar modelos disponibles en una región
az cognitiveservices model list --location eastus2 -o table

# Crear un despliegue Global Standard (ajustar nombres, formato y versión del modelo)
az cognitiveservices account deployment create \
  --name <recurso-foundry> --resource-group <rg> \
  --deployment-name gpt-54-mini \
  --model-name <modelo> --model-version <version> --model-format OpenAI \
  --sku-name GlobalStandard --sku-capacity 100
```

### Python (SDK unificado y Responses API)

```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

project = AIProjectClient(
    endpoint="https://<recurso>.services.ai.azure.com/api/projects/<proyecto>",
    credential=DefaultAzureCredential(),
)
client = project.get_openai_client()  # cliente OpenAI contra el endpoint del proyecto

resp = client.responses.create(
    model="<nombre-del-despliegue>",
    input="Resume en 3 puntos qué es RAG.",
    max_output_tokens=500,
)
print(resp.output_text)
print(resp.usage)  # input_tokens, output_tokens
```

Verificar los nombres exactos de métodos y paquetes en la documentación de `azure-ai-projects` 2.x.

### .NET

Paquetes NuGet `Azure.AI.Projects` y `Azure.Identity`, con `DefaultAzureCredential` para autenticar. SDK: https://learn.microsoft.com/en-us/azure/foundry/how-to/develop/sdk-overview

---

## 8. Equivalencias y documentos relacionados

Equivalencias aproximadas en este repositorio:

| Foundry | Equivalente |
|---|---|
| Foundry Models | Amazon Bedrock (`cloud/amazon/AWS_Bedrock.md`), Cloudflare Workers AI |
| Foundry Agent Service | Agents for Amazon Bedrock / AgentCore, Cloudflare Agents |
| Foundry IQ + Azure AI Search | Knowledge Bases de Bedrock, Cloudflare AI Search |
| Content filters y Content Safety | Guardrails de Bedrock |
| Azure API Management como AI gateway | `cloud/Cloudflare/AI-Gateway.md`, `inteligencia_artificial/ai-gateway/litellm.md` |

Documentos relacionados:
- `cloud/azure/azure.md`: conceptos generales de Azure.
- `cloud/azure/azure-functions.md` y `cloud/azure/app_service.md`: hospedaje de aplicaciones que consumen el servicio.
- `cloud/azure/key-vault.md`: manejo de secretos.
- `cloud/azure/Azure_AD.md`: Entra ID para autenticación.
- `cloud/amazon/AWS_Bedrock.md`: servicio comparable, usado como plantilla de este documento.
- `inteligencia_artificial/RAG.md`, `inteligencia_artificial/MCP.md`, `inteligencia_artificial/agentes.ai.md`: conceptos de IA relacionados.
- `inteligencia_artificial/ai-gateway/`: gateways de IA.
- `inteligencia_artificial/LangChain/`: framework compatible con hosted agents.
- `microsoft/power-platform/logic_apps.md`: conectores de Logic Apps usados como herramientas.
