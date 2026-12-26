# Bases de datos

Esta carpeta reúne apuntes y guías sobre motores de bases de datos, SQL, herramientas, modelado y temas relacionados.

## Estructura

### Documentos generales

- [Conceptos y recursos generales](data_base.md): convenciones de nombres, identificadores, tipos de bases de datos, teorema CAP, herramientas y ejemplos de bases de datos.
- [Diagramación](diagramas.md): diagramas entidad-relación y notaciones de modelado.

### Por tecnología

#### ClickHouse

- [ClickHouse](clickhouse/clickhouse.md): base de datos columnar OLAP, conceptos, arquitectura, casos de uso y limitaciones.

#### Elasticsearch

- [Elasticsearch](elasticsearch/elasticsearch.md): conceptos y uso de Elasticsearch.

#### MySQL y MariaDB

- [MySQL](mysql/mysql.md): notas y recursos sobre MySQL.
- [MariaDB](mysql/MariaDB.md): notas y recursos sobre MariaDB.

#### Oracle

- [Oracle](oracle/oracle.md): introducción y conceptos generales.
- [Instalación de Oracle XE](oracle/oracle.xe.install.md)
- [Oracle APEX](oracle/apex.md)
- [Analytic Function](oracle/analytic_function.md): funciones analíticas en SQL.
- [Analytic Views](oracle/analytic_views.md): vistas analíticas.
- [Associative Array](oracle/associative_array.md): colecciones asociativas en PL/SQL.
- [Carga masiva de datos](oracle/carga.masiva.datos.md)
- [Cursors](oracle/Cursors.md): cursores en PL/SQL.
- [Data Warehousing](oracle/data_warehousing.md)
- [Evaluar conocimiento](oracle/evaluar.conocimiento.md)
- [JSON](oracle/json.md): manejo de JSON.
- [MERGE](oracle/merge.md): inserción y actualización mediante `MERGE`.
- [Oracle Advanced Queuing](oracle/oracle_advanced_queuing.md): mensajería y colas.
- [Oracle SQL Developer](oracle/oracle_sql_developer.md): herramienta de desarrollo y administración.
- [Performance](oracle/performance.md): rendimiento y optimización.
- [PL/SQL](oracle/plsql.md): lenguaje procedural de Oracle.
- [Pool de conexiones](oracle/pool.md)
- [SQL*Plus](oracle/sqlplus.md): consola y utilidades de línea de comandos.
- [Secuencias](oracle/sequence.md)
- [Tipos de datos](oracle/tipos_datos.md)
- [Transacciones](oracle/transaction.md)
- [TOAD for Oracle](oracle/toad_for_oracle.md): herramienta de desarrollo y administración.
- [Vistas](oracle/views.md)

#### PostgreSQL

- [PostgreSQL](postgres/postgress.md): notas generales sobre PostgreSQL.
- [Búsqueda de texto](postgres/busqueda_texto.md)
- [Extensiones](postgres/extension.md)
- [Hosting](postgres/hosting.md)
- [NOTIFY](postgres/notify.md): notificaciones entre sesiones y aplicaciones.

#### SQL Server

- [SQL Server](sql_server/sql-server.md): conceptos generales.
- [Escalabilidad en SQL Server](sql_server/escalabilidad.md): escalado vertical, particionamiento, sharding, replicación y diferencias por versión de SQL Server 2016 a 2025.
- [Permisos de App Pool](sql_server/app_pool_permissions.md)
- [Change Data Capture](sql_server/change_data_capture.md): captura de cambios de datos.
- [Conexión](sql_server/connection.md)
- [JSON](sql_server/json.md): manejo de JSON.
- [Colas](sql_server/queue.md)
- [Herramientas](sql_server/tools.md)
- [Transact-SQL](sql_server/transact-sql.md): lenguaje y consultas de SQL Server.
- [Varios](sql_server/varios.md): notas y recursos diversos.

#### SQLite

- [SQLite](SQLite.md): notas sobre SQLite.

#### Bases de datos NoSQL

- [Conceptos generales de NoSQL](nosql/no_sql.md)
- [Cassandra](nosql/Cassandra.md)
- [Cosmos DB](nosql/cosmos_db.md)
- [MongoDB](nosql/mongodb.md)
- [NamiDB](nosql/namidb.md)
- [Redis](nosql/redis.md)

## Mantenimiento

Al agregar documentos, enlazarlos en la sección correspondiente de [README.md](README.md). Si se incorpora una tecnología nueva, crear una subsección para ella y actualizar el índice de navegación.
