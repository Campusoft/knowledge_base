# NamiDB

## Qué es

NamiDB es una base de datos de grafos nativa de la nube. Guarda nodos y aristas como archivos columnares en un bucket de almacenamiento de objetos (S3, R2, GCS, Azure Blob, MinIO). Ese bucket es la única fuente de verdad: no usa Raft, ZooKeeper ni un servicio de metadatos aparte. El motor está escrito en Rust y se consulta con Cypher/GQL.

- Sitio: <https://www.namidb.com/>
- Repositorio: <https://github.com/namidb/namidb>
- Documentación: <https://docs.namidb.com/>
- Paquete Python: <https://pypi.org/project/namidb/>
- Licencia: BSL (convierte a Apache 2.0 el 18 de mayo de 2029 o a los cuatro años de la primera distribución de cada versión). Hay licencia comercial para embeber o redistribuir fuera de lo que permite BSL, por ejemplo como servicio alojado.

## Capacidades

- Grafo de propiedades con Cypher: subconsultas `CALL { … }`, `EXISTS { … }`, `FOREACH`, caminos de longitud variable.
- Esquema opcional: restricciones (`CREATE CONSTRAINT`, unicidad y `NOT NULL`) e índices (`CREATE INDEX`).
- Búsqueda vectorial (similitud coseno, producto punto y euclidiana) con índice ANN.
- Búsqueda híbrida: BM25 más vectores, fusionados con Reciprocal Rank Fusion (`CALL search.hybrid`).
- Algoritmos de grafos con `CALL algo.*`: PageRank, componentes conexas, centralidad, triángulos, comunidades (Louvain), caminos más cortos, FastRP.
- Ingesta de bóvedas Obsidian/Markdown (enlaces, etiquetas, frontmatter) con `namidb load-vault`.
- Autenticación: tokens estáticos, OIDC/JWT, alcance por namespace y gancho de políticas externo (OPA).

## Formas de uso

| Modo | Descripción |
|---|---|
| Embebido | Biblioteca Python o Rust dentro del proceso. |
| Servidor | HTTP/REST o Bolt, con autenticación por token. |
| MCP | Servidor Model Context Protocol para que agentes de IA consulten el grafo. |
| CLI | Comando `namidb` (`parse`, `explain`, `run`, `load-vault`). |
| NamiDB Cloud | Versión gestionada: organización, bases de datos y API key. |

## Almacenamiento

La URI define toda la configuración.

| Esquema | Backend |
|---|---|
| `memory://<ns>` | En memoria, para pruebas. |
| `file:///ruta?ns=<ns>` | Sistema de archivos local. |
| `s3://<bucket>[/<prefijo>]?ns=<ns>` | AWS S3, Cloudflare R2, MinIO, Tigris. |
| `gs://<bucket>?ns=<ns>` | Google Cloud Storage. |
| `az://<cuenta>/<contenedor>?ns=<ns>` | Azure Blob Storage. |

Requisito del almacén: debe soportar escritura condicional `PUT-if-absent` (`If-None-Match: *`). Un servicio "compatible con S3" que la ignore no sirve, porque dos escritores podrían creer que confirmaron. En producción se recomienda una regla de ciclo de vida del bucket que aborte las cargas multipart incompletas.

## Instalación y ejemplo

```bash
pip install namidb
```

```python
import namidb

db = namidb.Client("memory://demo")  # cambiar por s3://… o file://… para persistir

db.cypher("CREATE (a:Person {name: 'Alice', age: 30})")
db.cypher("CREATE (b:Person {name: 'Bob', age: 25})")
db.cypher("""
  MATCH (a:Person {name: 'Alice'}), (b:Person {name: 'Bob'})
  CREATE (a)-[:KNOWS {since: 2020}]->(b)
""")

rows = db.cypher(
    "MATCH (p:Person) WHERE p.age >= $min RETURN p.name AS name",
    params={"min": 18},
).rows()
```

Los resultados se pueden convertir con `.to_pandas()`, `.to_polars()` o `.to_arrow()`.

Persistente en S3:

```python
db = namidb.Client("s3://mi-bucket/data?ns=prod&region=us-west-2")
```

## Consultas útiles

```cypher
-- Notas más relevantes por PageRank
CALL algo.pagerank() YIELD node_id, score
RETURN node_id, score ORDER BY score DESC LIMIT 10;
```

```bash
# Cargar una bóveda Obsidian con embeddings
namidb load-vault --store "file:///var/lib/namidb?ns=vault" --embed ./vault
```

## Cuándo considerarlo

- Grafos con búsqueda vectorial y de texto en un solo motor, sin sincronizar índices externos.
- Memoria o base de conocimiento para agentes de IA (RAG sobre grafo) vía MCP.
- Datos que ya viven en S3/R2 y donde interesa no operar un clúster de base de datos.

## Precauciones

- Proyecto joven y con licencia BSL: validar madurez, soporte y términos antes de usarlo en producción.
- La latencia depende del almacenamiento de objetos; no equivale a una base de datos en memoria como Redis.

## Relacionados

- [Conceptos generales de NoSQL](no_sql.md)
- [Redis](redis.md)
- [Catálogo de bases de datos](../catalogo-bases-de-datos.md)
- [RAG](../../inteligencia_artificial/RAG/)
