# ContextForge (MCP Gateway)

> Documento revisado: 2026-12-23
> Producto documentado: [IBM ContextForge](https://github.com/IBM/mcp-context-forge)
> Licencia: Apache 2.0
> Paquete PyPI: `mcp-contextforge-gateway`

## Descripción

ContextForge es un registro y proxy open source, autoalojado, que federa servidores **MCP**, servidores **A2A** y APIs **REST/gRPC** detrás de un único endpoint. Los clientes de IA (agentes, IDEs, CLIs) se conectan al gateway; este descubre, autentica, limita y observa las llamadas a las herramientas y agentes que hay detrás.

A diferencia de [LiteLLM](litellm.md) y [Vercel AI Gateway](vercel-ai-gateway.md), cuyo centro es el **tráfico a modelos**, ContextForge se centra en el **tráfico a herramientas y agentes**:

| Capa | Qué hace |
|------|----------|
| **Tools Gateway** | MCP, REST, traducción gRPC a MCP, compresión TOON |
| **Agent Gateway** | Protocolo A2A, enrutado de agentes compatibles con OpenAI y Anthropic |
| **API Gateway** | Rate limiting, autenticación, reintentos y reverse proxy para servicios REST |
| **Plugins** | Más de 40 plugins de transportes, protocolos e integraciones |
| **Observabilidad** | Trazas OpenTelemetry (Phoenix, Jaeger, Zipkin y otros backends OTLP) |

Es en sí mismo un servidor MCP conforme al estándar. Se instala desde PyPI o como imagen de contenedor, y escala a varios clústeres Kubernetes con federación y caché sobre Redis.

> El nombre del producto es ContextForge. El repositorio y algunos artefactos conservan el nombre histórico `mcp-context-forge` y el módulo Python `mcpgateway`.

## Qué problema resuelve

Sin gateway, cada cliente configura a mano cada servidor MCP, con sus credenciales y su transporte:

```
Cliente A ──> servidor MCP 1 (stdio)
Cliente A ──> servidor MCP 2 (SSE)
Cliente B ──> servidor MCP 1 (stdio)
Cliente B ──> API REST (sin MCP)
```

Con ContextForge:

```
Cliente A ─┐                      ┌─> servidor MCP 1
Cliente B ─┼─> ContextForge ──────┼─> servidor MCP 2
Cliente C ─┘   (un endpoint)      ├─> API REST / gRPC (virtualizada)
                                  └─> agente A2A
```

Beneficios:

- **Un endpoint** y un catálogo de herramientas, prompts y recursos para todos los clientes.
- **Gobierno central** de autenticación, permisos y límites de uso.
- **Virtualización**: expone APIs REST y gRPC existentes como herramientas MCP sin reescribirlas.
- **Servidores virtuales**: agrupa herramientas de varios orígenes en un servidor MCP a medida.
- **Observabilidad** uniforme de todas las llamadas.
- **Traducción de transportes**: un servidor MCP por stdio se expone por SSE o Streamable HTTP.

## Arquitectura

```
┌─────────────────────────────────────────────┐
│ Clientes MCP                                │
│ agentes · IDEs · CLIs · MCP Inspector       │
└──────────────────┬──────────────────────────┘
                   │  Streamable HTTP · SSE · WebSocket · JSON-RPC
                   ▼
┌─────────────────────────────────────────────┐
│ ContextForge (:4444)                        │
│                                             │
│ - Registro de gateways, tools, prompts,     │
│   resources y servidores virtuales          │
│ - Autenticación: JWT, Basic, SSO (OIDC)     │
│ - RBAC y equipos                            │
│ - Reintentos, timeouts, rate limiting       │
│ - Adaptadores REST→MCP y gRPC→MCP           │
│ - A2A: registro e invocación de agentes     │
│ - Plugins                                   │
│ - Admin UI, health, métricas, trazas OTLP   │
└───────┬──────────────────┬──────────────────┘
        │                  │
        ▼                  ▼
┌───────────────┐   ┌─────────────────────────┐
│ Base de datos │   │ Redis                   │
│ PostgreSQL    │   │ caché, sesiones y       │
│ (SQLite en    │   │ federación entre        │
│  desarrollo)  │   │ instancias              │
└───────────────┘   └─────────────────────────┘
        │
        ▼
┌─────────────────────────────────────────────┐
│ Backends                                    │
│ servidores MCP · APIs REST · gRPC · A2A     │
└─────────────────────────────────────────────┘
```

Componentes:

- **Gateway (aplicación FastAPI):** núcleo del servicio; paquete `mcpgateway`.
- **Admin UI:** interfaz integrada con HTMX y Alpine.js para gestionar el catálogo, ver logs y configurar.
- **Web UI (opcional):** interfaz rediseñada que corre en un contenedor aparte y usa la API del gateway.
- **Base de datos:** SQLite por defecto en desarrollo; PostgreSQL para producción.
- **Redis:** caché, almacén de sesiones y federación entre réplicas.
- **Nginx:** proxy inverso con caché en el stack de Docker Compose.
- **`mcpgateway.translate`:** utilidad que expone un servidor MCP stdio por SSE y Streamable HTTP.
- **Plugins:** extienden transportes, protocolos y políticas.

## Conceptos clave

| Concepto | Significado |
|----------|-------------|
| **Gateway (peer)** | Un servidor MCP remoto, u otro ContextForge, que se registra en el catálogo. Se registra con `POST /gateways` |
| **Tool** | Herramienta invocable, nativa de un servidor MCP o adaptada desde una API REST/gRPC |
| **Resource** | Contenido accesible por URI, con detección de MIME, caché y actualizaciones por SSE |
| **Prompt** | Plantilla Jinja2 con soporte multimodal y versionado con rollback |
| **Virtual server** | Servidor MCP lógico que agrupa tools, prompts y resources de varios orígenes. Se publica en `/servers/{id}/mcp` |
| **A2A agent** | Agente externo (OpenAI, Anthropic o propio) registrado para ser invocado a través del gateway |
| **Federación** | Un ContextForge descubre y consume catálogos de otros ContextForge |
| **UAID** | Identificador de agente para enrutado entre gateways; exige lista de dominios permitidos |
| **Plugin** | Extensión que añade transportes, protocolos, filtros o integraciones |
| **TOON** | Formato de compresión de respuestas de herramientas para reducir tokens |

## Características

### Federación y protocolos

- Federa varios servidores MCP y servicios REST en un catálogo único.
- Permite elegir la versión del protocolo MCP (por ejemplo `2025-11-25`).
- Transportes: HTTP, JSON-RPC, WebSocket, SSE con keepalive configurable y Streamable HTTP. El transporte stdio está disponible para uso del lado servidor.
- Integración A2A con agentes externos.

### Virtualización de APIs

- **REST a MCP:** extrae el JSON Schema, admite cabeceras, tokens y autenticación personalizada, y aplica políticas de reintento, timeout y rate limit.
- **gRPC a MCP:** descubre servicios y métodos mediante reflexión del servidor.
- **Servidores virtuales:** combinan herramientas de varios orígenes con una configuración mínima.

### Registros unificados

- **Tools:** nativas o adaptadas, con validación de entrada y control de concurrencia.
- **Prompts:** plantillas Jinja2, soporte multimodal, versionado y rollback.
- **Resources:** acceso por URI, detección de MIME, caché y actualizaciones por SSE.

### Seguridad y acceso

- Autenticación Basic, JWT o esquemas personalizados.
- SSO con OAuth2 y OpenID Connect; el repositorio incluye un perfil con Keycloak para pruebas.
- Tokens OAuth por usuario y cabecera `X-Upstream-Authorization` para reenviar credenciales al backend.
- RBAC y equipos.
- Valores seguros por defecto: se exige `jti` y expiración en los tokens (`REQUIRE_JTI`, `REQUIRE_TOKEN_EXPIRATION`) y el autorregistro público está desactivado (`PUBLIC_REGISTRATION_ENABLED=false`).
- Protección SSRF configurable (`SSRF_ALLOW_PRIVATE_NETWORKS`, `SSRF_ALLOWED_NETWORKS`).
- Límites de tamaño de contenido: 100 KB por recurso y 10 KB por prompt por defecto.
- Cifrado de las credenciales almacenadas con `AUTH_ENCRYPTION_SECRET`.

### Observabilidad

- Trazas OpenTelemetry con backends Phoenix, Jaeger, Zipkin, Tempo, Datadog y New Relic.
- Trazado distribuido entre gateways federados.
- Instrumentación automática de tools, prompts, resources y operaciones del gateway.
- Métricas específicas de LLM: uso de tokens, coste y rendimiento del modelo.
- Logs estructurados, visor de logs con filtros y exportación, endpoints de salud y métricas.
- Sin coste cuando la observabilidad está desactivada.

### Extensibilidad

- Más de 40 plugins para transportes, protocolos e integraciones.
- API REST completa, con Swagger UI y ReDoc cuando el servidor está activo.
- Admin UI con soporte para despliegues sin internet (`MCPGATEWAY_UI_AIRGAPPED=true`).

## Instalación y puesta en marcha

### Requisitos

- Python 3.11 o superior (instalación por PyPI).
- `curl` y `jq` para las pruebas de humo.
- Docker o Podman para contenedores. La imagen de producción no soporta arm64; en Apple Silicon se usa Rosetta o la instalación por PyPI.

### Secretos obligatorios

El gateway **no arranca** sin estas dos variables, ni siquiera en desarrollo:

| Variable | Función |
|----------|---------|
| `JWT_SECRET_KEY` | Secreto HMAC para firmar JWT (32 caracteres o más) |
| `AUTH_ENCRYPTION_SECRET` | Frase para cifrar credenciales guardadas |

Se generan con:

```bash
python3 -m mcpgateway.scripts.init_secrets
```

Además hay que definir `PLATFORM_ADMIN_PASSWORD` y `BASIC_AUTH_PASSWORD` con valores fuertes. El administrador inicial es `PLATFORM_ADMIN_EMAIL` (por defecto `admin@example.com`).

### Inicio rápido con uvx

```bash
python3 -m mcpgateway.scripts.init_secrets
export JWT_SECRET_KEY="$(grep '^JWT_SECRET_KEY=' .env.secrets | cut -d= -f2)"
export AUTH_ENCRYPTION_SECRET="$(grep '^AUTH_ENCRYPTION_SECRET=' .env.secrets | cut -d= -f2)"

MCPGATEWAY_UI_ENABLED=true \
MCPGATEWAY_ADMIN_API_ENABLED=true \
PLATFORM_ADMIN_EMAIL=admin@example.com \
uvx --from mcp-contextforge-gateway mcpgateway --host 0.0.0.0 --port 4444
```

### Instalación con pip

```bash
mkdir mcpgateway && cd mcpgateway
python3 -m venv .venv && source .venv/bin/activate
pip install mcp-contextforge-gateway

curl -O https://raw.githubusercontent.com/IBM/mcp-context-forge/main/.env.example
cp .env.example .env
python3 -m mcpgateway.scripts.init_secrets --patch-env .env

mcpgateway --host 0.0.0.0 --port 4444
```

En Windows con PowerShell el activador es `.\.venv\Scripts\Activate.ps1` y el ejecutable `mcpgateway.exe`.

### Generar un token y probar

```bash
export JWT_SECRET_KEY=$(grep '^JWT_SECRET_KEY=' .env | cut -d= -f2)
export MCPGATEWAY_BEARER_TOKEN=$(python3 -m mcpgateway.utils.create_jwt_token \
    --username admin@example.com --exp 10080 --secret "$JWT_SECRET_KEY")

curl -s -H "Authorization: Bearer $MCPGATEWAY_BEARER_TOKEN" http://127.0.0.1:4444/version | jq
```

### Registrar un servidor MCP y publicar un servidor virtual

```bash
# 1. Exponer un servidor MCP stdio por SSE y Streamable HTTP
python3 -m mcpgateway.translate \
     --stdio "uvx mcp-server-git" \
     --expose-sse --expose-streamable-http \
     --port 9000

# 2. Registrarlo en el gateway
curl -s -X POST -H "Authorization: Bearer $MCPGATEWAY_BEARER_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name":"git","url":"http://localhost:9000/sse"}' \
     http://localhost:4444/gateways

# 3. Ver el catálogo de herramientas
curl -s -H "Authorization: Bearer $MCPGATEWAY_BEARER_TOKEN" http://localhost:4444/tools | jq

# 4. Crear un servidor virtual con herramientas elegidas
curl -s -X POST -H "Authorization: Bearer $MCPGATEWAY_BEARER_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"server":{"name":"git_server","description":"Herramientas Git","associated_tools":["<ID_TOOL>"]}}' \
     http://localhost:4444/servers | jq
```

El cliente MCP se conecta con transporte Streamable HTTP a:

```text
http://localhost:4444/servers/<UUID_SERVIDOR>/mcp
```

con la cabecera `Authorization: Bearer <token>`. Para inspeccionarlo se puede usar `npx -y @modelcontextprotocol/inspector`.

### Contenedor

```bash
docker run -d --name mcpgateway \
  -p 4444:4444 \
  -e MCPGATEWAY_UI_ENABLED=true \
  -e MCPGATEWAY_ADMIN_API_ENABLED=true \
  -e HOST=0.0.0.0 \
  -e JWT_SECRET_KEY="${JWT_SECRET_KEY}" \
  -e AUTH_ENCRYPTION_SECRET="${AUTH_ENCRYPTION_SECRET}" \
  -e AUTH_REQUIRED=true \
  -e PLATFORM_ADMIN_EMAIL=admin@example.com \
  -e PLATFORM_ADMIN_PASSWORD='<contraseña-fuerte>' \
  -e DATABASE_URL=sqlite:///./mcp.db \
  ghcr.io/ibm/mcp-context-forge:<version>
```

Admin UI en `http://localhost:4444/admin`. Con Podman el comando es equivalente.

## Configuración

Se configura con variables de entorno o un archivo `.env` (plantilla `.env.example`). El gateway valida la configuración con Pydantic y falla al arrancar si falta un valor obligatorio o es un marcador de posición. La referencia completa cubre más de 300 variables.

| Variable | Descripción | Valor por defecto |
|----------|-------------|-------------------|
| `HOST` | Dirección de escucha | `0.0.0.0` |
| `MCPGATEWAY_UI_ENABLED` | Activa la Admin UI | `true` |
| `MCPGATEWAY_ADMIN_API_ENABLED` | Activa la API de administración | `true` |
| `DATABASE_URL` | URL SQLAlchemy | `sqlite:///./mcp.db` |
| `SECURE_COOKIES` | Poner `true` con HTTPS | `false` (desarrollo) |
| `REQUIRE_JTI` | Exige `jti` en los tokens | `true` |
| `REQUIRE_TOKEN_EXPIRATION` | Exige `exp` en los tokens | `true` |
| `PUBLIC_REGISTRATION_ENABLED` | Autorregistro de usuarios | `false` |
| `CONTENT_MAX_RESOURCE_SIZE` | Tamaño máximo de recurso | 100 KB |
| `CONTENT_MAX_PROMPT_SIZE` | Tamaño máximo de prompt | 10 KB |

Para PostgreSQL se instala el driver `psycopg` y se usa:

```text
DATABASE_URL=postgresql+psycopg://usuario:password@host:5432/mcp
```

### Enrutado entre gateways (UAID)

El enrutado entre gateways exige configuración explícita. Una lista vacía de dominios bloquea todo (fail-closed).

```text
UAID_ALLOWED_DOMAINS=["gateway1.example.com", "gateway2.example.com"]
AUTH_REQUIRED=true
UAID_FORWARD_AUTH=true
```

Ambos gateways deben confiar en el mismo emisor JWT, ya sea con el mismo `JWT_SECRET_KEY` o con SSO federado.

## Despliegue

| Modo | Comando o recurso | Base de datos | Uso |
|------|-------------------|---------------|-----|
| Desarrollo | `make dev` (Uvicorn, puerto 8000) | SQLite | Una instancia con recarga automática |
| Un nodo | `make serve` (Gunicorn, puerto 4444) | SQLite | Producción simple con varios workers |
| Un nodo con TLS | `make serve-ssl` | SQLite | HTTPS en el puerto 4444 |
| Stack completo | `make compose-up` (Nginx, puerto 8080) | PostgreSQL y Redis | Tres réplicas balanceadas |
| SSO de prueba | `make compose-sso` | PostgreSQL y Redis | Keycloak en el puerto 8180 |
| Kubernetes | Chart Helm en `charts/mcp-stack` | PostgreSQL y Redis | Producción con HPA y varias réplicas |

Plataformas con guía oficial: AWS (ECS/EKS), Azure (AKS), Google Cloud (Cloud Run), IBM Cloud (Code Engine), Kubernetes (Helm) y OpenShift.

### Docker Compose

```bash
git clone https://github.com/IBM/mcp-context-forge.git
cd mcp-context-forge

cp .env.example .env
python3 -m mcpgateway.scripts.init_secrets --patch-env .env

docker pull ghcr.io/ibm/mcp-context-forge:latest
echo 'IMAGE_LOCAL=ghcr.io/ibm/mcp-context-forge:latest' >> .env
docker compose build nginx
docker compose up -d
```

El stack incluye PostgreSQL, Redis, el gateway, Nginx en el puerto 8080, pgAdmin y Redis Insight. La compilación local de la imagen del gateway requiere artefactos que solo produce la CI, por eso se descarga la imagen precompilada.

### Kubernetes con Helm

El chart está en `charts/mcp-stack` y despliega gateway, PostgreSQL, Redis y, opcionalmente, pgAdmin y Redis Commander. Incluye HPA, políticas de red, métricas Prometheus y trazas OpenTelemetry. Los valores por defecto aplican SSRF estricto; si se registran herramientas dentro del clúster hay que permitir sus CIDR con `mcpContextForge.config.SSRF_ALLOWED_NETWORKS`.

### Buenas prácticas de producción

- Fijar la versión de la imagen; no usar `latest`.
- PostgreSQL en lugar de SQLite y varias réplicas con Redis.
- Secretos en un gestor de secretos, nunca en el repositorio ni en la imagen.
- TLS delante del gateway y `SECURE_COOKIES=true`.
- Configurar `FORWARDED_ALLOW_IPS` con los proxies de confianza; si se lanza Uvicorn directamente, usar `--no-proxy-headers`.
- Cambiar las credenciales de administrador y de Basic Auth antes del primer arranque.
- Activar trazas OTLP y monitorizar `/health`.
- Seguir la guía de actualización y `MIGRATION.md` antes de cada cambio de versión.

## Integración con clientes

Cualquier cliente MCP que soporte Streamable HTTP o SSE puede apuntar al gateway. Ejemplo de entrada `mcp.json` para un servidor virtual:

```json
{
  "mcpServers": {
    "contextforge": {
      "url": "https://gateway.example.com/servers/<UUID_SERVIDOR>/mcp",
      "headers": {
        "Authorization": "Bearer <token>"
      }
    }
  }
}
```

La clave exacta del transporte y de las cabeceras depende del cliente; hay que consultar su documentación. Para clientes que solo hablan stdio, hay que revisar en la documentación oficial si existe un puente stdio para la versión instalada.

## Casos de uso

- **Catálogo único de herramientas** para todos los agentes de una organización.
- **Exponer APIs REST o gRPC existentes** como herramientas MCP sin escribir un servidor MCP.
- **Servidores virtuales por rol o proyecto**, con solo las herramientas permitidas.
- **Gobierno de acceso a herramientas** con RBAC, SSO y rate limiting.
- **Auditoría y trazabilidad** de las llamadas de los agentes con OpenTelemetry.
- **Federación entre regiones o entornos** con varios gateways.
- **Registro de agentes A2A** con autenticación y enrutado centralizados.
- **Puente de transportes**: servidores stdio accesibles de forma remota por SSE o Streamable HTTP.
- **Entornos sin internet**, gracias al modo airgapped de la Admin UI.

## Limitaciones

- **Lo operas tú**: base de datos, Redis, réplicas, backups, secretos y actualizaciones.
- **Versión en evolución**: las imágenes llevan etiquetas de candidata a versión (por ejemplo `1.0.0-RC-3` en la documentación de Podman). Hay que fijar versión y leer `MIGRATION.md`.
- **Sin soporte arm64 en producción** para la imagen de contenedor.
- **No es un gateway de modelos**: no enruta ni mide el consumo de tokens de las llamadas directas a un proveedor de LLM como lo hacen LiteLLM o Vercel AI Gateway. Las métricas de LLM se limitan a la instrumentación de trazas.
- **Superficie de ataque ampliada**: el gateway concentra credenciales de backends y es un objetivo. Un servidor MCP malicioso o comprometido puede devolver contenido que intente inyectar instrucciones al agente.
- **Latencia añadida** por el salto adicional.
- **Configuración extensa**: más de 300 variables, con valores de desarrollo distintos a los de producción.
- **Dependencia de plugins**: parte de la funcionalidad (transportes, integraciones) vive en plugins con su propio ciclo de vida.
- **Un solo punto de fallo** si no se despliega con varias réplicas.

## Comparación con otros gateways

| Criterio | ContextForge | [LiteLLM](litellm.md) | [Vercel AI Gateway](vercel-ai-gateway.md) |
|----------|--------------|------------------------|--------------------------------------------|
| Foco principal | Herramientas MCP, A2A y APIs | Modelos de IA | Modelos de IA |
| Despliegue | Autoalojado | Autoalojado | Gestionado |
| Licencia | Apache 2.0 | MIT y Enterprise | Propietario |
| Registro de servidores MCP | Sí, núcleo del producto | Sí, MCP Gateway | No documentado |
| REST/gRPC a MCP | Sí | No documentado | No |
| A2A | Sí | Sí | No documentado |
| Enrutado a proveedores de LLM | No es su foco | Sí, más de 100 proveedores | Sí, más de 400 modelos |
| Presupuestos y claves virtuales | No es su foco | Sí | Sí |
| Federación entre gateways | Sí | No documentado | No |
| Operación | Base de datos, Redis, HA | Postgres, Redis, HA | Ninguna |

Los dos enfoques se complementan: LiteLLM gobierna qué modelos se usan y cuánto cuestan, y ContextForge gobierna qué herramientas y agentes puede invocar el agente.

## Recomendaciones

1. Empieza con `uvx` o Docker Compose en local y pasa a Helm cuando vayas a producción.
2. Genera los secretos con `init_secrets` y guárdalos en un gestor de secretos.
3. Usa PostgreSQL y Redis en cuanto haya más de una réplica.
4. Crea servidores virtuales por rol o proyecto, con el mínimo de herramientas necesarias.
5. Activa SSO y RBAC antes de abrir el gateway a más usuarios.
6. Mantén `REQUIRE_JTI`, `REQUIRE_TOKEN_EXPIRATION` y `PUBLIC_REGISTRATION_ENABLED=false`.
7. Define `SSRF_ALLOWED_NETWORKS` con los rangos exactos; evita `SSRF_ALLOW_PRIVATE_NETWORKS=true` fuera de pruebas locales.
8. Trata el contenido devuelto por herramientas MCP como no confiable.
9. Activa trazas OTLP y revisa los logs de acceso y de errores.
10. Fija la versión de la imagen y prueba cada actualización con `MIGRATION.md`.
11. Restringe `UAID_ALLOWED_DOMAINS` a los gateways de confianza.
12. Combina con un gateway de modelos si necesitas presupuestos y fallback entre proveedores.

## Ver también

- [AI Gateway: concepto y comparativa](README.md)
- [LiteLLM](litellm.md)
- [Vercel AI Gateway](vercel-ai-gateway.md)
- [Plano](plano.md)
- [Model Context Protocol (MCP)](../MCP.md)
- [Agent Client Protocol](../protocolos/agent_client_protocol.md)
- [API Gateways](../../server/API_Gateways/api_gateways.md)

## Referencias

- Repositorio: <https://github.com/IBM/mcp-context-forge>
- README: <https://github.com/IBM/mcp-context-forge/blob/main/README.md>
- Uso de la API: <https://github.com/IBM/mcp-context-forge/blob/main/docs/docs/manage/api-usage.md>
- Despliegue en contenedor: <https://github.com/IBM/mcp-context-forge/blob/main/docs/docs/deployment/container.md>
- Helm: <https://github.com/IBM/mcp-context-forge/blob/main/charts/README.md>
- SSO: <https://github.com/IBM/mcp-context-forge/blob/main/docs/docs/manage/sso.md>
- Guía de desarrollo: <https://github.com/IBM/mcp-context-forge/blob/main/DEVELOPING.md>
- PyPI: <https://pypi.org/project/mcp-contextforge-gateway/>
- Especificación MCP: <https://modelcontextprotocol.io/>
