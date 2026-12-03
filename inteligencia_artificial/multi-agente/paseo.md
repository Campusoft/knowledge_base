# Paseo

> Documento revisado: 2026-09-26  
> Producto documentado: Paseo, [paseo.sh](https://paseo.sh/)  
> Repositorio: [getpaseo/paseo](https://github.com/getpaseo/paseo) (Apache-2.0)

## Descripción

Paseo es un entorno de desarrollo agéntico open source para escritorio, móvil, web y CLI. Permite ejecutar y supervisar varios agentes de programación en paralelo, en una o varias máquinas, desde una misma interfaz. Cada agente puede trabajar en su propio *git worktree*.

Paseo no es un modelo de IA ni un proveedor de modelos. Ejecuta los agentes CLI que el usuario ya tiene instalados, con sus propias credenciales, y no modifica su comportamiento. Lo mantiene una sola persona, sin inversores ni empresa detrás, y se financia con patrocinios y con Paseo Hub.

## Cómo funciona

Paseo usa una arquitectura cliente-servidor:

- El **daemon** es un servidor local que gestiona los procesos de los agentes. Expone una API WebSocket y un servidor MCP.
- Los **clientes** (app de escritorio, app móvil nativa iOS/Android, web y CLI) se conectan al daemon.
- La app de escritorio incluye el daemon y lo arranca automáticamente. En un servidor o VM se instala solo el CLI y se ejecuta el daemon sin interfaz.
- Un mismo cliente puede conectarse a varios daemons (por ejemplo, un portátil y una VM remota).

## Características

- Ejecución de varios agentes en paralelo, cada uno con su worktree opcional.
- Orquestación entre agentes: un agente puede crear worktrees, lanzar otros agentes y comunicarse con ellos, incluso de distintos proveedores.
- Flujo de desarrollo en una ventana: agentes, editor, terminales, diffs, pull requests y navegador integrado, en paneles divididos.
- App móvil con paridad funcional con la de escritorio.
- Control por voz. Se procesa en local por defecto y se pueden configurar proveedores de voz de OpenAI como opción.
- Sin telemetría, sin seguimiento y sin login obligatorio.
- Plugins que se instalan una vez en el daemon y aparecen en todos los clientes.
- CLI y SDK de TypeScript para automatización.
- Skills para orquestar agentes desde una conversación.
- Paseo Hub para lanzar agentes desde eventos externos.

## Proveedores soportados

Implementaciones propias: Claude Code, Codex, OpenCode, Pi, OMP, Antigravity y Muse Code. GitHub Copilot, Cursor, Gemini CLI y muchos otros se soportan mediante ACP. La lista completa está en la documentación oficial de proveedores.

Paseo usa la integración oficial de cada proveedor. No extrae tokens ni llama directamente a las APIs de inferencia.

## Instalación

### Aplicación de escritorio (recomendado)

Descargar desde [paseo.sh/download](https://paseo.sh/download) o desde las releases de GitHub. Al abrir la app, el daemon arranca solo. Para conectar el móvil: Settings, el host, Pair Device.

### Servidor o VM

```bash
npm install -g @getpaseo/cli
paseo
```

Al iniciar, Paseo pregunta si se activa el relay cifrado extremo a extremo para emparejar dispositivos. Si se rechaza, se puede conectar por TCP directo, Tailscale u otra VPN.

### Docker

```bash
docker run -d --name paseo \
  -p 6767:6767 \
  -e PASEO_PASSWORD=change-me \
  -v "$PWD/paseo-home:/home/paseo" \
  -v "$PWD:/workspace" \
  ghcr.io/getpaseo/paseo:latest
```

La interfaz queda en `http://localhost:6767`. La imagen base no incluye los CLI de los agentes. Hay que extenderla con los que se usen y aportar credenciales por variables de entorno o por el volumen `/home/paseo`. Debe cambiarse `PASEO_PASSWORD`.

## Uso desde CLI

```bash
paseo run --provider claude/opus-4.6 "implement user authentication"
paseo run --provider codex/gpt-5.5 --worktree feature-x "implement feature X"

paseo ls                            # listar agentes en ejecución
paseo attach abc123                 # ver la salida en vivo
paseo send abc123 "also add tests"  # enviar una instrucción de seguimiento

# ejecutar en un daemon remoto; --cwd es una ruta en ese host
paseo run --host workstation.local:6767 --cwd /workspace "run the full test suite"
```

## SDK de TypeScript

El paquete `@getpaseo/client` permite crear integraciones, paneles y servicios de orquestación:

```typescript
import { createPaseoClient } from "@getpaseo/client";

const client = createPaseoClient({ url: "ws://127.0.0.1:6767/ws" });
await client.connect();

const agent = await client.agents.create({
  config: { provider: "codex/gpt-5.5" },
  cwd: "/Users/me/dev/storefront",
  prompt: "Review the current diff and name the riskiest change.",
});

const result = await agent.waitForFinish();
console.log(result.lastMessage);

await client.close();
```

## Skills

Se instalan con `npx skills add getpaseo/paseo` y se invocan desde cualquier conversación con un agente:

| Skill | Función |
|---|---|
| `/paseo-handoff` | Traspasa trabajo entre agentes (por ejemplo, planificar con Claude e implementar con Codex). |
| `/paseo-advisor` | Crea un agente asesor para una segunda opinión, sin delegarle el trabajo. |
| `/paseo-committee` | Reúne a dos agentes con enfoques distintos para analizar la causa raíz y producir un plan. |

## Plugins

Los plugins se ejecutan en el daemon y se ven igual en escritorio, web, iOS y Android. Pueden:

- Añadir elementos de interfaz: pantallas, paneles, comandos, temas, entre otros.
- Actuar sobre el ciclo de vida del agente: configuración, entorno, servidores MCP, permisos y seguimiento al terminar un turno.
- Añadir un agente de código como proveedor.

Instalación: `paseo plugin add owner/slug`, o desde Git o un directorio local.

## Acceso remoto y conectividad

Opciones para conectar desde fuera de la red local:

- Relay alojado con cifrado extremo a extremo. Paseo no puede leer el tráfico.
- Túnel propio (Tailscale, Cloudflare Tunnel u otro).
- Exposición directa del puerto del daemon (por defecto 6767). Requiere protegerlo.

El código no se envía a Paseo. Los agentes corren localmente y se comunican con las APIs de su proveedor como lo harían normalmente.

## Paseo Hub

Servicio, self-hosted o alojado, que lanza agentes en las máquinas del usuario a partir de eventos de GitHub, Linear, Slack, Discord, schedules o webhooks. Es una de las fuentes de financiación del proyecto.

## Arquitectura del repositorio

| Paquete | Contenido |
|---|---|
| `packages/server` | Daemon: orquestación de procesos, API WebSocket y servidor MCP. |
| `packages/app` | Cliente Expo (iOS, Android y web). |
| `packages/cli` | CLI `paseo`. |
| `packages/desktop` | Aplicación de escritorio en Electron. |
| `packages/relay` | Transporte y cifrado del relay. |
| `packages/website` | Sitio y documentación. |

Proyectos relacionados: `getpaseo/paseo-relay` (relay distribuido oficial, en Elixir) y la extensión `paseo-vscode`.

## Casos de uso

- Trabajar con agentes desde el móvil mientras el daemon corre en el equipo de escritorio o en una VPS.
- Ejecutar tareas en paralelo con worktrees aislados y revisar los diffs desde la misma interfaz.
- Combinar proveedores según la tarea, por ejemplo planificar con uno e implementar con otro.
- Disparar agentes desde issues, mensajes o webhooks con Paseo Hub.
- Construir automatizaciones propias con el SDK o con plugins.

## Limitaciones y riesgos

- Los plugins se ejecutan con acceso a la máquina del daemon y dentro de los clientes. Hay que instalar solo código de confianza.
- Exponer el puerto del daemon sin túnel ni relay deja el acceso a los agentes abierto en la red.
- Paseo depende de los CLI de los agentes y de sus suscripciones. El coste y los límites de uso son los de cada proveedor.
- El proyecto lo mantiene una sola persona, lo que implica riesgo de continuidad a largo plazo.
- Producto en evolución rápida. Contrastar comandos y nombres de modelos con la documentación vigente.
- Este documento se basó en la página principal y el README del repositorio. No se probó la instalación.

## Comparación con herramientas similares

| Aspecto | Paseo | [Orca](orca.md) | [Herdr](herdr.md) |
|---|---|---|---|
| Enfoque | Entorno agéntico multicliente con app móvil nativa | Entorno de escritorio con worktrees y revisión de diffs | Gestor de terminales con persistencia de procesos |
| Modelo | Daemon más clientes (escritorio, móvil, web, CLI) | Aplicación de escritorio, con SSH y servidores propios | Servidor y cliente de terminal, con SSH |
| Acceso móvil | App nativa y relay cifrado | No es su foco | No es su foco |
| Extensión | Plugins, SDK, skills y Hub | CLI, skills, MCP y automatizaciones | CLI, API de socket y plugins |

## Cuándo elegir Paseo

- Se quiere controlar agentes desde el móvil con la misma funcionalidad que en escritorio.
- Se necesita mezclar proveedores de agentes bajo una sola interfaz.
- Se quiere un daemon autoalojado en una VPS o en Docker con acceso remoto cifrado.
- Se necesita automatizar agentes con un SDK o disparadores externos.

Si el foco es la persistencia de procesos en terminal, resulta más adecuado [Herdr](herdr.md). Si el foco es comparar soluciones con worktrees y revisión de diffs, [Orca](orca.md).

## Fuentes

- [Sitio oficial de Paseo](https://paseo.sh/)
- [Repositorio getpaseo/paseo](https://github.com/getpaseo/paseo)
