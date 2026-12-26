# Herdr + Kiro CLI

> Documento revisado: 2026-12-24  
> Herramientas: [Herdr](https://herdr.dev/docs/) y [Kiro CLI](https://kiro.dev/docs/cli/)

## Objetivo

Usar Herdr para organizar y mantener sesiones de Kiro CLI en terminales persistentes, tanto en la máquina local como en un servidor remoto por SSH. Herdr aporta workspaces, tabs, panes y supervisión; Kiro CLI interpreta las instrucciones y trabaja sobre el repositorio.

```text
Cliente Herdr ──> servidor Herdr ──> workspace ──> pane ──> kiro-cli ──> modelo
                                      └── repositorio
```

Para la arquitectura y las opciones de Herdr, consulta [Herdr](../herdr.md). Para instalar Herdr en Ubuntu, consulta [Herdr en una VPS Ubuntu](../herdr-vps-ubuntu.md). Para el equivalente con otro agente, consulta [Herdr + OpenCode](herdr-opencode.md).

## Qué resuelve cada herramienta

| Herramienta | Función |
|---|---|
| **Herdr** | Mantiene terminales y procesos, organiza varios contextos y permite reconectarse al servidor. |
| **Kiro CLI** | Proporciona el agente de programación, la TUI, los modelos y las herramientas de edición. |
| **Git** | Aísla, registra y permite revisar los cambios del agente. |

Herdr no coordina la colaboración entre agentes. Para varios agentes sobre el mismo repositorio, usa worktrees o clones separados.

## Diferencia clave con OpenCode

Herdr no tiene un comando `herdr integration install kiro` en su documentación oficial. Kiro aparece en la [lista de agentes](https://herdr.dev/docs/agents/) con estas características:

| Aspecto | Kiro CLI |
|---|---|
| Detección del agente | Sí, Herdr reconoce el proceso. |
| Estado (`idle`, `working`, `blocked`) | Lo determina Herdr leyendo la pantalla. La página de agentes también lista Kiro entre los agentes que reportan su propio estado, así que el mecanismo exacto puede variar según la versión. |
| Integración a instalar | Ninguna. |
| Reanudar conversación tras reiniciar el servidor | Con el motor v3 (`kiro-cli --v3`), según un [miembro del equipo de Kiro CLI](https://github.com/herdrdev/herdr/discussions/2512). |

Con OpenCode, Herdr instala plugins que reportan el estado y la sesión. Con Kiro no hay nada que instalar: ejecuta `kiro-cli` dentro de un pane.

## Requisitos

- Herdr instalado en el equipo desde el que administrarás los workspaces.
- Kiro CLI instalado en el host donde se ejecutará el agente.
- Sesión iniciada en Kiro (`kiro-cli login`).
- El repositorio y sus herramientas de compilación o pruebas en ese host.
- Para un host remoto, acceso SSH configurado y probado desde Herdr.

## Preparar Kiro CLI

Instala Kiro CLI según su [guía de instalación](https://kiro.dev/docs/cli/) y verifica:

```bash
kiro-cli --version
kiro-cli login
```

Más información del agente en [Kiro](../../agentes-codigo/kiro.md).

En un host remoto sin navegador, completa el login con el método que ofrezca Kiro CLI para dispositivos sin interfaz gráfica. No guardes credenciales en el repositorio ni en prompts.

## Crear el workspace de trabajo

En Herdr, crea o selecciona un workspace para el repositorio y abre un pane en el host donde está clonado. Usa un nombre identificable, por ejemplo `api-auth` o `repo-backend`.

En el pane:

```bash
cd ~/tu-repo
git status --short
kiro-cli --v3
```

El flag `--v3` activa el motor que permite la reanudación automática tras reiniciar Herdr. Sin él, la conversación puede no recuperarse (ver la siguiente sección). Si tu versión de Kiro CLI ya usa v3 por defecto, puedes omitirlo.

Escribe las instrucciones en la TUI. Por ejemplo:

```text
Implementa el plan plans/001-login.md.
Respeta su alcance, ejecuta las pruebas indicadas y resume el diff.
No hagas commit ni integres cambios sin mi revisión.
```

Usa tabs o panes separados para contextos distintos, como implementación, revisión, pruebas y logs. Si varios agentes modifican el mismo proyecto, asigna un worktree y una rama a cada uno.

## Uso remoto por SSH

Configura y prueba primero el acceso SSH al host; después selecciona ese servidor al crear el workspace o pane. En el host remoto deben estar instalados Kiro CLI (con sesión iniciada), el repositorio y sus dependencias.

El proceso de Kiro CLI se ejecuta en el host remoto. Separar el cliente Herdr no cierra el servidor: al volver a conectarte, los panes y procesos pueden seguir activos.

Mantén SSH limitado a claves y usuarios autorizados, y no expongas servicios de Herdr directamente a Internet. Usa SSH o una VPN.

## Desconexión, reinicio y reanudación

- **Separar el cliente:** los procesos siguen vivos en el servidor Herdr; vuelve a conectarte y abre el workspace existente.
- **Cerrar un pane o detener el servidor:** termina el proceso de Kiro CLI y los comandos del terminal.
- **Reiniciar Herdr o el host con `kiro-cli --v3`:** las sesiones se recuperan automáticamente, según lo reportado en la [discusión #2512](https://github.com/herdrdev/herdr/discussions/2512).
- **Reiniciar con el motor 2.x:** el pane vuelve como una shell vacía. Reanuda a mano:

```bash
kiro-cli chat --resume              # última conversación del directorio actual
kiro-cli chat --resume-picker       # elegir de una lista
kiro-cli chat --resume-id <ID>      # conversación concreta
```

La restauración de la estructura del workspace y la reanudación de una conversación son mecanismos distintos. Verifica el pane antes de continuar trabajo importante.

Las sesiones del motor 3.0 no son compatibles con las de 2.x.

## Flujo recomendado con Git

```bash
git switch -c plan/001-login
git status --short
# Trabajar con Kiro CLI desde el pane de Herdr
git diff
npm test
git add -A
git commit -m "feat(auth): implementar login"
git push -u origin plan/001-login
```

Adapta la prueba y el mensaje de commit al proyecto. Revisa los cambios antes de integrarlos en la rama principal.

## Seguridad y operación

- Ejecuta Kiro CLI con un usuario sin privilegios de administrador.
- Revisa qué herramientas puede usar el agente sin aprobación y limita esa lista.
- Protege las credenciales de Kiro en cada host.
- Considera el historial de terminal como información sensible: puede contener prompts, tokens o salida privada.
- No uses el estado `done` de Herdr como prueba de que las pruebas pasan. Revisa comandos, logs y diff.
- Herdr marca `blocked` solo si reconoce la pantalla de aprobación. Un prompt desconocido puede aparecer como `idle`, así que inspecciona el pane antes de enviar entrada automatizada.
- Usa ramas y worktrees para que los cambios simultáneos no se pisen.

## Solución de problemas

| Síntoma | Comprobación |
|---|---|
| Herdr no reconoce Kiro | Comprueba `kiro-cli --version` y que Kiro se ejecuta directamente en el pane, no dentro de tmux u otro envoltorio. Usa `herdr agent list` y `herdr agent explain <pane>`. |
| El estado del pane es incorrecto | Ejecuta `herdr agent explain <pane>`. Un prompt nuevo puede aparecer como `idle` hasta que se actualice el manifiesto (`herdr server update-agent-manifests`). |
| El pane vuelve como una shell | Estás usando el motor 2.x o una versión sin reanudación. Usa `kiro-cli --v3` o reanuda con `kiro-cli chat --resume`. |
| No aparece el autocompletado de Kiro en la shell del pane | Ver el problema de `Q_TERM` más abajo. |
| Kiro espera autenticación | Ejecuta `kiro-cli login` en el host correspondiente. |
| Los cambios de agentes se mezclan | Asigna worktrees o clones y ramas diferentes. |
| El pane remoto no inicia | Prueba SSH y verifica PATH, instalación de Kiro CLI y permisos en el host remoto. |
| Tu shell entra en tmux automáticamente | Excluye los panes de Herdr con `HERDR_ENV` (ver [Herdr](../herdr.md)). Si no, Herdr ve tmux y no el agente. |

### Autocompletado de Kiro dentro de Herdr (`Q_TERM`)

Si lanzas Herdr desde una shell que ya está envuelta por `kiro-cli-term`, los panes heredan `Q_TERM` y `kiro-cli-term` no envuelve su shell. El resultado es que no aparece el popup de autocompletado. Está descrito en el [issue #10377](https://github.com/kirodotdev/Kiro/issues/10377) (reportado con Kiro CLI 2.13.0 en macOS con zsh).

Solución temporal dentro del pane:

```bash
unset Q_TERM QTERM_SESSION_ID && exec zsh -l
```

Esto no afecta al funcionamiento del agente, solo al autocompletado de la shell.

## Checklist

- [ ] Herdr instalado y conectado al host correcto.
- [ ] Kiro CLI instalado y con sesión iniciada en el host de ejecución.
- [ ] Kiro CLI se inicia con `--v3` si necesitas reanudación automática.
- [ ] Workspace y pane apuntan al repositorio correcto.
- [ ] Rama y aislamiento definidos antes de ejecutar varios agentes.
- [ ] Sabes reanudar a mano con `kiro-cli chat --resume`.
- [ ] Diff, pruebas y logs revisados antes de integrar cambios.

## Ver también

- [Herdr](../herdr.md): conceptos, persistencia, SSH y limitaciones.
- [Herdr en una VPS Ubuntu](../herdr-vps-ubuntu.md): instalación y monitoreo desde tu equipo.
- [Herdr + OpenCode](herdr-opencode.md): la misma configuración con integración oficial.
- [Agentes IA remotos en VPS](README.md): arquitectura y decisiones de ejecución remota.
- [Kiro](../../agentes-codigo/kiro.md): capacidades y configuración del agente.
- [Kiro Crew](../kiro-crew.md): orquestación multiagente con Kiro.

## Referencias

- Agentes soportados por Herdr: <https://herdr.dev/docs/agents/>
- Integraciones de Herdr: <https://herdr.dev/docs/integrations/>
- Reanudación de sesión de Kiro CLI en Herdr: <https://github.com/herdrdev/herdr/discussions/2512>
- Problema de `Q_TERM` con Herdr: <https://github.com/kirodotdev/Kiro/issues/10377>
- Integración de Herdr en AWS CLI Agent Orchestrator: <https://github.com/awslabs/cli-agent-orchestrator/blob/main/docs/herdr.md>
- Kiro CLI: <https://kiro.dev/docs/cli/>
