# DuckDB para analítica de datos

DuckDB es un sistema de gestión de bases de datos SQL **embebido** y orientado al análisis. Se ejecuta dentro del proceso de la aplicación o del entorno de trabajo (por ejemplo, Python, R o una herramienta de línea de comandos), en lugar de requerir un servidor de base de datos independiente. Está diseñado para consultas analíticas sobre conjuntos de datos, transformaciones y exploración de datos.

## Conceptos principales

- **En proceso (in-process):** la aplicación carga el motor directamente. Esto simplifica el despliegue y evita una conexión de red entre la aplicación y un servidor de base de datos.
- **OLAP:** está optimizado para consultas que leen y agregan muchos registros, como filtros, agrupaciones y cálculos analíticos. No es un sustituto directo de una base OLTP multiusuario para transacciones operacionales.
- **Ejecución vectorizada y columnar:** procesa bloques de valores en vectores y aprovecha el acceso por columnas para reducir trabajo en consultas analíticas.
- **Almacenamiento persistente o en memoria:** puede trabajar con una base de datos guardada en disco o crear una base temporal en memoria.
- **SQL y formatos abiertos:** además de tablas propias, permite consultar directamente archivos CSV, JSON y Parquet, así como conjuntos de archivos compatibles.

## Características para ingeniería y analítica de datos

- Consultar archivos de datos directamente, sin cargarlos primero a una base servidor.
- Leer únicamente las columnas necesarias de Parquet y aprovechar estadísticas del formato para omitir grupos de filas que no coinciden con los filtros.
- Combinar y transformar datos con SQL, y guardar resultados en tablas persistentes o exportarlos a formatos analíticos.
- Integrarse con lenguajes y herramientas de análisis, incluidos Python y R, con bajo costo de intercambio de datos dentro del mismo proceso.
- Ejecutar análisis local de forma portátil, desde un equipo de desarrollo, un notebook o una aplicación.

## Arquitectura, en breve

DuckDB integra el motor SQL con el proceso anfitrión. Una consulta pasa por el análisis y planificación SQL, la optimización y la ejecución. El motor usa un plan de ejecución vectorizado: operadores procesan lotes de valores en vez de atender cada fila de forma aislada. Para datos almacenados en columnas, como Parquet, puede leer las columnas requeridas y aplicar filtros durante la lectura cuando el formato y la consulta lo permiten.

La arquitectura embebida resulta práctica para análisis local y herramientas de datos. También implica que el ciclo de vida del motor está vinculado a la aplicación anfitriona; no ofrece por defecto la separación operativa de un servicio de base de datos centralizado.

## Casos de uso

- Exploración ad hoc de archivos CSV, JSON y Parquet con SQL.
- Preparación, limpieza y transformación de datos en flujos ETL/ELT por lotes.
- Análisis en notebooks y aplicaciones de ciencia de datos con Python o R.
- Validación o agregación de extractos de un data lake antes de cargarlos en un almacén de datos.
- Pruebas locales y prototipos analíticos que se benefician de una instalación sencilla.
- Consultas analíticas integradas en una aplicación que trabaja con datos locales.

## Recomendaciones de uso

1. **Úsalo para análisis y transformación**, no como servidor transaccional general para muchos clientes y escrituras concurrentes.
2. **Prefiere Parquet para datos analíticos repetidos o voluminosos.** Selecciona explícitamente las columnas requeridas y aplica filtros en SQL para reducir la lectura.
3. **Consulta archivos directamente** cuando el flujo sea sencillo o exploratorio; materializa tablas o resultados intermedios cuando debas reutilizarlos o controlar el proceso de transformación.
4. **Decide conscientemente entre memoria y disco.** Una base en memoria es útil para tareas temporales; usa almacenamiento persistente si necesitas conservar tablas entre sesiones.
5. **Controla el acceso concurrente y las escrituras.** Para varios procesos que deban escribir sobre el mismo conjunto de datos, revisa las opciones actuales de concurrencia y formatos de lakehouse, como DuckLake, antes de definir la arquitectura.
6. **Mide con tus propios datos.** El rendimiento depende del formato, la distribución de datos, el tamaño de los grupos, los filtros y los recursos disponibles.
7. **Documenta las dependencias y extensiones** usadas en el proceso para que el análisis sea reproducible en otros entornos.

## Cuándo considerar otra arquitectura

Evalúa una base de datos servidor o una plataforma de procesamiento distribuido cuando necesites un servicio centralizado para muchos usuarios, alta concurrencia de escrituras, control operativo compartido, disponibilidad continua o procesamiento distribuido a gran escala. DuckDB puede seguir siendo útil como motor local de exploración o transformación dentro de esa arquitectura.

## Referencias

- [Why DuckDB: características y diseño](https://duckdb.org/why_duckdb)
- [Documentación de DuckDB](https://duckdb.org/docs/)
- [Lectura y consulta de Parquet](https://duckdb.org/docs/stable/data/parquet/overview)
- [Manejo de concurrencia](https://duckdb.org/docs/stable/connect/concurrency)
- [DuckLake](https://ducklake.select/)
