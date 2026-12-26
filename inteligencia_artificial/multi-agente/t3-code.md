# T3 Code

> Documento revisado: 2026-12-25  
> Producto documentado: T3 Code de T3 Tools, Inc. (equipo de Theo Browne), [t3.codes](https://t3.codes/)  
> Repositorio: [pingdotgg/t3code](https://github.com/pingdotgg/t3code) (MIT)

## Descripción

T3 Code es un plano de control (*control plane*) de código abierto para agentes de programación. Un servidor se ejecuta en la máquina del usuario, lanza los agentes ya instalados y ofrece una sola interfaz para supervisarlos desde un cliente de escritorio, el navegador o el móvil.

T3 Code no es un modelo de IA ni revende tokens. Maneja los agentes con la sesión y la suscripción que el usuario ya tiene. Para funcionar necesita al menos un agente instalado y autenticado, por ejemplo Claude Code (`claude auth login`) o Codex CLI (`codex login`).

## Agentes compatibles

Según el repositorio oficial: Claude Code, Codex, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, GitHub Copilot y cualquier agente compatible con ACP (Agent Client Protocol). Si un agente está configurado en el equipo, T3 Code puede controlarlo.

## Cómo funciona

1. El servidor local (comando `t3`) inicia los agentes y guarda los hilos de trabajo.
2. Los clientes (app de escritorio, web, iOS y Android) se conectan al mismo servidor y muestran los mismos hilos.
3. Cada hilo puede trabajar en su propio *git worktree*.
4. El usuario aprueba acciones, revisa el diff y, con un botón, hace commit, push y abre el pull request.

Para trabajar en remoto, el servidor se puede ejecutar en otra máquina y conectarse por red local, Tailscale o T3 Connect.

## Características

- Varios agentes en una misma interfaz; se puede cambiar de modelo a mitad de un hilo y delegar una tarea de un agente a otro.
- Hilos paralelos con worktree propio.
- Modos de permisos y aprobaciones de acciones.
- Visor de diffs, terminal y control de código fuente integrado (commit, push, pull request).
- Acceso desde escritorio (macOS, Windows, Linux), navegador y móvil (iOS y Android).
- Ejecución remota en cualquier máquina.
- Conexión de agentes externos mediante MCP.
- Políticas gestionadas para que TI bloquee ajustes en una organización.
- Código abierto bajo licencia MIT. La marca, el nombre y los logos no están cubiertos por la licencia: un fork público debe usar otra marca y declararse no oficial.

## Instalación

| Plataforma | Comando |
| --- | --- |
| macOS | `brew install --cask t3-code` |
| Windows | `winget install T3Tools.T3Code` o `scoop install extras/t3code` |
| Arch Linux | `yay -S t3code-bin` |
| Nix | `nix profile add github:NixOS/nixpkgs/nixos-unstable#t3code` |
| Debian, Ubuntu | paquete `.deb` desde Releases |
| Línea de comandos (Linux, macOS) | `curl -fsSL https://t3.codes/install.sh \| sh` |
| Línea de comandos (Windows) | `irm https://t3.codes/install.ps1 \| iex` |
| Prueba sin instalar | `npx t3@latest` |

Los scripts `install.sh` e `install.ps1` ejecutan código descargado de internet; conviene revisarlos antes de usarlos. Para Scoop hay que añadir antes el bucket con `scoop bucket add extras`.

## Casos de uso

- Supervisar varios agentes desde una sola ventana y aprobar el siguiente paso desde el móvil.
- Ejecutar agentes en un servidor remoto o en una VPS y controlarlos desde el portátil.
- Trabajar con varios agentes sin atarse a un proveedor, usando las suscripciones existentes.

## Limitaciones y riesgos

- Necesita agentes instalados y autenticados; por sí solo no hace nada.
- Los worktrees aíslan los cambios, pero no garantizan que el código generado sea correcto o seguro.
- Usar varios agentes en paralelo multiplica el consumo de tokens y los límites de la suscripción.
- Abrir acceso remoto (red local, Tailscale o T3 Connect) expone el control de agentes que ejecutan comandos; hay que proteger el acceso y empezar con permisos manuales.
- El proyecto limita la revisión de contribuciones: los cambios grandes requieren una discusión aprobada previamente.
- El producto cambia con rapidez; agentes compatibles y funciones deben verificarse en la documentación oficial.

## Comparación con otras herramientas

| Herramienta | Enfoque | Interfaz | Licencia |
| --- | --- | --- | --- |
| T3 Code | Plano de control de agentes con cliente de escritorio, web y móvil | Gráfica | MIT |
| [Orca](orca.md) | Entorno con worktree, terminal y navegador por tarea | Gráfica | Open source |
| [Paseo](paseo.md) | Entorno agéntico de escritorio, móvil, web y CLI | Gráfica y CLI | Apache-2.0 |
| [Herdr](herdr.md) | Gestor de espacios de trabajo de terminal con procesos persistentes | Terminal | Ver ficha |
| Conductor | Gestor de agentes en paralelo, solo macOS | Gráfica | Comercial |
| Emdash | Gestor de agentes en paralelo multiplataforma | Gráfica | Apache-2.0 |

Conductor y Emdash no tienen ficha propia en esta base de conocimiento; sus datos proceden de comparativas externas y deben verificarse. T3 Code se inspira, según sus autores, en la app de escritorio de Codex, Conductor, Claude Desktop y Cursor Glass.

## Cuándo elegir T3 Code

- Se quiere una app gráfica, gratuita y abierta para varios agentes, con acceso desde el móvil.
- Se usan varios agentes distintos (Claude Code, Codex, Kiro, OpenCode) y se prefiere una sola interfaz.

Herdr o tmux encajan mejor si el flujo es solo de terminal y se busca persistencia de procesos sin interfaz gráfica.

## Fuentes

- [Repositorio oficial pingdotgg/t3code](https://github.com/pingdotgg/t3code)
- [Better Stack: T3 Code](https://betterstack.com/community/guides/ai/t3-code/)
- [Flavio Copes: análisis de T3 Code](https://flaviocopes.com/t3-code/)
- [Nimbalyst: espacios de trabajo open source para agentes](https://nimbalyst.com/blog/open-source-agent-workspace-alternatives-2026/)
- [Vicoa: alternativas a Conductor](https://vicoa.ai/blog/conductor-alternatives)
