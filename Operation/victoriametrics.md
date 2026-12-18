# VictoriaMetrics

VictoriaMetrics es una familia de bases de datos de código abierto (Apache 2.0) para observabilidad. Cada señal tiene su propia base de datos especializada:

| Señal | Producto | Lenguaje de consulta |
|---|---|---|
| Métricas | **VictoriaMetrics** | MetricsQL (compatible con PromQL) |
| Logs | **VictoriaLogs** | LogsQL |
| Trazas | **VictoriaTraces** | LogsQL, API de Jaeger, API de Tempo |

Los tres productos se agrupan bajo el nombre **VictoriaStack**. Están escritos en Go, se distribuyen como binarios o imágenes Docker sin dependencias externas y comparten el mismo modelo operativo.

- Documentación: https://docs.victoriametrics.com/
- Versiones estables consultadas en GitHub: VictoriaMetrics v1.158.0, VictoriaLogs v1.56.0, VictoriaTraces v0.13.0 y Operator v0.76.0. El proyecto evoluciona rápido: revisar el `CHANGELOG` antes de aplicar lo descrito aquí.

Ver también: [Observabilidad (fundamentos)](../architecture/fundamentos/observabilidad.md), [Observabilidad (herramientas)](Observabilidad.md) y [Grafana](../analytics/grafana.md).

> Las cifras de rendimiento ("30x menos RAM", "3.7x menos RAM") provienen de la documentación y los benchmarks del propio fabricante. Conviene validarlas con la carga propia.

## Mapa de productos y componentes

| Producto / componente | Función | Edición |
|---|---|---|
| **VictoriaMetrics** (single-node) | Base de datos de métricas en un solo proceso | Community |
| **VictoriaMetrics Cluster** | `vminsert`, `vmselect`, `vmstorage` | Community |
| **VictoriaLogs** (single-node y cluster) | Base de datos de logs; cluster con `vlinsert`, `vlselect`, `vlstorage` | Community |
| **VictoriaTraces** (single-node y cluster) | Base de datos de trazas; cluster con `vtinsert`, `vtselect`, `vtstorage` | Community |
| **vmagent** | Agente de recolección de métricas | Community |
| **vlagent** | Agente de recolección de logs | Community |
| **vtagent** | Agente de recolección de trazas | Community |
| **vmalert** | Reglas de alerta y de grabación sobre métricas, logs y trazas | Community |
| **vmauth** | Proxy de autenticación, enrutamiento y balanceo | Community (funciones extra en Enterprise) |
| **vmbackup / vmrestore** | Copias de seguridad y restauración de métricas | Community |
| **vmctl** | Migración de datos | Community |
| **VictoriaMetrics Operator** y **Helm charts** | Despliegue en Kubernetes | Community |
| **vmanomaly** | Detección de anomalías con aprendizaje automático | Enterprise |
| **VictoriaMetrics Cloud** | Servicio gestionado, basado en Enterprise | Comercial |

## Ediciones y licencias

VictoriaMetrics, VictoriaLogs y VictoriaTraces se publican en dos ediciones:

- **Community:** código abierto, uso libre.
- **Enterprise:** binarios e imágenes con sufijo `enterprise`. Se pueden usar para evaluación en entornos que no son de producción, o en producción con un contrato comercial.

Notas de operación de Enterprise:

- Desde la v1.156.0 los componentes Enterprise se ejecutan con el flag `-eula`, que acepta el acuerdo de uso. Antes se exigía una clave de licencia con `-license` o `-licenseFile`; esos flags quedaron obsoletos y se tratan como `-eula`.
- Las ramas de soporte a largo plazo (LTS) admiten `-eula` desde v1.136.23 y v1.148.9.
- Ambas ediciones comparten el mismo modelo de datos. Si se deja Enterprise, se puede volver a Community sin pérdida de datos, pero se pierden las funciones exclusivas.
- Hay builds compatibles con FIPS 140-3.

### Funciones exclusivas de Enterprise

**VictoriaMetrics:** versiones LTS, downsampling, retenciones múltiples, descubrimiento automático de nodos `vmstorage`, servicio de detección de anomalías, automatización de respaldos, estadísticas avanzadas por tenant y de ejecución de consultas, autenticación avanzada y límites de tasa, emisión automática de certificados TLS, mTLS (incluida la comunicación entre componentes del clúster y el enrutamiento por mTLS), integración con Kafka y Google PubSub, soporte multitenant en vmalert, lectura de reglas desde almacenamiento de objetos, filtrado por IP en vmauth y builds FIPS.

**VictoriaLogs:** versiones LTS, emisión automática de certificados TLS y mTLS (global y entre componentes del clúster).

---

## 1. VictoriaMetrics (métricas, single-node)

Base de datos de series temporales y sistema de monitoreo compatible con el ecosistema de Prometheus. Se ejecuta como un único binario pequeño.

### Características

- Binario único sin dependencias externas. La configuración se hace con flags de línea de comandos con valores por defecto razonables. Todos los datos se guardan en el directorio `-storageDataPath`.
- Almacenamiento de largo plazo para Prometheus y reemplazo directo de Prometheus en Grafana, porque expone la API de consulta de Prometheus. También soporta la API de Graphite.
- Ingesta por Prometheus `remote_write`, OpenTelemetry, InfluxDB line protocol, Graphite, OpenTSDB, DataDog, NewRelic, CSV y JSON.
- Lenguaje **MetricsQL**, que extiende PromQL con funciones y simplificaciones.
- Vista global: varios Prometheus u otras fuentes pueden escribir en la misma instancia y consultarse juntos.
- Interfaz web **vmui** con consultas, explorador de métricas, explorador de cardinalidad, consultas lentas y trazado de consultas.
- Rango de marcas de tiempo soportado entre 1970-01-02 y 2262-03-31, con precisión de milisegundos.
- Copias rápidas a partir de snapshots con `vmbackup` y `vmrestore`.
- Según el fabricante, usa hasta 7 veces menos RAM que Prometheus, Thanos o Cortex con millones de series.

### Conceptos

- **Serie temporal:** combinación única de nombre de métrica y etiquetas.
- **Cardinalidad:** número de series únicas. Es el principal factor de consumo de memoria y disco.
- **Churn rate:** ritmo al que aparecen series nuevas y desaparecen otras (por ejemplo, pods efímeros).
- **Retención:** `-retentionPeriod`. Los datos más antiguos se eliminan.
- **Deduplicación:** descarta muestras duplicadas, útil cuando varios agentes o instancias envían los mismos datos.
- **Cardinality limiter:** límites de series por hora y por día para proteger la instancia.
- **IndexDB:** índice que relaciona etiquetas con series.
- **Snapshot:** copia instantánea consistente de los datos.
- **Backfilling:** ingesta de datos con marcas de tiempo pasadas.

### Arquitectura

```
Exporters / aplicaciones ◄──scrape── vmagent ──remote_write──► VictoriaMetrics
Prometheus (opcional) ───────────remote_write───────────────►      │
                                       Grafana, vmalert, vmui ◄────┘  (API Prometheus / MetricsQL)
```

Los datos se organizan en particiones mensuales con partes inmutables que se fusionan en segundo plano. Escala en vertical: un nodo con más CPU, RAM y disco admite más carga.

### Casos de uso

- Almacenamiento de largo plazo para uno o varios Prometheus.
- Reemplazo de Prometheus cuando la cardinalidad o el costo son un problema.
- Monitoreo de infraestructura y Kubernetes.
- Telemetría IoT e industrial.
- Reemplazo de Graphite en Grafana.

### Recomendaciones

- Empezar con single-node. El clúster solo se justifica cuando un nodo grande no alcanza o se necesita multi-tenancy.
- Reservar espacio libre en disco para las fusiones (la documentación sugiere al menos 20 %).
- Fijar `-retentionPeriod` de forma explícita.
- Revisar periódicamente el explorador de cardinalidad en vmui y usar `-storage.maxHourlySeries` y `-storage.maxDailySeries`.
- Monitorear a VictoriaMetrics con sus propias métricas en `/metrics` y los dashboards y alertas oficiales.
- Respaldar con `vmbackup` y probar la restauración.

### Limitaciones

- Single-node no replica datos. La alta disponibilidad se logra enviando los mismos datos a dos instancias independientes o usando el clúster.
- No usa SQL ni es una base de datos de propósito general.
- Los datos son prácticamente inmutables. Se pueden borrar series, pero no está pensado para modificar muestras con frecuencia.
- No enruta notificaciones: para eso se usa Alertmanager.
- Downsampling y retenciones múltiples son funciones Enterprise.
- MetricsQL es compatible con PromQL, pero algunas consultas pueden dar resultados distintos.

---

## 2. VictoriaMetrics Cluster

Versión distribuida que separa ingesta, almacenamiento y consulta.

### Características

- Escalado horizontal independiente de cada componente.
- Replicación entre nodos de almacenamiento (`-replicationFactor`).
- Multi-tenancy mediante identificador de tenant en la URL.
- Mismos protocolos y mismo MetricsQL que single-node.

### Conceptos

- **vminsert:** recibe datos y los reparte entre los `vmstorage`. Sin estado.
- **vmstorage:** guarda datos e índice. Es el único componente con estado.
- **vmselect:** recibe consultas, las ejecuta en todos los `vmstorage` y combina resultados. Sin estado.
- **Tenant (`accountID:projectID`):** unidad lógica de aislamiento.
- **Replication factor:** número de copias de cada muestra.

### Arquitectura

```
vmagent / Prometheus ──► vminsert ──► vmstorage 1..M
                                          ▲
Grafana / vmalert ──► vmselect ───────────┘
```

Los componentes `insert` y `select` solo conocen a los `storage`. Los `storage` no se conocen entre sí. Esto permite topologías con subclústeres. No requiere cachés, colas ni bases de datos adicionales. Se recomienda `vmauth` o un balanceador delante de los componentes sin estado.

### Casos de uso

- Volúmenes que no caben en un nodo.
- Plataformas multi-equipo o multi-cliente con aislamiento por tenant.
- Alta disponibilidad con replicación.
- Monitoreo centralizado de varios clústeres de Kubernetes.

### Recomendaciones

- Usar el clúster solo cuando haga falta; añade complejidad.
- Usar `-replicationFactor=2` o más si se requiere tolerancia a fallos, y dimensionar el disco en consecuencia.
- Desplegar con Helm o con el Operator.
- Separar los roles de inserción y de consulta para que una consulta pesada no afecte la ingesta.

### Limitaciones

- Más servicios que operar y más recursos que un single-node equivalente.
- Cambiar el número de nodos `vmstorage` no reequilibra los datos ya guardados.
- La replicación multiplica el consumo de disco.
- Las consultas pasan por todos los `vmstorage`, por lo que un nodo lento afecta la latencia.
- La actualización automática de la lista de `vmstorage` en `vminsert` y `vmselect` es función Enterprise.

---

## 3. VictoriaLogs (logs)

Base de datos de logs de código abierto, sin configuración obligatoria. Existe en versión single-node y cluster.

### Características

- Según el fabricante, usa hasta 30 veces menos RAM y 15 veces menos disco que Elasticsearch y Grafana Loki. Se documentó el caso de un clúster Elasticsearch de 27 nodos sustituido por un único nodo.
- Ejecutable único, sin esquema ni diseño de índices. Los flags se ajustan solos a la CPU y RAM disponibles.
- Ingesta desde colectores populares: OpenTelemetry, Elasticsearch bulk, Loki JSON, syslog (con análisis automático de mensajes CEF), journald, DataDog, Fluent Bit, Vector, Grafana Alloy, Logstash, Filebeat y otros.
- Lenguaje **LogsQL**: búsqueda full-text, analítica, extracción y transformación de datos al consultar.
- Campos de alta cardinalidad como `trace_id`, `user_id` o IP sin problemas, y registros con cientos de campos (*wide events*).
- Interfaz web propia, plugin de Grafana y herramienta de línea de comandos interactiva.
- Multi-tenancy, ingesta fuera de orden (backfilling), *live tailing*, logs vecinos (antes y después de un registro) y alertas.
- Se puede combinar con herramientas Unix (`grep`, `jq`, `sort`) para análisis.
- Casos de RUM (monitoreo de usuarios reales) y SIEM.
- Escala linealmente con los recursos disponibles, desde una Raspberry Pi hasta servidores grandes, y horizontalmente hasta cientos de nodos en modo cluster.
- Expone sus métricas en `http://<host>:9428/metrics`.

### Conceptos

- **Log entry:** conjunto de pares campo-valor. Los campos especiales son `_time`, `_msg` y `_stream`.
- **Log stream:** logs de una misma fuente (por ejemplo aplicación, pod o contenedor), identificados por campos de flujo (`_stream`) y un `_stream_id`. Los datos de un mismo flujo se almacenan juntos, lo que mejora la compresión y la velocidad de consulta.
- **Alta cardinalidad:** campos con muchos valores únicos. Funcionan bien como campos normales, pero **nunca** deben formar parte del flujo. La métrica `vl_streams_created_total` ayuda a detectar el problema, y el flag `-logNewStreams` registra los flujos nuevos.
- **Retención:** por defecto 7 días (`-retentionPeriod`, de 1 día a 100 años). Los datos se guardan en particiones diarias que se eliminan al vencer. También hay retención por uso de disco: `-retention.maxDiskSpaceUsageBytes` o `-retention.maxDiskUsagePercent` (son excluyentes).
- **`-futureRetention`:** por defecto rechaza logs con fecha más de 2 días en el futuro.
- **LogsQL:** filtros de tiempo, de flujo, de palabra o frase, y *pipes* para transformar y agregar.
- **vlagent:** agente de recolección de logs (ver más abajo).

### Arquitectura

**Single-node:**

```
Aplicaciones ─► Fluent Bit / Vector / OTel Collector / vlagent ─► VictoriaLogs ◄─ Grafana / UI web / vlogscli / vmalert
```

**Cluster:** tres componentes que comparten el mismo ejecutable.

```
Colectores ─► vlinsert ─► vlstorage 1..M ◄─ vlselect ◄─ Grafana / UI
```

- `vlinsert` recibe logs por todos los protocolos y los reparte entre los `vlstorage` (`-storageNode`).
- `vlselect` ejecuta las consultas en paralelo en todos los `vlstorage` y combina resultados.
- `vlstorage` guarda los datos y ejecuta las consultas locales. Es un VictoriaLogs single-node normal.
- La comunicación entre componentes usa HTTP en el puerto `-httpListenAddr` (9428 por defecto), de modo que se pueden usar proxies inversos para autorización y cifrado.
- La ingesta sigue funcionando si algún `vlstorage` no está disponible temporalmente.
- Migrar de single-node a cluster es sencillo: se agrega el nodo a la lista `-storageNode`.

### vlagent

- Recolecta logs de todos los pods de Kubernetes con muy bajo consumo y los enriquece con metadatos (Helm chart `victoria-logs-collector`).
- Recibe logs por los mismos protocolos que VictoriaLogs (puerto 9429 por defecto).
- Replica a varios VictoriaLogs (varios `-remoteWrite.url`) y guarda un búfer en disco por destino (`-remoteWrite.tmpDataPath`) si hay cortes. Si el búfer alcanza `-remoteWrite.maxDiskUsagePerURL`, descarta los logs más antiguos.
- Se recomienda usarlo para replicación (HA), conexiones inestables o recolección en Kubernetes. Con una sola instancia y red estable, enviar directo a VictoriaLogs es más simple.

### Casos de uso

- Centralización de logs de aplicaciones y de Kubernetes.
- Reemplazo de Elasticsearch o Loki con menor consumo de recursos.
- Investigación de incidentes y auditoría.
- SIEM y análisis de seguridad.
- Alertas basadas en logs con vmalert.

### Recomendaciones

- Definir pocos campos de flujo, estables y de baja cardinalidad: aplicación, entorno, clúster, namespace. Nunca `user_id`, `trace_id` ni IP.
- Preferir logs estructurados en JSON.
- Si es posible, usar un único nodo más grande antes que un clúster: es más simple y rinde más con el mismo hardware.
- Usar `ext4` y aumentar el límite de archivos abiertos del sistema operativo. No hace falta ajustar el resto.
- Configurar la retención según el requisito legal y vigilar `vl_rows_dropped_total` (logs descartados por marca de tiempo fuera de retención) con una alerta en vmalert.
- Monitorear con los dashboards y reglas de alerta oficiales (`alerts-vlogs.yml`, `alerts-health.yml`).
- Actualizar con `SIGINT` para apagado ordenado. Saltar versiones es seguro, salvo que las notas de versión indiquen lo contrario.

### Limitaciones

- Producto joven frente a Elasticsearch y Loki: menos integraciones, paneles y comunidad.
- No es un motor de búsqueda con análisis avanzado como el ecosistema de Elastic.
- Las consultas amplias sin filtros de tiempo o de flujo son costosas.
- Un flujo mal definido (por alta cardinalidad) degrada rendimiento, memoria y disco.
- mTLS y emisión automática de certificados TLS son funciones Enterprise.
- Un cluster añade transferencia de datos por red, con menor rendimiento por hardware que single-node.

---

## 4. VictoriaTraces (trazas)

Base de datos de trazas distribuidas, construida sobre VictoriaLogs y con la misma filosofía de simplicidad. Sus versiones son `0.x` (v0.13.0 en la última consulta), lo que indica un producto en evolución.

### Características

- Según el fabricante, usa hasta 3.7 veces menos RAM y 2.6 veces menos CPU que Grafana Tempo.
- Sin dependencias de almacenamiento externas (ni almacenamiento de objetos ni bases como ClickHouse o Elasticsearch).
- Ingesta de spans por **OpenTelemetry (OTLP)**.
- Consulta mediante las APIs de **Jaeger** y **Tempo**, para usar la interfaz de Jaeger y Grafana. También acepta LogsQL.
- Indexa automáticamente todos los campos, con búsqueda full-text.
- Escala linealmente con los recursos y horizontalmente en modo cluster.
- Alertas con vmalert.
- Despliegue con binarios, Docker, Helm y Operator.

### Conceptos

- **Span y traza:** un span es una operación; una traza agrupa los spans de una solicitud.
- **Modelo de datos:** cada span se guarda como una entrada de log. `service.name` (atributo de recurso) y el nombre del span forman el flujo (`_stream`). Los demás datos son campos normales con prefijos `resource_attr:`, `scope_attr:` y `span_attr:`.
- **Campo `duration`:** no existe en OTLP; VictoriaTraces lo calcula al ingerir para acelerar las consultas.
- **`_time`:** por defecto es el `EndTimeUnixNano` del span.
- **Alta cardinalidad:** `trace_id`, `span_id` o IP funcionan bien como campos, pero no deben formar parte del flujo.
- **Retención:** por defecto 7 días (`-retentionPeriod`), con particiones diarias y retención opcional por uso de disco.
- **Puerto por defecto:** 10428 (métricas en `/metrics`).

### Arquitectura

**Single-node:**

```
Aplicación (SDK OTel) ─OTLP─► OTel Collector / vtagent ─► VictoriaTraces ◄─ Jaeger UI / Grafana (APIs Jaeger y Tempo)
```

**Cluster:** `vtinsert`, `vtselect` y `vtstorage`.

```
Spans OTLP ─► vtinsert ─► vtstorage 1..M ◄─ vtselect ◄─ Jaeger UI / Grafana
```

- `vtinsert` reparte los spans por identificador de traza entre los `vtstorage`, de modo que los spans de una misma traza quedan juntos.
- `vtselect` consulta a los `vtstorage` y agrega resultados.
- Cada `vtstorage` es un VictoriaTraces single-node completo.
- En producción se recomienda separar `vtinsert` de `vtselect`.

**Alta disponibilidad en single-node:** un colector (por ejemplo, OpenTelemetry Collector) que duplica los datos a dos o más instancias, con `vmauth` o un balanceador para leer de cualquiera.

**Respaldo:** los datos son particiones diarias con archivos inmutables. Se respaldan con `rsync` ejecutado dos veces (la segunda con la partición desconectada) o con snapshots consistentes del disco.

### Casos de uso

- Diagnóstico de latencia y errores en microservicios.
- Correlación de trazas con logs (VictoriaLogs) y métricas (VictoriaMetrics) mediante `trace_id`.
- Alternativa más ligera a Tempo o Jaeger con almacenamiento propio.
- Entornos instrumentados con OpenTelemetry.

### Recomendaciones

- Instrumentar con OpenTelemetry para no depender de un proveedor.
- Aplicar muestreo (sampling) en el Collector para controlar el volumen.
- No poner campos de alta cardinalidad en el flujo. Vigilar `vt_streams_created_total`.
- Empezar con single-node y pasar a cluster solo si hace falta.
- Probar la integración con la versión de Grafana y de Jaeger que se use.

### Limitaciones

- Producto joven con versionado `0.x`: revisar las notas de cada versión antes de actualizar y antes de adoptarlo en producción.
- Menos herramientas de análisis y menor ecosistema que Jaeger o Tempo.
- Acepta spans solo por OTLP. Otros formatos requieren pasar por un Collector.
- Los respaldos con `rsync` son manuales; no hay una herramienta equivalente a `vmbackup`.

---

## 5. vmagent (y vtagent)

Agente ligero para recolectar y reenviar datos.

- **vmagent** recolecta métricas.
- **vlagent** recolecta logs (ver la sección de VictoriaLogs).
- **vtagent** cumple el mismo papel para trazas.

### Características de vmagent

- Lee configuraciones `scrape_configs` de Prometheus, con descubrimiento de servicios (Kubernetes, Consul, EC2 y otros).
- Recibe datos por push en los mismos protocolos que VictoriaMetrics.
- Relabeling y filtrado de series antes de enviarlas.
- Cola persistente en disco: si el destino no responde, guarda los datos y los reenvía cuando se recupera.
- Envío a varios destinos con replicación.
- Agregación en streaming para reducir cardinalidad antes de guardar.
- Menor consumo de memoria que Prometheus como agente.

### Conceptos

- **Scrape:** consulta periódica de `/metrics`.
- **Relabeling:** reglas para modificar o descartar etiquetas y series.
- **Remote write:** protocolo de envío al almacenamiento.
- **Streaming aggregation:** cálculo de agregados (suma, promedio, cuantiles) en el agente.
- **Sharding del scrape:** reparto de objetivos entre varias réplicas.

### Arquitectura

```
Objetivos (/metrics) ◄─scrape─ vmagent ─► cola en disco ─► VictoriaMetrics u otro destino remote_write
```

### Casos de uso

- Reemplazar a Prometheus cuando solo se necesita recolectar y reenviar.
- Recolectar en el borde o en clústeres remotos con enlaces poco fiables.
- Reducir cardinalidad antes de almacenar.
- Enviar los mismos datos a varios destinos.

### Recomendaciones

- Una instancia por entorno o clúster, con volumen dedicado para la cola.
- Descartar métricas innecesarias con `metric_relabel_configs`.
- Repartir el scrape entre réplicas cuando haya muchos objetivos.
- Monitorear el tamaño de la cola (`vmagent_remotewrite_pending_data_bytes`).

### Limitaciones

- No almacena datos para consulta ni evalúa reglas.
- Si la cola en disco se llena en una caída larga, descarta los datos más antiguos.
- Algunas configuraciones muy específicas de Prometheus pueden tener diferencias de soporte.

---

## 6. vmalert

Evalúa reglas de alerta y de grabación (*recording rules*) sobre VictoriaMetrics, VictoriaLogs y VictoriaTraces.

### Características

- Reglas en formato Prometheus (grupos, `alert`, `record`) para métricas con MetricsQL, y reglas con LogsQL para logs y trazas.
- Escribe los resultados de las reglas de grabación por `remote_write`.
- Envía las alertas a Alertmanager.
- Interfaz web con el estado de reglas y alertas, y *replay* sobre datos históricos.
- Soporte multitenant (Enterprise).

### Conceptos

- **Alerting rule:** expresión que genera una alerta si se cumple durante un periodo (`for`).
- **Recording rule:** consulta cuyo resultado se guarda como una serie nueva.
- **Rule group:** conjunto de reglas con el mismo intervalo.
- **Estados:** `pending`, `firing`, `inactive`.

### Arquitectura

```
Datasource (VM / VL / VT) ◄─consulta─ vmalert ─► Alertmanager ─► Email / Slack / PagerDuty
                          ◄─remote_write (recording rules)─┘
```

### Casos de uso

- Alertas de disponibilidad, latencia y errores.
- Precálculo de consultas pesadas para dashboards.
- Alertas basadas en patrones de logs.

### Recomendaciones

- Usar recording rules para consultas frecuentes y costosas.
- Versionar las reglas en Git y validarlas en CI.
- Usar réplicas y apoyarse en Alertmanager para la deduplicación.

### Limitaciones

- Depende de Alertmanager para notificar.
- Si el almacenamiento no responde, no se evalúan las reglas.
- Muchas reglas pesadas cargan al backend de consultas.

---

## 7. vmauth

Proxy HTTP de autenticación, autorización y balanceo para los componentes de VictoriaStack. En VictoriaStack actúa como punto de entrada único.

### Características

- Autenticación por usuario y contraseña o token, y enrutamiento por ruta, usuario o cabecera.
- Control de acceso por tenant.
- Balanceo con reintentos y exclusión de nodos con fallos.
- Límites de concurrencia por usuario.
- Recarga de configuración sin reinicio.
- Filtrado por IP (Enterprise).

### Conceptos

- **`url_map`:** reglas que asocian rutas con destinos.
- **`url_prefix`:** destino al que se reenvía la solicitud.
- **Balanceo `least_loaded`:** elige el backend con menos solicitudes activas.

### Arquitectura

```
Clientes ─► vmauth ─► vminsert / vmselect / vlinsert / vlselect / vtinsert / vtselect ...
```

### Casos de uso

- Exponer el stack a otros equipos con credenciales por tenant.
- Balancear lectura y escritura en clústeres.
- Restringir qué rutas puede usar cada usuario.

### Recomendaciones

- Terminar TLS en vmauth o en un proxy previo.
- Un usuario por cliente o tenant, con rutas limitadas.
- Guardar las credenciales como secretos, no en el repositorio.

### Limitaciones

- No es un sistema completo de identidades.
- Autenticación avanzada, límites de tasa más finos, mTLS y emisión automática de TLS son funciones Enterprise.

---

## 8. vmbackup, vmrestore y vmctl

### vmbackup y vmrestore

- `vmbackup` crea copias a partir de snapshots sin detener el servicio, con copias completas e incrementales hacia almacenamiento local, S3, GCS o Azure Blob.
- `vmrestore` restaura una copia en un nodo detenido.
- La programación y retención automáticas de copias (`vmbackupmanager`) son Enterprise.

Recomendaciones:

- Programar `vmbackup` con `cron` o un `CronJob`, usando copias incrementales hacia el mismo destino.
- Probar la restauración con regularidad.
- En un clúster, respaldar cada `vmstorage`.
- Versionar aparte la configuración (flags, reglas, relabeling, dashboards).

Limitaciones: la restauración requiere detener el destino, y los respaldos no incluyen la configuración.

### vmctl

- Migra datos desde Prometheus, Thanos, Cortex/Mimir, InfluxDB, OpenTSDB, Remote Read y otra instancia de VictoriaMetrics.
- Permite filtrar por tiempo y selectores, e importar en paralelo.

Recomendaciones: probar con un rango pequeño, limitar la concurrencia y validar con consultas comparativas.

Limitaciones: es una herramienta puntual, no sincroniza de forma continua. Cargar datos antiguos aumenta el uso de CPU y disco por las fusiones.

---

## 9. VictoriaMetrics Operator y Helm charts

El **Operator** gestiona los componentes en Kubernetes mediante recursos personalizados (CRD).

### Características

- Despliega y actualiza single-node, cluster, vmagent, vmalert, vmauth y Alertmanager. También soporta VictoriaLogs y VictoriaTraces.
- Es compatible con los CRD de Prometheus Operator (`ServiceMonitor`, `PodMonitor`, `PrometheusRule`, `Probe`) y los convierte a objetos nativos de VictoriaMetrics.
- Admite imágenes Enterprise: se indica la etiqueta `*-enterprise` y `extraArgs: eula: "true"`.
- Los Helm charts (por ejemplo, `victoria-metrics-k8s-stack`) incluyen componentes, reglas y dashboards.

### Conceptos

- **CRD principales:** `VMSingle`, `VMCluster`, `VMAgent`, `VMAlert`, `VMAlertmanager`, `VMAuth`, `VMServiceScrape`, `VMPodScrape` y `VMRule`. Los CRD de logs y trazas se detallan en la documentación del Operator.

### Arquitectura

```
kubectl apply (CRD) ─► Operator ─► Deployments / StatefulSets / Services / ConfigMaps
```

### Casos de uso

- Migrar desde `kube-prometheus-stack`.
- Gestionar el monitoreo con [GitOps](GitOps.md).

### Recomendaciones

- Instalar con Helm y declarar los recursos en Git.
- Fijar `requests` y `limits` en `vmstorage` y `vmagent`.

### Limitaciones

- Solo aplica a Kubernetes.
- La conversión de objetos de Prometheus no cubre todos los casos.
- Añade una capa de CRD que hay que mantener y actualizar.

---

## 10. vmanomaly (detección de anomalías)

Servicio **Enterprise** que aplica modelos de aprendizaje automático sobre series temporales y produce una **puntuación de anomalía** (`anomaly_score`) unificada.

### Características

- Reemplaza umbrales fijos por una puntuación sin tendencia ni estacionalidad. Un umbral estático como `anomaly_score > 1` se mantiene válido en el tiempo porque los modelos se reentrenan.
- Fuentes de datos: VictoriaMetrics, y métricas generadas por VictoriaLogs y VictoriaTraces. Funciona con las ediciones Community y Enterprise de los almacenamientos, pero el servicio mismo requiere Enterprise.
- Modelos univariados, multivariados y de grupos de pares (`peer-group`, desde v1.31.0), con modelos incluidos o personalizados.
- Salidas adicionales: estimación puntual (`yhat`) e intervalo de confianza (`yhat_lower`, `yhat_upper`).
- Interfaz de usuario, copilot y servidor MCP para elegir y configurar modelos.
- Instalación con Docker, Helm u Operator, con opciones de escalado y alta disponibilidad.

### Conceptos

- **Flujo:** configuración → Scheduler → Reader → Model → Writer.
- **Reader:** consulta la fuente. **Writer:** guarda las puntuaciones en VictoriaMetrics.
- **Anomaly score:** valor ≤ 1 es normal; > 1 es anómalo.
- **Presets:** conjuntos predefinidos de métricas con detección activada.

### Arquitectura

```
VictoriaMetrics / VictoriaLogs / VictoriaTraces ─► vmanomaly ─► anomaly_score en VictoriaMetrics ─► vmalert ─► Alertmanager
```

### Casos de uso

- Alertas dinámicas con estacionalidad o tendencia.
- Reducir el mantenimiento de reglas de alerta.
- Reducir el tiempo de resolución de incidentes (MTTR).

### Recomendaciones

- Entrenar y validar los modelos con datos históricos suficientes.
- Ejecutar las alertas por anomalía en paralelo con las tradicionales durante una etapa de prueba.
- Monitorear al propio servicio con los dashboards oficiales.

### Limitaciones

- Requiere contrato comercial Enterprise.
- Puede producir falsos positivos y necesita ajuste.
- El consumo de recursos crece con el número de series evaluadas.

---

## 11. VictoriaStack: uso conjunto

VictoriaStack integra los tres almacenamientos con el resto de componentes.

### Características

- Un modelo común: ejecutables únicos o clústeres de tres tipos de componentes (`insert`, `select`, `storage`), sin cachés, colas ni bases de datos adicionales.
- Cada señal tiene un almacenamiento separado y especializado, sin esquema ni diseño de índices.
- Ingesta nativa de OpenTelemetry para métricas, logs y trazas.
- Compatibilidad con el ecosistema de Prometheus: exporters, dashboards de Grafana, reglas de alerta y de grabación.
- Visualización con Grafana, Perses y la interfaz integrada (vmui).
- Alertas unificadas con vmalert y Alertmanager.
- Servidores MCP para VictoriaMetrics, VictoriaLogs, VictoriaTraces y vmanomaly, y *skills* para agentes de IA.
- Pensado para discos de alta latencia y pocas IOPS (HDD y almacenamiento en red).
- Indicadores de escala que cita el fabricante: miles de millones de series activas, cientos de TB de logs al día y miles de millones de spans al día.

### Arquitectura

```
                      ┌─ vmagent ─► VictoriaMetrics ─┐
Telemetría ─► OTel ───┼─ vlagent ─► VictoriaLogs ────┼─► vmauth ─► Grafana / Perses / vmui
Collector / agentes   └─ vtagent ─► VictoriaTraces ──┘
                                     ▲
                      vmalert ───────┘ ─► Alertmanager
```

### Casos de uso

- Plataforma de observabilidad propia y de bajo costo como alternativa a servicios SaaS.
- Sustituir una combinación Prometheus + Loki + Tempo o Prometheus + Elasticsearch + Jaeger.
- Plataformas multi-tenant para varios equipos.

### Recomendaciones

- Empezar por métricas (VictoriaMetrics y vmagent), añadir logs y luego trazas.
- Usar OpenTelemetry Collector como capa de entrada común y propagar `trace_id` en los logs para correlacionar señales.
- Poner `vmauth` como punto de entrada y definir un tenant por equipo.
- Monitorear todos los componentes con VictoriaMetrics y sus alertas oficiales.

### Limitaciones

- Son tres bases de datos que hay que dimensionar, respaldar y actualizar por separado.
- La correlación entre señales se hace por identificadores y en Grafana; no es una experiencia unificada de fábrica.
- El ecosistema de logs y trazas es menos maduro que el de Elastic, Loki o Tempo.
- El soporte LTS, la detección de anomalías, mTLS, downsampling y retenciones múltiples requieren Enterprise.

---

## Comparación con otras soluciones

| Aspecto | VictoriaStack | Grafana LGTM (Loki, Tempo, Mimir) | Elastic Observability | Prometheus + Jaeger |
|---|---|---|---|---|
| Métricas | VictoriaMetrics | Mimir / Prometheus | Elasticsearch | Prometheus |
| Logs | VictoriaLogs | Loki | Elasticsearch | No incluido |
| Trazas | VictoriaTraces | Tempo | Elasticsearch / APM | Jaeger |
| Almacenamiento | Disco local, sin dependencias | Habitualmente almacenamiento de objetos | Índices de Elasticsearch | Disco o base externa |
| Complejidad operativa | Baja | Media a alta | Media a alta | Media |
| Madurez | Métricas alta; logs y trazas más recientes | Alta | Alta | Alta |

## Recomendaciones generales

- Empezar con single-node y añadir componentes solo con una necesidad concreta.
- Controlar la cardinalidad en el origen (relabeling en `vmagent`, campos de flujo en logs y trazas).
- Monitorear la propia plataforma y versionar configuración, reglas y respaldos.
- Antes de reemplazar Prometheus, Loki, Elasticsearch o Tempo, probar con volumen y consultas reales.
- Revisar con frecuencia el `CHANGELOG`, sobre todo en VictoriaTraces (`0.x`) y VictoriaLogs.
- Confirmar con el proveedor qué funciones requiere Enterprise antes de depender de ellas.

## Referencias

- Documentación general: https://docs.victoriametrics.com/
- VictoriaMetrics: https://docs.victoriametrics.com/victoriametrics/
- VictoriaLogs: https://docs.victoriametrics.com/victorialogs/
- VictoriaTraces: https://docs.victoriametrics.com/victoriatraces/
- VictoriaStack: https://docs.victoriametrics.com/victoriastack/
- Enterprise: https://docs.victoriametrics.com/victoriametrics/enterprise/
- Detección de anomalías: https://docs.victoriametrics.com/anomaly-detection/
- Operator: https://docs.victoriametrics.com/operator/
- Repositorios: https://github.com/VictoriaMetrics
