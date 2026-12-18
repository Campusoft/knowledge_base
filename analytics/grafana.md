# Grafana

Grafana es una plataforma de código abierto para **consultar, visualizar, alertar y explorar** métricas, logs y trazas, sin importar dónde estén almacenados. No guarda los datos de telemetría: se conecta a los orígenes de datos (*data sources*) y muestra su contenido en paneles y dashboards.

- Sitio y documentación: https://grafana.com/docs/grafana/latest/
- Licencia: AGPL-3.0 (Grafana OSS).
- Última versión estable consultada en GitHub: Grafana v13.4.0. Revisar las notas de versión antes de actualizar.
- Puerto por defecto: 3000.

Ver también: [Observabilidad (fundamentos)](../architecture/fundamentos/observabilidad.md), [Observabilidad (herramientas)](../Operation/Observabilidad.md) y [VictoriaMetrics](../Operation/victoriametrics.md).

## Ediciones

| Edición | Descripción |
|---|---|
| **Grafana OSS** | Versión de código abierto, autoalojada. |
| **Grafana Enterprise** | Edición comercial: añade data sources empresariales, autenticación avanzada, más controles de permisos, soporte 24x7 y capacitación. Requiere licencia (hay evaluación). |
| **Grafana Cloud** | Servicio gestionado por Grafana Labs, con Grafana, Loki, Tempo, Mimir, Pyroscope y otros servicios alojados. Incluye un plan gratuito con límites. |

## Características

- **Dashboards** con paneles de series de tiempo, tablas, mapas de calor, medidores, mapas geográficos, gráficos de logs y de trazas, entre otros.
- **Muchos data sources:** Prometheus, Loki, Tempo, Mimir, Graphite, InfluxDB, Elasticsearch/OpenSearch, PostgreSQL, MySQL, Microsoft SQL Server, ClickHouse, VictoriaMetrics, CloudWatch, Azure Monitor y Google Cloud Monitoring, entre otros. Se amplía con plugins.
- **Explore:** consultas ad hoc y navegación dinámica entre métricas, logs y trazas, con vista dividida para comparar rangos de tiempo y fuentes.
- **Alertas** (Grafana Alerting) basadas en el modelo de Prometheus, con reglas sobre varios data sources.
- **Variables de plantilla** para reutilizar un mismo dashboard con distintos entornos, servidores o clientes.
- **Anotaciones** para marcar eventos sobre los gráficos y correlacionar causas.
- **Transformaciones** para combinar, filtrar y calcular sobre los datos resultantes de varias consultas.
- **Biblioteca de dashboards y plugins** con cientos de elementos comunitarios.
- **Provisioning** de data sources, dashboards y alertas desde archivos o API, y soporte para Terraform.
- **Autenticación** con usuario local, LDAP, OAuth, SAML y proveedores de identidad externos.
- **Organizaciones, equipos, carpetas y roles** (Admin, Editor, Viewer) para controlar el acceso. Los permisos más finos (RBAC avanzado) corresponden a Enterprise o Cloud.
- **Playlists** y modo de pantalla completa para salas de monitoreo.
- **Extensible** con plugins de tres tipos: data source, panel y aplicación.

## Conceptos

| Concepto | Descripción |
|---|---|
| **Data source** | Conexión a un sistema que contiene datos. Grafana envía las consultas al origen y no copia los datos. |
| **Query** | Consulta escrita en el lenguaje del origen (PromQL, LogQL, TraceQL, SQL, entre otros). |
| **Panel / visualización** | Elemento que dibuja el resultado de una o varias consultas. |
| **Dashboard** | Conjunto de paneles, variables y ajustes de tiempo, definido como un documento JSON. |
| **Folder** | Carpeta para organizar dashboards y asignarles permisos. |
| **Variable** | Parámetro del dashboard (por ejemplo, entorno o servidor) que sustituye valores en las consultas. |
| **Annotation** | Marca de evento sobre un gráfico. |
| **Transformation** | Operación sobre los datos antes de mostrarlos (unir, filtrar, calcular). |
| **Organization** | Espacio de aislamiento dentro de una instancia, con sus propios data sources y dashboards. |
| **Team** | Grupo de usuarios al que se asignan permisos. |
| **Alert rule** | Consultas y condición que se evalúan periódicamente. Cada regla puede generar varias instancias de alerta, una por serie o dimensión. |
| **Contact point** | Destino de las notificaciones (correo, Slack, PagerDuty, webhook, entre otros). |
| **Notification policy** | Árbol de enrutamiento que dirige las alertas a contact points según etiquetas. |
| **Silence / mute timing** | Pausa de notificaciones, puntual (silence) o recurrente (mute timing), sin detener la evaluación. |
| **Provisioning** | Configuración automatizada de recursos mediante archivos o API. |
| **Plugin** | Extensión de data sources, paneles o aplicaciones. |

## Componentes y ecosistema

Grafana es solo la capa de visualización. Grafana Labs ofrece además un conjunto de proyectos de código abierto para almacenar cada señal, que suele agruparse como "LGTM" (Loki, Grafana, Tempo, Mimir).

| Señal | Componente | Función | Versión consultada |
|---|---|---|---|
| Visualización | **Grafana** | Dashboards, exploración y alertas | v13.4.0 |
| Logs | **Loki** | Almacén de logs que indexa solo las etiquetas; consulta con LogQL | v3.7.11 |
| Trazas | **Tempo** | Almacén de trazas distribuidas de alto volumen; consulta con TraceQL | v3.1.2 |
| Métricas | **Mimir** | Almacenamiento de largo plazo y escalable para Prometheus | 3.2.7 |
| Perfiles | **Pyroscope** | Perfilado continuo (uso de CPU y memoria por código) | v2.5.1 |
| Recolección | **Alloy** | Distribución de OpenTelemetry Collector con pipelines nativos para Prometheus, OpenTelemetry, Loki y Pyroscope. Sustituye a Grafana Agent y a Promtail | v1.23.0 |
| Instrumentación | **Beyla** | Instrumentación automática con eBPF | v3.46.0 |
| Pruebas de carga | **k6** | Pruebas de rendimiento con resultados en Grafana | |
| Respuesta a incidentes | **Grafana IRM / OnCall** | Gestión de guardias e incidentes | |

> Estos componentes son opcionales. Grafana funciona con cualquier almacén compatible, por ejemplo Prometheus, [VictoriaMetrics](../Operation/victoriametrics.md) o [ClickHouse](../data_base/clickhouse/clickhouse.md). Las versiones de la tabla son las publicadas en GitHub en la fecha de consulta.

## Arquitectura

### Arquitectura interna

- **Backend** escrito en Go: API HTTP, autenticación, motor de alertas, proxy hacia los data sources y gestión de plugins.
- **Frontend** web de una sola página (TypeScript y React) que se sirve desde el mismo proceso.
- **Base de datos de configuración:** guarda usuarios, organizaciones, dashboards, data sources y estado de alertas. Por defecto usa SQLite embebido; para producción o alta disponibilidad se usa MySQL o PostgreSQL.
- **Plugins:** se cargan en el servidor (data sources de backend) o en el navegador (paneles y apps).
- Las consultas pasan por el servidor: el navegador pide datos a Grafana y este las reenvía al data source, lo que permite ocultar las credenciales del origen.

```
Navegador ──► Grafana (backend Go + frontend)
                │   ├─ Base de datos de configuración (SQLite / MySQL / PostgreSQL)
                │   ├─ Motor de alertas ──► contact points (correo, Slack, PagerDuty, webhook)
                │   └─ Plugins
                ▼
   Data sources: Prometheus / VictoriaMetrics / Mimir, Loki, Tempo, Pyroscope,
                 SQL (PostgreSQL, MySQL, ClickHouse), Elasticsearch, servicios en la nube
```

### Pila de observabilidad completa

```
Aplicaciones / infraestructura
        │ (OTLP, Prometheus, logs)
        ▼
      Alloy ──► Mimir (métricas) ─┐
        │  ──► Loki (logs)        ├──► Grafana ──► Usuarios y alertas
        │  ──► Tempo (trazas)     │
        └──► Pyroscope (perfiles) ┘
```

Cada almacén guarda los datos en disco local o en almacenamiento de objetos (S3, GCS, Azure Blob). La correlación entre señales se hace en Grafana: de una métrica a las trazas por *exemplars*, de una traza a los logs por `trace_id`, y de un log a la traza correspondiente.

### Alta disponibilidad

- Dos o más servidores Grafana activos detrás de un balanceador de carga (activo-activo).
- Base de datos compartida MySQL o PostgreSQL (SQLite no sirve para este modo), que también guarda las sesiones, por lo que no hace falta afinidad de sesión.
- Alertas: en modo de alta disponibilidad todos los servidores evalúan todas las reglas y las notificaciones se envían una sola vez. No hay reparto de carga de evaluación entre servidores.
- A partir de Grafana 13.4 se puede activar un bus de mensajes NATS embebido para que los servidores se avisen de los cambios en lugar de consultar la base de datos de forma periódica. Esto reduce la carga en clústeres grandes.
- Grafana Live funciona con limitaciones en modo de alta disponibilidad.
- En Enterprise, la licencia se emite para el nombre de host compartido del clúster.

## Casos de uso

- Monitoreo de infraestructura y de Kubernetes con Prometheus o VictoriaMetrics.
- Observabilidad de aplicaciones: métricas, logs y trazas correlacionados.
- Paneles de operaciones (NOC/SRE) y salas de monitoreo.
- Visualización de datos de negocio desde bases SQL.
- IoT y datos industriales, domótica, clima y control de procesos.
- Alertas centralizadas sobre varios orígenes de datos.
- Analítica operativa, como alternativa ligera a herramientas de BI ([Power BI](powerbi/powerbi.md), [Tableau](tableau/tableau.md)) cuando los datos son series de tiempo.

## Recomendaciones

- **Configuración como código:** definir data sources, dashboards y alertas con provisioning, Terraform o archivos en Git. Evitar cambios manuales en producción.
- **Base de datos:** usar PostgreSQL o MySQL en producción y respaldarla; SQLite solo en pruebas o instancias pequeñas.
- **Seguridad:**
  - Cambiar la contraseña inicial del administrador y deshabilitar el registro abierto.
  - Integrar un proveedor de identidad (OAuth, SAML o LDAP).
  - Servir por HTTPS detrás de un proxy inverso.
  - Dar a cada data source credenciales de solo lectura.
  - Guardar secretos en variables de entorno o un gestor de secretos, no en el repositorio.
- **Organización:** estructurar los dashboards por carpetas y equipos, con permisos por carpeta, y reutilizarlos con variables en lugar de duplicarlos.
- **Rendimiento:**
  - Limitar el rango de tiempo y la resolución de las consultas.
  - Evitar paneles con consultas de alta cardinalidad o sin filtros.
  - Usar reglas de grabación (*recording rules*) en el almacén para consultas costosas.
  - No colocar decenas de paneles pesados en un solo dashboard.
- **Alertas:** enrutar con notification policies por equipo o servicio, agrupar notificaciones para reducir ruido y usar silences para ventanas de mantenimiento. Alertar sobre síntomas (latencia, errores) más que sobre causas.
- **Plugins:** instalar solo plugins firmados o de confianza y actualizarlos con la misma disciplina que el servidor.
- **Monitoreo de Grafana:** vigilar sus métricas (`/metrics`), el uso de la base de datos y la latencia de las consultas.
- **Versiones:** probar las actualizaciones mayores en un entorno previo, porque cambian funciones y plugins.

## Limitaciones

- **No almacena datos de telemetría:** depende de los data sources. Si estos fallan o son lentos, los dashboards fallan o se vuelven lentos.
- **No recolecta datos:** necesita agentes (Alloy, Prometheus, OpenTelemetry Collector).
- **Alertas y alta disponibilidad:** todos los servidores evalúan todas las reglas, sin distribución de carga. Con muchísimas reglas, la evaluación puede saturar los data sources.
- **SQLite:** no soporta varios servidores; para alta disponibilidad se requiere MySQL o PostgreSQL.
- **Funciones Enterprise:** data sources empresariales (Splunk, ServiceNow, Datadog, Oracle, entre otros), RBAC avanzado, informes, autenticación avanzada y soporte requieren licencia.
- **Alta cardinalidad y consultas pesadas:** el rendimiento depende del origen; Grafana no corrige consultas costosas.
- **Dashboards como JSON:** el JSON de un dashboard puede ser muy extenso y difícil de revisar en control de versiones.
- **Cambios entre versiones:** hubo migraciones importantes (por ejemplo de alertas heredadas a Grafana Alerting y de Angular a React en plugins), y los plugins antiguos pueden dejar de funcionar.
- **Licencia AGPL-3.0:** obliga a publicar los cambios si se modifica y se ofrece como servicio. Conviene revisarla antes de redistribuir.
- **No sustituye a una herramienta de BI:** carece de modelado semántico, informes paginados y análisis de autoservicio sobre datos de negocio.

## Instalación rápida con Docker

```bash
docker run -d --name grafana -p 3000:3000 \
  -v grafana_data:/var/lib/grafana \
  grafana/grafana-oss
```

Acceder a http://localhost:3000. El usuario inicial es `admin` con contraseña `admin`, y Grafana pide cambiarla en el primer inicio.

## Referencias

- Documentación: https://grafana.com/docs/grafana/latest/
- Introducción: https://grafana.com/docs/grafana/latest/introduction/
- Alertas: https://grafana.com/docs/grafana/latest/alerting/fundamentals/
- Alta disponibilidad: https://grafana.com/docs/grafana/latest/setup-grafana/set-up-for-high-availability/
- Alloy: https://grafana.com/docs/alloy/latest/
- Loki: https://grafana.com/docs/loki/latest/
- Tempo: https://grafana.com/docs/tempo/latest/
- Mimir: https://grafana.com/docs/mimir/latest/
- Pyroscope: https://grafana.com/docs/pyroscope/latest/
- Sitio original anotado: http://grafana.org/
