# Plano

> Documento revisado: 2026-12-22
> Producto documentado: [Plano](https://planoai.dev/) (antes Arch Gateway / ArchGW)
> Documentación oficial consultada: v0.4.40 (actualizada el 2026-12-13)
> Licencia: Apache-2.0
> Mantenido por: Katanemo Labs, una compañía de DigitalOcean

## Descripción

Plano es un **proxy nativo de IA y data plane para aplicaciones agénticas**. Se ubica entre las aplicaciones o clientes y los modelos, agentes y herramientas, y centraliza el trabajo de "plomería" que normalmente termina duplicado dentro de cada agente:

- Enrutamiento e invocación de agentes (orquestación).
- Enrutamiento inteligente de solicitudes entre modelos y proveedores LLM.
- Guardrails y transformaciones de prompts mediante Filter Chains.
- Trazabilidad distribuida, métricas y señales de comportamiento (Signals™).
- Estado conversacional para la API de Responses.
- Balanceo, reintentos, timeouts y failover hacia proveedores.

No es un framework de agentes ni un SDK: los agentes se implementan en cualquier lenguaje o framework como servicios HTTP compatibles con la API de chat completions, y Plano decide a cuál enviar cada solicitud. Tampoco es un modelo de IA; Plano no requiere GPU, aunque algunos componentes de decisión (Plano-Orchestrator) se pueden alojar localmente si se desea.

Está construido sobre [Envoy](https://www.envoyproxy.io/) por contribuidores principales del proyecto y está diseñado para ejecutarse como sidecar o gateway independiente (out-of-process) junto a las aplicaciones. Su versión consultada es `0.4.40`, todavía en la serie `0.x`.

## Qué problema resuelve

Sin Plano, cada equipo suele construir su propio middleware oculto:

```text
App / UI ──> lógica de routing a agentes ──> agente A (Python + LangChain)
                                          ├─> agente B (Node.js)
                                          ├─> llamadas directas a OpenAI/Anthropic
                                          ├─> guardrails repetidos por agente
                                          └─> instrumentación OTEL dispersa
```

Con Plano, esas responsabilidades salen del código de la aplicación y pasan al data plane:

```text
App / UI ──> Plano (listeners de agente y de modelo) ──> agentes HTTP
                │                                       ├─> proveedores LLM
                │                                       └─> filtros / herramientas
                └─> trazas OTEL, métricas, Signals, logs de acceso
```

Beneficios principales:

- **Desacoplamiento:** cambiar de agente, modelo o proveedor no obliga a modificar el código de la aplicación.
- **Gobierno centralizado:** guardrails, políticas y observabilidad se aplican una sola vez a todos los agentes y llamadas LLM.
- **Polyglot:** los agentes y filtros pueden escribirse en cualquier lenguaje que exponga HTTP.
- **Operación probada:** hereda de Envoy el manejo de TLS, HTTP/2, pools de conexiones, reintentos, balanceo y circuit breakers.
- **Iteración continua:** trazas y Signals permiten priorizar qué conversaciones revisar o usar para mejorar prompts, rutas y modelos.

## Conceptos clave

| Concepto | Significado |
|----------|-------------|
| **Listener** | Punto de entrada/salida de red. Plano define listeners de tipo `agent` (ingreso a agentes), `model` (proxy egress hacia LLM) y `prompt` (prompt targets, en desuso). |
| **Agent** | Servicio HTTP independiente que implementa `/v1/chat/completions` (o responses/messages) y expone su lógica de negocio. Se registra con `id`, `url` y `description`. |
| **Model provider** | Configuración de un proveedor y modelo destino (`provider/model`), con credenciales, `base_url` y opciones. Se declara en `model_providers`. |
| **Model alias** | Nombre semántico (`fast-model`, `reasoning-model`) que resuelve a un modelo concreto para desacoplar al cliente del nombre del proveedor. |
| **Router / Orquestador** | Componente que decide qué agente(s) o modelo(s) atienden una solicitud. `plano_orchestrator_v1` usa el modelo Plano-Orchestrator. |
| **Filter Chain** | Secuencia ordenada de filtros HTTP o MCP que inspeccionan, mutan, enriquecen o rechazan una solicitud antes de llegar al agente o al LLM. |
| **Prompt Target** | Mecanismo anterior para convertir un prompt en una llamada determinista a una API con extracción de parámetros. **Deprecado desde v0.4.22**; los flujos nuevos usan Agents con herramientas. |
| **Signal™** | Indicador de comportamiento sin modelo (corrección, frustración, bucles de herramientas, errores de entorno, etc.) adjunto a las trazas OTEL. |
| **Bright Staff** | Controlador interno de Plano (binario Rust asíncrono) que toma las decisiones sobre prompts: routing, filtros, orquestación, estado y signals. |
| **Traceparent** | Cabecera W3C Trace Context que Plano propaga para correlacionar trazas entre agentes, filtros y proveedores. |
| **Passthrough auth** | Opción que reenvía la cabecera `Authorization` original del cliente hacia un gateway intermedio (por ejemplo LiteLLM u OpenRouter) en lugar de sustituirla por `access_key`. |

## Arquitectura

```text
┌──────────────────────────────────────────────────────────────────────┐
│ Clientes: apps · agentes · SDK OpenAI · SDK Anthropic · cURL         │
└───────────────┬──────────────────────────────────┬───────────────────┘
                │ ingress                          │ egress
                ▼                                  ▼
┌────────────────────────────────┐  ┌──────────────────────────────────┐
│ Listener de agentes (:8001)    │  │ Listener de modelo (:12000)      │
│ Router: plano_orchestrator_v1  │  │ /v1/chat/completions             │
│ Agentes + filter chains        │  │ /v1/messages                     │
│ Listener de prompt (:10000)    │  │ /v1/responses (estado)           │
│ (prompt targets, en desuso)    │  │                                  │
└───────────────┬────────────────┘  └─────────────────┬────────────────┘
                └──────────────────┬──────────────────┘
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Envoy — data plane                                                   │
│ HTTP/2 · TLS · pools de conexiones · reintentos · balanceo           │
│ circuit breakers · access logs · clústeres de endpoints              │
│                                                                      │
│ LLM Gateway (plugin WASM en el egress de Envoy)                      │
│ traducción de formatos por proveedor · rate limiting · métricas TTFT │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Bright Staff — controlador de tráfico agéntico                       │
│                                                                      │
│ • Agentic router: /agents/* vs /v1/chat|messages|responses           │
│ • Filter chains: guardrails de entrada/salida, RAG, memoria          │
│ • Agent orchestrator: selección de agente y handoffs (Plano-         │
│   Orchestrator)                                                      │
│ • Model router: nombre de modelo, alias, preferencias dominio/acción │
│   y selección por coste/latencia                                     │
│ • Estado de conversación: memoria o PostgreSQL                       │
│ • Afinidad de modelo: memoria o Redis                                │
│ • Signals analyzer y exportación de trazas/atributos OTEL            │
└───────┬──────────────────────────────┬──────────────────────┬────────┘
        ▼                              ▼                      ▼
┌──────────────────┐        ┌──────────────────┐   ┌──────────────────┐
│ Proveedores LLM  │        │ Agentes HTTP     │   │ Filtros / tools  │
│ OpenAI·Anthropic │        │ (cualquier       │   │ HTTP o MCP       │
│ Gemini·Bedrock…  │        │ lenguaje)        │   │ (:10500+)        │
└──────────────────┘        └──────────────────┘   └──────────────────┘
```

Componentes principales:

- **Envoy (data plane):** gestiona conexiones, TLS, codecs HTTP/2, balanceo, reintentos, circuit breakers (extiende el subsistema de clústeres de Envoy para conectarse a proveedores LLM) y logs de acceso.
- **Bright Staff (controlador):** proceso separado de Envoy que decide cómo procesar cada prompt. Coordina el listener, los filter chains, el orquestador de agentes, el router de modelos, el almacenamiento de estado y el análisis de Signals.
- **LLM Gateway (WASM):** plugin dentro de Envoy que normaliza el contrato de salida, traduce entre formatos de proveedor (OpenAI, Anthropic, Gemini, Mistral, Groq, DeepSeek, xAI, Bedrock, etc.), aplica rate limits y calcula métricas de TTFT.
- **Plano-Orchestrator / TLM:** modelos especializados de Katanemo para tareas concretas: enrutamiento y orquestación, function calling (familia Arch-Function) y guardrails. Por defecto se usa un endpoint alojado por el proveedor; se pueden autoalojar con Ollama o vLLM.
- **Almacenes de estado:** `state_storage` (memoria o PostgreSQL) para conversaciones de `/v1/responses`; caché de afinidad de modelo (memoria o Redis) para despliegues con varias réplicas.
- **CLI `planoai`:** instala, valida la configuración, arranca/para el stack, construye imágenes, muestra logs, inspecciona trazas y lanza el agente CLI.

### Flujo de una solicitud de ingreso

1. El cliente envía una petición a un listener de Plano (por ejemplo `:8001/v1/chat/completions`).
2. Envoy termina TLS (si aplica), decodifica HTTP/2 y la pasa a Bright Staff.
3. El router determina si la solicitud va a un agente, a un prompt target (heredado) o al modelo.
4. Si va a un agente, se ejecutan los filter chains configurados (guardrails, reescritura de consulta, contexto RAG, etc.).
5. El agente seleccionado recibe la solicitud enriquecida, ejecuta su bucle interno (herramientas, APIs, LLM a través del listener de modelo) y devuelve la respuesta.
6. Las decisiones de ruteo, filtros y llamadas quedan registradas en logs, métricas y trazas OTEL.

### Flujo de una solicitud hacia LLM (egress)

1. La aplicación o el agente llama a `http://<plano>:12000/v1` con formato OpenAI, Anthropic o Responses.
2. Se aplican filtros de entrada y rate limits (`ratelimits`).
3. El router resuelve el modelo por nombre, alias o preferencias (dominio/acción) y puede reordenar candidatos por coste o latencia.
4. Envoy gestiona la conexión al proveedor: TLS, SNI, reintentos, backoff, timeouts y circuit breaking.
5. El LLM Gateway traduce el formato cuando el proveedor no es compatible de forma nativa y devuelve la respuesta traducida al formato que espera el cliente.

## Características

### Orquestación de agentes

- Listener `type: agent` con `router: plano_orchestrator_v1`.
- Plano-Orchestrator analiza intención y contexto para elegir el agente adecuado entre los declarados.
- Soporta handoffs entre agentes en conversaciones multi-turno.
- Los agentes son servicios HTTP: no hay acoplamiento a Python, Node.js u otro framework.
- Cambiar o añadir agentes se hace en configuración (`agents` y `listeners`), sin tocar el código de los demás.
- Las descripciones de los agentes son críticas para el enrutamiento y deben documentar capacidades y patrones de preguntas que atienden.
- Integración futura anunciada: exponer agentes como herramientas MCP ("Agents as Tools").

### Enrutamiento de modelos LLM

Plano ofrece varias estrategias combinables:

| Estrategia | Comportamiento |
|------------|----------------|
| **Por modelo** | El cliente pide `provider/model` (por ejemplo `openai/gpt-5.2`, `anthropic/claude-sonnet-4-5`). |
| **Por alias** | El cliente pide un nombre semántico (`fast-model`) definido en `model_aliases`. |
| **Por preferencias** | El cliente no fija modelo; Plano-Orchestrator infiere dominio y acción y elige según `routing_preferences`. Cada ruta declara una lista ordenada `models`: la primera es primaria y las siguientes son fallbacks ante `429`/`5xx`. |
| **Por coste o latencia** | Con `selection_policy.prefer: cheapest|fastest`, el router reordena los candidatos con datos de `model_metrics_sources` (catálogo de precios o Prometheus). |

Otras capacidades:

- **Afinidad de modelo:** cabecera `X-Model-Affinity` para fijar la decisión de routing durante un bucle agéntico y evitar saltos de modelo entre pasos; caché en memoria o Redis para varias réplicas.
- **Route on user turn only:** `routing.route_on_user_only: true` para rutear solo al inicio de un turno de usuario y mantener el modelo en el resto del bucle.
- **Wildcards:** `provider/*` para expandir todos los modelos conocidos del proveedor.
- **Passthrough auth y headers:** reenvío de `Authorization` del cliente o cabeceras HTTP extra por proveedor.
- **Modelo por defecto:** `default: true` para solicitudes sin modelo o fallback. Si el modelo solicitado no existe en la configuración, Plano selecciona un modelo disponible.

### Proveedores soportados

- **Integración nativa:** OpenAI, Anthropic, DeepSeek, Mistral AI, Groq, Google Gemini, Together AI, xAI, Moonshot AI, Zhipu AI y Xiaomi MiMo.
- **Requieren `base_url`:** Azure OpenAI, Amazon Bedrock, Qwen (Alibaba), Ollama y proveedores compatibles con OpenAI mediante `provider_interface: openai`.
- Cualquier modelo de chat del proveedor puede usarse, no solo los ejemplos de la documentación.
- Soporte de múltiples instancias del mismo proveedor (distintas claves o cuotas), wildcards y modelos locales (Ollama, vLLM u otros endpoints compatibles).

### Filter Chains y guardrails

Los Filter Chains son listas ordenadas de servicios que se ejecutan en el camino de la solicitud antes o después del agente/LLM:

- **Filtros HTTP o MCP:** un filtro es un servicio direccionable por red (`type: http` o `type: mcp`, con `transport: streamable-http` por defecto).
- **Capacidades:** inspeccionar prompts y estado, mutar o enriquecer la solicitud, cortar el flujo y devolver error, o emitir logs/trazas.
- **Semántica de estados:** `200` continúa; `4xx` es un rechazo de política (se devuelve al cliente y no se llama al LLM/agente); `5xx` es un fallo del filtro.
- **Filtros de salida en listeners de modelo:** fallan cerrados (fail closed). Si el filtro rechaza o falla, la respuesta no se entrega al cliente. Deben ser `type: http` porque procesan respuestas SSE completas por evento; no se admite MCP para streaming.
- **Casos típicos:** protección contra jailbreak, moderación de contenido, validación de dominio (por ejemplo solo preguntas de soporte), reescritura de consultas, construcción de contexto RAG, memoria, redacción de PII.

Ejemplo de guardrail de entrada:

```yaml
filters:
  - id: input_guards
    url: http://localhost:10500

listeners:
  - type: agent
    name: agent_1
    port: 8001
    router: plano_orchestrator_v1
    agents:
      - id: rag_agent
        description: virtual assistant for retrieval augmented generation tasks
        filter_chain:
          - input_guards
```

### Estado conversacional

- La API `/v1/responses` mantiene el historial de conversación del lado de Plano.
- El cliente envía `previous_response_id` y solo el mensaje nuevo; Plano recupera y combina el contexto.
- Backends: `memory` (desarrollo, se pierde al reiniciar) o `postgres` (persistente, tabla `conversation_states`).
- Si no se configura `state_storage`, la gestión de estado está deshabilitada y el cliente debe enviar el historial completo.
- Funciona con cualquier proveedor configurado, no solo con OpenAI.

### Compatibilidad de clientes y protocolos

| Endpoint | Propósito |
|----------|-----------|
| `/v1/chat/completions` | Chat completions compatible con OpenAI |
| `/v1/responses` | API de Responses de OpenAI con gestión de estado conversacional |
| `/v1/messages` | Mensajes compatible con Anthropic |

Se puede usar el SDK de OpenAI, el SDK de Anthropic, `curl` o cualquier cliente HTTP apuntando la URL base al gateway de Plano.

### Observabilidad

- **Trazas OpenTelemetry:** Plano crea spans para ingreso (`plano(inbound)`), orquestación (`plano(orchestrator)`), routing (`plano(routing)`), filtros (`plano(filter)`), agente (`plano(agent)`) y LLM (`plano(llm)`).
- **Propagación W3C:** usa la cabecera `traceparent` para correlacionar extremo a extremo.
- **Métricas Prometheus:** endpoint de estadísticas de Envoy (`:19901/stats` según la guía de monitoring) y endpoint de Bright Staff (`:9092`, configurable con `METRICS_BIND_ADDRESS`) con métricas HTTP RED, de upstream LLM, routing, proceso y build.
- **Access logs:** por defecto en `~/plano_logs/access_*.log`, con formato estructurado de Envoy.
- **CLI de observabilidad:** `planoai obs` muestra una consola en vivo por petición (con coste estimado usando el catálogo público de DigitalOcean por defecto); `planoai trace` inspecciona trazas concretas con filtros `--where`, `--list`, `--since`, etc.
- **Exportadores:** configurables por OTLP/gRPC (`opentracing_grpc_endpoint`), PostHog y otros destinos compatibles con OpenTelemetry; atributos estáticos y cabeceras seleccionadas pueden añadirse a los spans.

### Signals™

Signals es una capa de instrumentación sin modelos (model-free) que analiza las trayectorias de interacción y adjunta atributos a las trazas OTEL existentes:

- **Interacción:** `misalignment` (corrección, reformulación, aclaración), `stagnation` (arrastre, repetición), `disengagement` (escalado a humano, abandono, postura negativa) y `satisfaction` (agradecimiento, confirmación, éxito).
- **Ejecución:** `failure` (argumentos inválidos, herramienta inexistente, uso incorrecto de credenciales/estado) y `loops` (reintento, deriva de parámetros, oscilación).
- **Entorno:** `exhaustion` (errores de API, timeouts, rate limits, red, respuestas malformadas, desbordamiento de contexto).
- Emite atributos como `signals.quality` (`excellent`, `good`, `neutral`, `poor`, `severe`), `signals.quality_score` (0–100), `signals.turn_count`, `signals.efficiency_score`, conteos y severidades por categoría, además de eventos `signal.<tipo>` con evidencia.
- Las sesiones problemáticas se marcan con 🚩 en el nombre del span.
- Está habilitado por defecto en el camino de la solicitud; se puede desactivar con `overrides.disable_signals: true` para ahorrar CPU.
- **Limitaciones:** patrones orientados al inglés; no mide finalización real de tareas, corrección factual, abandono silencioso ni matices en otros idiomas. Complementa, no sustituye, la evaluación de calidad de dominio.

## Primeros pasos

### Requisitos

- Python 3.10+.
- Modo nativo (por defecto): Linux `x86_64`/`aarch64` o macOS Apple Silicon. En la primera ejecución se descargan y cachean Envoy, plugins WASM y Bright Staff en `~/.plano/`.
- Modo Docker (opcional, `--docker`): Docker 24+ y Docker Compose 2.29+.
- En Windows no hay soporte nativo documentado; usar Docker (o WSL2/Linux) si se necesita.

### Instalación

Con `uv` (recomendado):

```bash
uv tool install planoai==0.4.40
```

Con `pip`:

```bash
python -m venv venv
source venv/bin/activate   # En Windows: venv\Scripts\activate
pip install planoai==0.4.40
```

### Configuración mínima como proxy de modelos

Crear `plano_config.yaml`:

```yaml
version: v0.4.0

listeners:
  - type: model
    name: llm_gateway
    address: 0.0.0.0
    port: 12000

model_providers:
  - model: openai/gpt-4o
    access_key: $OPENAI_API_KEY
    default: true

  - model: anthropic/claude-sonnet-4-5
    access_key: $ANTHROPIC_API_KEY
```

Definir las variables de entorno (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) o un `.env`, y arrancar:

```bash
planoai up plano_config.yaml
# Modo Docker:
planoai up plano_config.yaml --docker
```

Detener:

```bash
planoai down
```

### Llamar al gateway

Con `curl`:

```bash
curl http://localhost:12000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-4o",
    "messages": [{"role": "user", "content": "¿Cuál es la capital de Francia?"}]
  }'
```

Con el SDK de OpenAI:

```python
from openai import OpenAI

client = OpenAI(
    api_key="--",
    base_url="http://127.0.0.1:12000/v1",
)

response = client.chat.completions.create(
    model="openai/gpt-4o",
    messages=[{"role": "user", "content": "¿Cuál es la capital de Francia?"}],
)

print(response.choices[0].message.content)
```

> Si el modelo solicitado no está configurado, Plano selecciona un modelo disponible (por defecto el marcado con `default: true`).

### Configurar agentes

```yaml
version: v0.3.0

agents:
  - id: weather_agent
    url: http://localhost:10510
  - id: flight_agent
    url: http://localhost:10520

model_providers:
  - model: openai/gpt-4o
    access_key: $OPENAI_API_KEY
    default: true

listeners:
  - type: agent
    name: travel_assistant
    port: 8001
    router: plano_orchestrator_v1
    agents:
      - id: weather_agent
        description: |
          WeatherAgent obtiene clima actual y pronósticos para cualquier ciudad.
          Responde preguntas como "¿Qué tiempo hace en París?".
      - id: flight_agent
        description: |
          FlightAgent busca vuelos entre aeropuertos y muestra estado en tiempo real.

tracing:
  random_sampling: 100
```

Los agentes son servicios HTTP que exponen `/v1/chat/completions`; sus llamadas a LLM deben apuntar al listener de modelo de Plano (`:12000/v1`) para mantener routing, observabilidad y políticas centralizadas.

También se puede generar un esqueleto de configuración con el asistente:

```bash
planoai init
planoai init --list-templates
planoai init --template coding_agent_routing
```

## Configuración ampliada

Plano usa un único archivo YAML (`plano_config.yaml`) con las siguientes secciones principales:

| Sección | Uso |
|---------|-----|
| `version` | Versión del esquema (`v0.4.0` en la referencia actual; ejemplos antiguos usan `v0.1.0`–`v0.3.0`). |
| `listeners` | Define listeners `agent`, `model` o `prompt`, con puerto, dirección, timeout, reintentos y filtros. |
| `agents` | Servicios HTTP de agentes con `id`, `url` y opcionalmente descripción. |
| `filters` | Servicios de filtro HTTP/MCP reutilizables. |
| `model_providers` / `llm_providers` | Proveedores, modelos, claves, `base_url`, `headers`, `default`, `passthrough_auth`. |
| `model_aliases` | Nombres semánticos a modelos. |
| `routing_preferences` | Rutas por dominio/acción con lista de modelos candidatos y `selection_policy`. |
| `model_metrics_sources` | Fuentes de coste (DigitalOcean por defecto o models.dev) y latencia (Prometheus). |
| `routing` | Afinidad de modelo (`session_ttl_seconds`, `session_max_entries`), caché `memory`/`redis`, `route_on_user_only`. |
| `state_storage` | Almacenamiento de estado conversacional: `memory` o `postgres`. |
| `ratelimits` | Límites de tokens por modelo y selector (cabecera/valor), con unidad `minute`, `hour` o `day`. |
| `prompt_guards` | Guardrails globales de ingreso (por ejemplo `jailbreak`). |
| `prompt_targets` | Function calling determinista heredado (deprecado desde v0.4.22). |
| `endpoints` | Clústeres de endpoints HTTP/HTTPS reutilizables. |
| `tracing` | Muestreo, endpoint OTLP/gRPC, spans internos, atributos y exportadores. |
| `overrides` | Ajustes: `llm_routing_model`, `agent_orchestration_model`, `upstream_connect_timeout`, `disable_signals`, entre otros. |

Ejemplo de ruteo por preferencias con fallback y selección por coste:

```yaml
version: v0.4.0

listeners:
  - type: model
    name: egress_traffic
    address: 0.0.0.0
    port: 12000
    timeout: 30s

model_providers:
  - model: openai/gpt-5.2
    access_key: $OPENAI_API_KEY
    default: true
  - model: openai/gpt-5
    access_key: $OPENAI_API_KEY
  - model: anthropic/claude-sonnet-4-5
    access_key: $ANTHROPIC_API_KEY

routing_preferences:
  - name: code review
    description: reviewing, analyzing, and suggesting improvements to existing code
    models:
      - anthropic/claude-sonnet-4-5
      - openai/gpt-5
    selection_policy:
      prefer: cheapest

model_metrics_sources:
  - type: cost
    provider: models.dev
    url: https://models.dev/api.json
```

### Rate limiting

```yaml
ratelimits:
  - model: openai/gpt-4o
    selector:
      key: x-user-id
      value: "*"
    limit:
      tokens: 100000
      unit: hour
```

### Persistencia de estado y afinidad

```yaml
state_storage:
  type: postgres
  connection_string: "postgresql://usuario:$DB_PASSWORD@db.example.com:5432/plano"

routing:
  session_ttl_seconds: 600
  session_max_entries: 10000
  session_cache:
    type: redis
    url: redis://redis:6379
```

## Despliegue en producción

### Modos de ejecución

| Modo | Detalle |
|------|---------|
| **Nativo** | Binarios precompilados de Envoy, WASM y Bright Staff en `~/.plano/`; archivos de runtime en `~/.plano/run/`. Soporta `--foreground`, `--with-tracing`. |
| **Docker** | Imagen `katanemo/plano:0.4.40`. El contenedor incluye Envoy, plugins WASM y Bright Staff gestionados internamente por supervisord. |
| **Kubernetes** | Un Deployment con la imagen de Plano; `plano_config.yaml` en ConfigMap, claves en Secret y sondas `/healthz` en el puerto 12000. |

`planoai up` / `planoai down` también admiten `--docker`; existe `planoai build` para construir la imagen desde el código fuente.

### Buenas prácticas de despliegue

- Fijar siempre la versión de la imagen o paquete; evitar `latest`.
- Inyectar claves y contraseñas por variables de entorno o secretos, nunca en el YAML versionado.
- Montar la configuración como ConfigMap/archivo de solo lectura y versionarla en Git.
- Para varias réplicas, usar Redis en `routing.session_cache` para compartir afinidad de modelo.
- Para producción con estado conversacional, usar PostgreSQL y aplicar el esquema `conversation_states` antes de arrancar.
- Configurar al menos dos réplicas si el gateway es crítico y colocar un balanceador delante.
- Probar explícitamente los fallos de `429`/`5xx`: los candidatos adicionales de `routing_preferences` son fallbacks que el cliente reintenta.
- Verificar la compatibilidad de `base_url` y `provider_interface` al integrar gateways existentes (por ejemplo LiteLLM).

## Seguridad y gobierno

- **Credenciales:** las claves de proveedor se referencian con `$VARIABLE`; Plano las sustituye al arrancar. No se recomienda incrustarlas en el YAML.
- **Guardrails centralizados:** los Filter Chains permiten aplicar políticas de contenido, dominio, jailbreak o redacción una sola vez para todos los agentes y modelos.
- **Fail closed en salida:** los filtros de salida rechazan la respuesta antes de entregarla al cliente si fallan o bloquean.
- **Rate limits:** límites de tokens por modelo y selector para evitar abuso o sobrecoste.
- **Self-hosting del orquestador:** por defecto las decisiones de routing/orquestación usan el endpoint alojado de Plano; para entornos regulados o con datos sensibles conviene autoalojar Plano-Orchestrator (vLLM con GPU u Ollama en desarrollo) o revisar qué datos salen hacia el endpoint alojado.
- **Data plane en tu red:** Plano puede ejecutarse en VPC, Kubernetes o on-premises; las claves y la configuración permanecen en tu infraestructura.
- **Trazas y logs:** las trazas y access logs pueden contener prompts y respuestas; hay que definir muestreo, retención, redacción y control de acceso al backend OTEL.
- **Passthrough auth:** útil delante de gateways con claves virtuales propias, pero implica que la autenticación fuerte recae en el servicio aguas arriba.
- **No sustituye** la autenticación, autorización ni el sandbox de tu aplicación.

## Casos de uso

- **Orquestación multiagente:** varios agentes especializados (clima, vuelos, soporte, documentación) en distintos lenguajes, con routing por intención y handoffs entre turnos.
- **Gateway LLM unificado:** un único endpoint OpenAI/Anthropic/Responses para varios proveedores, con alias, fallbacks y selección por coste o latencia.
- **Gobierno centralizado de políticas:** guardrails de contenido, dominio y seguridad aplicados por igual a todos los agentes.
- **RAG y ingeniería de contexto:** reescritura de consultas y enriquecimiento de contexto como filtros reutilizables antes del agente.
- **Observabilidad agéntica:** trazas OTEL automáticas y Signals para detectar frustración, bucles de herramientas o fallos de entorno.
- **Ciclo de mejora continua:** usar trazas y Signals priorizadas para construir datasets de preferencias/evaluación y mejorar prompts, rutas y modelos.
- **Entornos regulados y on-premises:** control del dato y despliegue en la propia infraestructura, con orquestador autoalojado.
- **Agentes de código y plataformas internas:** estandarizar acceso a modelos y trazas para múltiples equipos y herramientas.
- **Pruebas A/B y canary de agentes/modelos:** cambiar variantes en configuración sin desplegar código en los clientes.

## Limitaciones y riesgos

- **Proyecto en evolución `0.x`:** el esquema de configuración ha cambiado entre versiones (`v0.1.0` a `v0.4.0`), con alias heredados (`llm_providers`), migraciones automáticas y funcionalidades deprecadas (Prompt Targets desde v0.4.22). Hay que fijar versiones y revisar notas de actualización.
- **Prompt Targets deprecados:** nuevos desarrollos deben usar agentes con definiciones de herramientas en lugar de `prompt_targets`.
- **Soporte nativo limitado de sistemas:** sin Windows nativo documentado; Linux (x86_64/aarch64) y macOS Apple Silicon. En Windows se requiere Docker/WSL.
- **Orquestador alojado por defecto:** el uso por defecto del endpoint alojado de Plano-Orchestrator puede no ser aceptable para datos sensibles o requisitos de residencia; hay que autoalojarlo y, en producción, prever GPU para vLLM.
- **Dependencia de Envoy/Bright Staff:** mayor complejidad operativa que un gateway gestionado; hay que operar procesos, configuración, actualizaciones, Redis/PostgreSQL opcionales y observabilidad.
- **Salto de red adicional:** introduce latencia y un punto único de fallo si no se despliega con redundancia.
- **Signals no es evaluación completa:** patrones en inglés, no detecta abandono silencioso, no mide finalización real ni corrección factual.
- **Filtros de salida:** no admiten MCP para streaming, trabajan con eventos SSE completos y tienen límite de 64 MiB para respuestas no streaming.
- **Ecosistema de proveedores:** buena cobertura de proveedores populares, pero menor que la de gateways especializados como Vercel AI Gateway o LiteLLM en catálogo y antigüedad.
- **No es un framework de agentes, sandbox ni sistema de evaluación:** la lógica del agente, las herramientas y la seguridad de ejecución siguen siendo responsabilidad de la aplicación.
- **Documentación y comportamiento cambian con frecuencia:** verificar la documentación de la versión fijada antes de diseñar integraciones.

## Licenciamiento y costes

- **Software Plano:** Apache-2.0 (uso, modificación y distribución permitidos con atribución y sin garantía).
- **Modelos Plano y Plano-Orchestrator:** publicados en Hugging Face por Katanemo; verificar la licencia y condiciones de cada variante (4B, 4B-FP8, 30B-A3B, 30B-A3B-FP8).
- **Servicio alojado:** según el README, Plano y la familia de LLMs Plano se alojan gratuitamente en la región US-central para facilitar el primer uso; para producción se recomienda autoalojar los modelos o contactar al proveedor para obtener claves de API.
- **Costes de terceros:** las llamadas a OpenAI, Anthropic, Google, Bedrock u otros proveedores se facturan según el proveedor.
- **Infraestructura:** en autoalojado, sumar servidores/contenedores, almacenamiento, PostgreSQL y Redis si se usan, más el coste de observabilidad.
- **Tarifa pública del servicio gestionado:** no hay una tarifa pública verificada en la documentación consultada; requiere cotización con el proveedor.

## Comparación con LiteLLM y Vercel AI Gateway

| Criterio | Plano | [LiteLLM](litellm.md) | [Vercel AI Gateway](vercel-ai-gateway.md) |
|----------|-------|-----------------------|------------------------------------------|
| **Enfoque** | Proxy y data plane para apps agénticas | Gateway LLM y de herramientas | Gateway LLM gestionado |
| **Licencia** | Apache-2.0 | MIT + funciones Enterprise | Servicio propietario |
| **Despliegue** | Nativo, Docker, Kubernetes (autoalojado) | Autoalojado (Docker/Helm/Terraform) | SaaS gestionado |
| **Datos** | En tu infraestructura | En tu infraestructura | En Vercel |
| **Protocolos** | OpenAI Chat Completions, Responses, Anthropic Messages | OpenAI-compatible, MCP, A2A | AI SDK, OpenAI, Anthropic |
| **Routing LLM** | Modelo, alias, preferencias dominio/acción, coste/latencia, afinidad de sesión | Estrategias de balanceo, orden, fallback, Auto Router | Orden de proveedores, fallback de modelos |
| **Orquestación de agentes** | Nativa (Plano-Orchestrator, agentes HTTP, handoffs) | No es su foco principal | No documentada |
| **Guardrails** | Filter Chains HTTP/MCP en ingreso y salida | Guardrails integrados | Políticas y proveedores permitidos |
| **Observabilidad** | OTEL + Signals™ + métricas Prometheus + CLI `obs`/`trace` | OTEL, Langfuse, métricas, UI | Dashboard, logs, reporting |
| **Estado conversacional** | `/v1/responses` con memoria o PostgreSQL | Gestión de estado del proxy/BD | Depende del cliente/SDK |
| **Coste** | Apache-2.0 + infraestructura; orquestador hosted en fase inicial | MIT + infraestructura + Enterprise | Sin markup + planes |
| **Operación** | Autooperada | Autooperada | Cero |

Elegir Plano si se necesita orquestación multiagente, guardrails programables y Signals junto con control de la infraestructura. Elegir LiteLLM si el foco es un gateway LLM maduro con gestión de claves, presupuestos y MCP/A2A. Elegir Vercel AI Gateway si se prioriza cero operación y el ecosistema Vercel.

## Recomendaciones

1. Empezar con Plano como proxy de modelos (listener `type: model`) y añadir orquestación de agentes cuando el caso lo justifique.
2. Fijar la versión de `planoai` y de la imagen; probar actualizaciones en un entorno de staging por los cambios de esquema `0.x`.
3. Gestionar las claves con variables de entorno o un gestor de secretos; nunca en el YAML del repositorio.
4. Escribir descripciones de agentes y rutas claras y específicas: son la entrada principal del orquestador y del router por preferencias.
5. Configurar `routing_preferences` con modelos primarios y fallbacks, y usar `selection_policy` con una fuente de coste o latencia si se busca optimizar.
6. Usar `X-Model-Affinity` en bucles agénticos con herramientas y Redis como caché si hay varias réplicas.
7. Definir guardrails como servicios HTTP/MCP versionados y probar los códigos `4xx`/`5xx` y el comportamiento fail-closed de salida.
8. Autoalojar Plano-Orchestrator en producción si los prompts son sensibles o se requiere residencia de datos.
9. Configurar PostgreSQL para estado conversacional en producción y políticas de retención/limpieza.
10. Instrumentar OTEL y revisar periódicamente métricas de latencia, TTFT, tokens, errores y señales `severe`/`poor`.
11. Definir muestreo y redacción de trazas/logs para no exponer prompts o datos personales.
12. Mantener un plan de salida: los clientes usan APIs OpenAI/Anthropic estándar, así que debe ser posible redirigir el `base_url` a otro gateway.

## Ver también

- [AI Gateway: concepto y comparativa](README.md)
- [LiteLLM](litellm.md)
- [Vercel AI Gateway](vercel-ai-gateway.md)
- [Cloudflare AI Gateway](../../cloud/Cloudflare/AI-Gateway.md)
- [Agentes de IA](../agentes-ia/README.md)
- [Gestión y gobierno de agentes](../agentes-ia/gestion-y-gobierno/README.md)
- [Observabilidad de IA](../observabilidad/README.md)
- [OpenCode V2](../agentes-codigo/opencode-v2.md)
- [MCP](../MCP.md)
- [vLLM y SGLang](../vllm_sglang.md)

## Referencias

- Sitio oficial: <https://planoai.dev/>
- Documentación: <https://docs.planoai.dev/>
- Overview: <https://docs.planoai.dev/get_started/overview.html>
- Intro to Plano: <https://docs.planoai.dev/get_started/intro_to_plano.html>
- Quickstart: <https://docs.planoai.dev/get_started/quickstart.html>
- Listeners: <https://docs.planoai.dev/concepts/listeners.html>
- Agentes: <https://docs.planoai.dev/concepts/agents.html>
- Filter Chains: <https://docs.planoai.dev/concepts/filter_chain.html>
- Signals™: <https://docs.planoai.dev/concepts/signals.html>
- LLM Routing: <https://docs.planoai.dev/guides/llm_router.html>
- Orchestration: <https://docs.planoai.dev/guides/orchestration.html>
- Guardrails: <https://docs.planoai.dev/guides/prompt_guard.html>
- Conversational State: <https://docs.planoai.dev/guides/state.html>
- Observability: <https://docs.planoai.dev/guides/observability/observability.html>
- Tech Overview y Request Lifecycle: <https://docs.planoai.dev/resources/tech_overview/request_lifecycle.html>
- Deployment: <https://docs.planoai.dev/resources/deployment.html>
- Configuration Reference: <https://docs.planoai.dev/resources/configuration_reference.html>
- CLI Reference: <https://docs.planoai.dev/resources/cli_reference.html>
- GitHub: <https://github.com/katanemo/plano>
- Repositorio de quickstart: <https://github.com/plano-ai/plano-quickstart>
- Colección Plano-Orchestrator en Hugging Face: <https://huggingface.co/collections/katanemo/plano-orchestrator>
- Repositorio de Signals: <https://github.com/katanemo/signals>
- Paper de Signals: <https://arxiv.org/abs/2604.00356>
