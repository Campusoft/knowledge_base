# ClickHouse

ClickHouse es una base de datos **columnar orientada a OLAP** (procesamiento analítico en línea), de código abierto, diseñada para ejecutar consultas SQL de agregación sobre volúmenes muy grandes de datos (miles de millones de filas) con latencias de milisegundos a pocos segundos. Fue creada en Yandex para Metrica y hoy se distribuye como proyecto open source (Apache 2.0) y como servicio gestionado (ClickHouse Cloud).

Para un motor analítico embebido y sin servidor, ver [DuckDB](../../data/duckdb.md).

## Características

- **Almacenamiento columnar:** cada columna se guarda por separado; una consulta lee solo las columnas que necesita.
- **Compresión alta:** al agrupar valores del mismo tipo, comprime con LZ4 (por defecto) o ZSTD, y admite códecs especializados (`Delta`, `DoubleDelta`, `Gorilla`, `T64`).
- **Ejecución vectorizada y paralela:** procesa bloques de datos con instrucciones SIMD y usa todos los núcleos disponibles.
- **SQL con extensiones:** dialecto SQL propio con funciones de agregación, de arrays, de fechas, `WITH FILL`, `ARRAY JOIN`, funciones de ventana y combinadores de agregación (`-If`, `-State`, `-Merge`).
- **Escalado horizontal:** soporta sharding y replicación entre nodos.
- **Inserciones por lotes rápidas:** diseñada para ingesta masiva de datos que no se modifican.
- **Integraciones:** motores y funciones de tabla para Kafka, S3, HDFS, PostgreSQL, MySQL, MongoDB, además de lectura de Parquet, CSV, JSON y ORC.
- **Interfaces:** cliente nativo (TCP, puerto 9000), HTTP (puerto 8123), drivers JDBC/ODBC y bibliotecas para Python, Go, Java y .NET.

## Conceptos

| Concepto | Descripción |
|---|---|
| **Motor de tabla (table engine)** | Define cómo y dónde se guardan los datos, la replicación y las consultas permitidas. Es la decisión de diseño más importante de una tabla. |
| **MergeTree** | Familia principal de motores. Los datos se escriben en *parts* inmutables que se fusionan en segundo plano. |
| **Part** | Directorio con los datos de un lote de inserción, ordenados por la clave de ordenamiento. |
| **Partition key (`PARTITION BY`)** | Divide la tabla en particiones lógicas, normalmente por mes o día. Sirve para gestionar datos (borrar, mover), no para acelerar consultas. |
| **Sorting key (`ORDER BY`)** | Define el orden físico de los datos y es la base del índice primario. |
| **Primary key** | Índice **disperso**: guarda una entrada por *granule* (8192 filas por defecto), no por fila. No garantiza unicidad. |
| **Granule** | Unidad mínima de lectura del índice. |
| **Data skipping index** | Índices secundarios (`minmax`, `set`, `bloom_filter`, `tokenbf_v1`) que permiten omitir granules. |
| **Projection** | Copia de los datos con otro orden o preagregada, mantenida dentro de la misma tabla. |
| **Materialized view** | Se dispara en cada inserción y escribe el resultado transformado en otra tabla. Es la base de las preagregaciones. |
| **Dictionary** | Estructura clave-valor en memoria para enriquecer consultas, con funciones como `dictGet`. |
| **Distributed table** | Tabla lógica que consulta y escribe sobre varios shards. |
| **Mutation** | `ALTER TABLE ... UPDATE/DELETE`. Reescribe parts completos, por lo que es costoso. |
| **TTL** | Regla de expiración o movimiento de datos entre discos según el tiempo. |
| **LowCardinality** | Tipo que aplica codificación por diccionario a columnas con pocos valores distintos. |

### Variantes de MergeTree

- `MergeTree`: motor base.
- `ReplacingMergeTree`: elimina duplicados con la misma clave de ordenamiento durante las fusiones (no de forma inmediata).
- `SummingMergeTree` y `AggregatingMergeTree`: preagregan durante las fusiones.
- `CollapsingMergeTree` y `VersionedCollapsingMergeTree`: modelan cambios mediante filas de cancelación.
- `ReplicatedMergeTree` (y variantes `Replicated*`): añaden replicación coordinada por ClickHouse Keeper o ZooKeeper.

## Arquitectura

```
Cliente (HTTP / nativo / JDBC)
        │
        ▼
 ┌──────────────┐
 │ Parser / Plan │  análisis SQL, optimización
 └──────┬───────┘
        ▼
 ┌──────────────┐
 │  Pipeline de  │  ejecución vectorizada en paralelo
 │  ejecución    │
 └──────┬───────┘
        ▼
 ┌──────────────┐
 │  Table engine │  MergeTree, Distributed, Kafka, S3...
 └──────┬───────┘
        ▼
 Disco local / almacenamiento de objetos (S3, GCS, Azure Blob)
```

### Almacenamiento

1. Cada `INSERT` crea un *part* inmutable, ordenado por la sorting key.
2. Un proceso en segundo plano fusiona parts pequeños en otros mayores (*merge*).
3. En cada part, cada columna se guarda en un archivo propio comprimido, junto con el índice primario disperso y los *marks* que enlazan granules con posiciones en disco.
4. Con tablas particionadas, los parts se agrupan por partición y no se fusionan entre particiones.

### Lectura de una consulta

1. Usa la partición y el índice primario para descartar parts y granules.
2. Aplica los índices de omisión de datos, si existen.
3. Lee solo las columnas necesarias, las descomprime y las procesa por bloques en paralelo.

### Clúster

- **Shard:** subconjunto de los datos. Se distribuye la escritura y la lectura entre shards.
- **Réplica:** copia de un shard para alta disponibilidad. La replicación es asíncrona y multi-maestro.
- **ClickHouse Keeper:** servicio de coordinación compatible con ZooKeeper, escrito en C++, que usa el protocolo Raft. Es el reemplazo recomendado de ZooKeeper.
- **Separación de cómputo y almacenamiento:** en ClickHouse Cloud y con discos S3, los datos residen en almacenamiento de objetos y los nodos se escalan de forma independiente.

## Casos de uso

- **Analítica de eventos y producto:** clics, sesiones y embudos (alternativa a servicios de analítica web; ver [Plausible](../../analytics/analytics.site.web.md)).
- **Observabilidad:** almacenamiento de logs, métricas y trazas (por ejemplo con OpenTelemetry, Grafana o SigNoz).
- **Series temporales e IoT:** telemetría de sensores con agregaciones por ventana de tiempo.
- **Publicidad y marketing digital:** atribución, segmentación y reportes en tiempo real.
- **Analítica financiera y de trading:** análisis de ticks y operaciones.
- **Dashboards en tiempo real:** backend para [Grafana](../../analytics/grafana.md), Superset, Metabase o similares con consultas interactivas sobre datos recientes.
- **Almacén de datos analítico:** complemento o alternativa a un data warehouse tradicional ([ver data warehouse](../../analytics/data_warehouse.md)) cuando se prioriza velocidad y costo.
- **Análisis de datos en lagos de datos:** lectura directa de Parquet o Iceberg en S3.

## Recomendaciones

### Diseño de tablas

- Elegir la `ORDER BY` según los filtros más frecuentes. Colocar primero las columnas de menor cardinalidad que se filtran siempre y después las de mayor cardinalidad.
- Usar particionado grueso (por mes, o por día solo con mucho volumen). Evitar cientos de particiones: provoca demasiados parts.
- Usar los tipos más pequeños posibles (`UInt8`, `Date`, `DateTime`) y `LowCardinality(String)` para columnas con pocos valores distintos.
- Evitar `Nullable` si no es necesario, porque añade una columna adicional.
- Aplicar `TTL` para el ciclo de vida de los datos.
- Desnormalizar: preferir tablas anchas a muchos `JOIN`.

### Ingesta

- Insertar en lotes grandes (decenas de miles a cientos de miles de filas por inserción). Un inserto por fila degrada el rendimiento por exceso de parts.
- Si el origen no puede agrupar, usar inserciones asíncronas (`async_insert=1`), el motor `Kafka` o un búfer intermedio.
- Preagregar con vistas materializadas y `AggregatingMergeTree` para dashboards recurrentes.

### Consultas

- Seleccionar solo las columnas necesarias; evitar `SELECT *`.
- Filtrar siempre por la clave de ordenamiento y por la partición.
- En `JOIN`, poner la tabla más pequeña a la derecha, o usar diccionarios.
- Usar `EXPLAIN` y las tablas `system.query_log` y `system.parts` para diagnosticar.
- Evitar `FINAL` en tablas grandes salvo que sea imprescindible.

### Operación

- Usar ClickHouse Keeper con un quórum de 3 nodos como mínimo en producción.
- Monitorear el número de parts por partición, la cola de fusiones y de replicación (`system.merges`, `system.replication_queue`).
- Tener un plan de copias de seguridad (`BACKUP`/`RESTORE`, o `clickhouse-backup`) y probar su restauración.
- Definir usuarios, roles, cuotas y límites de memoria por consulta (`max_memory_usage`).
- Empezar con una sola instancia con buenos discos; solo añadir shards cuando un nodo no alcance.

## Limitaciones

- **No es adecuado para OLTP:** no ofrece transacciones ACID multi-sentencia completas ni bloqueos por fila.
- **Actualizaciones y borrados costosos:** las mutaciones reescriben parts. Los *lightweight deletes* mejoran el borrado, pero siguen sin ser comparables a una base transaccional.
- **Sin unicidad:** la primary key no impide duplicados. Hay que deduplicar con `ReplacingMergeTree` (eventual) o en la ingesta.
- **Lecturas puntuales lentas:** buscar una fila por clave es menos eficiente que en PostgreSQL o en un almacén clave-valor, porque el índice es disperso.
- **`JOIN` limitados:** la tabla derecha suele cargarse en memoria. Los `JOIN` grandes entre tablas distribuidas son costosos.
- **Inserciones pequeñas y frecuentes:** generan muchos parts y pueden llevar al error `Too many parts`.
- **Consistencia eventual en réplicas:** la replicación es asíncrona; para lecturas consistentes hay que configurar `insert_quorum` o `select_sequential_consistency`.
- **Sharding manual:** reequilibrar datos entre shards al añadir nodos no es automático en el modelo autogestionado.
- **Curva operativa:** requiere conocer motores, claves y fusiones. Los errores de diseño de `ORDER BY` son difíciles de corregir sin recrear la tabla.
- **Consultas concurrentes:** soporta cientos de consultas por segundo, pero no está pensada para miles de consultas simultáneas de baja latencia como una base operacional.
- **Dialecto SQL propio:** no es totalmente compatible con ANSI SQL; algunas herramientas requieren adaptación.

## Comparación rápida

| Aspecto | ClickHouse | DuckDB | PostgreSQL | Elasticsearch |
|---|---|---|---|---|
| Despliegue | Servidor o clúster | Embebido en proceso | Servidor | Clúster |
| Carga principal | OLAP a gran escala | OLAP local / exploratorio | OLTP (y algo de OLAP) | Búsqueda de texto y logs |
| Escalado horizontal | Sí (shards y réplicas) | No | Limitado (extensiones) | Sí |
| Transacciones | Limitadas | Sí, ACID | Sí, ACID completas | No |
| Actualizaciones | Costosas | Soportadas | Eficientes | Reindexado de documentos |

## Instalación rápida con Docker

```bash
docker run -d --name clickhouse \
  -p 8123:8123 -p 9000:9000 \
  --ulimit nofile=262144:262144 \
  -v clickhouse_data:/var/lib/clickhouse \
  clickhouse/clickhouse-server
```

```bash
docker exec -it clickhouse clickhouse-client
```

Ejemplo básico:

```sql
CREATE TABLE eventos
(
    fecha      Date,
    usuario_id UInt64,
    evento     LowCardinality(String),
    valor      Float64
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(fecha)
ORDER BY (evento, fecha, usuario_id);

SELECT evento, count() AS total, avg(valor) AS promedio
FROM eventos
WHERE fecha >= today() - 30
GROUP BY evento
ORDER BY total DESC;
```

## Referencias

- Documentación oficial: https://clickhouse.com/docs
- Repositorio: https://github.com/ClickHouse/ClickHouse
- Guía de diseño de claves primarias: https://clickhouse.com/docs/guides/best-practices/sparse-primary-indexes
