# Observabilidad

La **observabilidad** es un **atributo de calidad** que describe qué tan bien puede entenderse el estado interno y el comportamiento de un sistema a partir de la información que produce mientras se ejecuta. Un sistema es observable cuando sus señales permiten investigar qué está fallando, a quién afecta, desde cuándo y qué componentes participan, incluso ante situaciones que no se anticiparon al diseñar alertas.

Como atributo de calidad, influye en la operación y el mantenimiento: facilita detectar, diagnosticar y resolver incidentes, y reduce el tiempo necesario para comprender el impacto de un cambio o una falla. Debe considerarse desde el diseño y expresarse en requisitos verificables, por ejemplo: poder seguir una solicitud entre servicios, medir la latencia de operaciones críticas y acceder a registros correlacionados para investigar errores.

La observabilidad no es solo instalar una herramienta ni recopilar grandes cantidades de datos. Requiere instrumentar el sistema, recopilar señales útiles, relacionarlas entre sí y dar a los equipos contexto para diagnosticar y actuar. Las herramientas y prácticas de observabilidad ayudan a alcanzar este atributo; por sí solas no garantizan que el sistema sea observable.

## Observabilidad y monitoreo

El monitoreo comprueba condiciones conocidas —por ejemplo, uso elevado de CPU o una tasa de errores por encima de un umbral— y alerta cuando se cumplen. La observabilidad también ayuda a investigar situaciones desconocidas, explorando los datos de ejecución para encontrar causas y relaciones. En producción se necesitan ambos: el monitoreo detecta síntomas conocidos y la observabilidad facilita el diagnóstico.

## Señales principales

- **Métricas:** mediciones numéricas agregadas a lo largo del tiempo, como latencia, solicitudes por segundo, errores y uso de recursos. Sirven para observar tendencias, definir umbrales y alertar.
- **Registros (logs):** eventos discretos con contexto sobre lo ocurrido. Los registros estructurados, con campos consistentes como nivel, servicio, hora e identificador de correlación, son más fáciles de consultar.
- **Trazas distribuidas:** muestran el recorrido de una solicitud a través de servicios y dependencias. Una traza contiene *spans* con duración, operación y contexto, y ayuda a localizar demoras o fallos en sistemas distribuidos.
- **Perfiles (profiling):** describen el uso de CPU, memoria u otros recursos por partes del programa. Complementan las otras señales al investigar problemas de rendimiento a nivel de código.

Las señales son más útiles cuando se pueden correlacionar. Por ejemplo, una alerta de latencia puede llevar a una traza y, desde ella, a los registros asociados a la misma solicitud.

## Conceptos relacionados

- **Instrumentación:** código o agentes que capturan y propagan la información de telemetría.
- **Contexto de correlación:** identificadores como `trace_id` y `span_id` que conectan eventos y operaciones entre componentes.
- **Telemetría:** datos emitidos por el sistema —métricas, registros, trazas y perfiles— para describir su ejecución.
- **SLO y error budget:** un objetivo de nivel de servicio define la confiabilidad que se busca desde la perspectiva del usuario; el presupuesto de error ayuda a equilibrar cambios y estabilidad.

## Modelo de referencia

Un sistema observable se puede describir como una cadena de capas. Cada capa tiene una responsabilidad y se puede resolver con distintos componentes, sin que las demás dependan de la elección. Este modelo es independiente de productos y sirve para ubicar componentes, comparar alternativas y detectar tramos sin cobertura.

```mermaid
flowchart LR
    G[1. Generación<br/>instrumentación] --> R[2. Recolección y<br/>procesamiento]
    R --> T[3. Transporte]
    T --> A[4. Almacenamiento]
    A --> C[5. Consulta y<br/>análisis]
    C --> V[6. Visualización]
    C --> L[6. Alertas y<br/>notificación]
    L --> P[7. Respuesta<br/>e incidentes]
    V --> P
    GOB[Transversal: gobierno, seguridad, costos y operación de la propia telemetría] -.-> G
    GOB -.-> R
    GOB -.-> A
    GOB -.-> C
```

El diagrama muestra el recorrido de la telemetría, desde que la genera el sistema hasta que un equipo actúa sobre ella. Las capas transversales (gobierno, seguridad, costos y operación) afectan a todas las etapas.

### Capas, responsabilidades y decisiones

| Capa | Responsabilidad | Decisiones de diseño | Criterios para elegir |
|---|---|---|---|
| **1. Generación** | Producir señales con contexto: métricas, registros, trazas y perfiles. Incluye bibliotecas, agentes y configuración dentro de las aplicaciones y la infraestructura. | Qué instrumentar (automática o manual); nombres y atributos; propagación de contexto; formato y nivel de detalle de los registros. | Cobertura de los recorridos críticos; esfuerzo de adopción; sobrecarga en CPU y memoria; uso de convenciones y estándares abiertos. |
| **2. Recolección y procesamiento** | Recibir la telemetría, y filtrarla, enriquecerla, agruparla, muestrearla y enmascarar datos sensibles antes de enviarla. | Dónde procesar (en la aplicación, en el nodo o en un punto central); qué descartar; tipo de muestreo; qué atributos añadir. | Capacidad de transformar sin cambiar las aplicaciones; aislamiento ante fallos del destino; soporte de varios formatos y destinos; consumo de recursos. |
| **3. Transporte** | Llevar la telemetría hasta el almacenamiento de forma fiable. | Protocolo y formato; almacenamiento temporal (búfer) en caso de corte; reintentos; compresión; cifrado. | Tolerancia a interrupciones; pérdida aceptable; latencia entre el evento y su disponibilidad; ancho de banda. |
| **4. Almacenamiento** | Guardar los datos de cada señal para consultarlos más tarde. | Un almacén por señal o uno compartido; retención por niveles (reciente, intermedia, archivada); agregación o reducción de resolución; replicación; separación por tenant. | Volumen y velocidad de ingesta; cardinalidad soportada; costo por unidad de dato; costo de las consultas; requisitos legales de retención; facilidad de respaldo. |
| **5. Consulta y análisis** | Permitir buscar, agregar, correlacionar y explorar los datos. | Lenguaje o interfaz de consulta; límites de tiempo y de recursos por consulta; correlación entre señales; análisis automático (detección de anomalías). | Expresividad; rendimiento con datos recientes e históricos; capacidad de unir señales por identificadores de correlación; control del impacto de consultas costosas. |
| **6. Visualización y alertas** | Presentar el estado del sistema y avisar cuando se rompe un objetivo. | Estructura de tableros (por servicio, por flujo de negocio, por objetivo de servicio); reglas de alerta; enrutamiento y agrupación de notificaciones; silencios. | Facilidad para pasar de una vista general al detalle; alertas accionables y con baja tasa de falsos positivos; integración con los canales de notificación. |
| **7. Respuesta e incidentes** | Convertir la información en acciones: atender el incidente, mitigar, comunicar y aprender. | Guardias y escalamiento; guías de actuación (*runbooks*); revisiones posteriores; vínculo entre alertas, tableros y procedimientos. | Tiempo de reconocimiento y resolución; claridad de responsabilidades; aprendizaje registrado. |
| **Transversal** | Gobernar la telemetría como un producto de datos: seguridad, privacidad, costos, calidad y observabilidad de la propia cadena. | Quién accede a qué datos; política de retención; presupuesto por equipo o servicio; monitoreo de la cadena de telemetría. | Cumplimiento normativo; costo previsible; confianza en que los datos son completos. |

### Contratos entre capas

Las capas se comunican por contratos estables. Si estos se respetan, se puede cambiar un componente sin tocar los demás:

- **Formato y convenciones de la telemetría:** nombres, atributos y tipos de señal comunes, de preferencia basados en estándares abiertos.
- **Identificadores de correlación:** identificador de traza, de span y de solicitud, presentes en todas las señales de una misma operación.
- **Protocolo de transporte:** un formato de intercambio único entre generación, recolección y almacenamiento.
- **Metadatos de recurso:** servicio, versión, entorno y ubicación (región, nodo, instancia) en cada señal.

### Modelos de recolección

La capa de recolección admite varios modelos de despliegue. Se pueden combinar.

| Modelo | Descripción | Ventajas | Limitaciones | Cuándo considerarlo |
|---|---|---|---|---|
| **Directo** | La aplicación envía la telemetría al almacenamiento sin intermediarios. | Simple; pocos componentes. | Acopla la aplicación al destino; sin búfer ni procesamiento central; cada cambio exige redistribuir la aplicación. | Prototipos, sistemas pequeños. |
| **Agente por nodo** | Un proceso en cada servidor o nodo recibe la telemetría local y la reenvía. | Búfer cercano a la aplicación; enriquecimiento con datos del nodo; baja latencia. | Un componente más por nodo; configuración distribuida. | Plataformas con contenedores o muchos servidores. |
| **Acompañante (*sidecar*)** | Un recolector por aplicación, junto a ella. | Aislamiento por servicio; configuración propia por aplicación. | Mayor consumo de recursos; más piezas que operar. | Requisitos de aislamiento o de datos sensibles por servicio. |
| **Pasarela central (*gateway*)** | Un punto central recibe, procesa y distribuye la telemetría de muchos orígenes. | Control central de muestreo, filtrado y enrutamiento; un solo punto de salida hacia el almacenamiento. | Punto de concentración y posible cuello de botella; necesita escalarse y hacerse redundante. | Organizaciones con varios equipos y políticas comunes. |
| **Por niveles** | Agente local y pasarela central combinados. | Búfer local más políticas centrales. | Más complejidad operativa. | Entornos grandes o regulados. |

### Cómo usar el modelo

1. **Mapear** los componentes actuales en cada capa e identificar capas sin cobertura o con acoplamiento fuerte a un proveedor.
2. **Definir los contratos** entre capas antes de elegir componentes.
3. **Priorizar** los recorridos críticos y empezar por la generación y la correlación, que son las más costosas de corregir después.
4. **Elegir por capa**, comparando alternativas con los criterios de la tabla. No es necesario resolver todas las capas con el mismo proveedor.
5. **Verificar** que se puede pasar de una alerta a una traza, y de ella a los registros asociados, y que se puede reemplazar un componente sin reinstrumentar las aplicaciones.

Este modelo describe las capas y las decisiones de forma general. El diseño de una solución completa, con componentes, flujos, fallos, variantes y verificación, corresponde a una [arquitectura de referencia](../guias-conceptuales/arquitecturas-de-referencia/README.md).

## Modelo de madurez

Una forma simple de evaluar el estado de la observabilidad de un sistema u organización:

| Nivel | Descripción | Señales de que se está en este nivel |
|---|---|---|
| **1. Reactivo** | Se detectan los problemas cuando los usuarios los reportan. | Registros dispersos sin estructura; métricas básicas de infraestructura; alertas por umbral de recursos. |
| **2. Monitoreado** | Existen métricas y alertas de los servicios principales. | Tableros por equipo; alertas sin objetivos de servicio; diagnóstico manual entre sistemas. |
| **3. Observable** | Las señales están correlacionadas y se puede seguir una solicitud entre servicios. | Registros estructurados con identificador de correlación; trazas en los recorridos críticos; convenciones comunes. |
| **4. Orientado a objetivos** | Se gestiona con objetivos de servicio y alertas basadas en el impacto en el usuario. | Indicadores y objetivos definidos; presupuesto de error; alertas accionables con guías de actuación. |
| **5. Optimizado** | La telemetría se gobierna y mejora de forma continua. | Control de costos y cardinalidad; muestreo adaptado; análisis automático; revisiones posteriores que alimentan nuevas señales. |

El modelo ayuda a priorizar el siguiente paso. No es una meta en sí misma: no todos los sistemas necesitan el nivel más alto.

## Caso de uso: solicitud que atraviesa microservicios

Una compra tarda demasiado y el indicador de latencia activa una alerta. El equipo abre una traza y observa que la petición pasó por API Gateway, Pedidos, Inventario y Pagos. La traza muestra que Inventario demoró la mayor parte del tiempo; los registros con el mismo `trace_id` aportan el detalle de la operación. Las métricas permiten verificar si el problema afecta a todas las solicitudes o solo a una parte.

Con estas señales relacionadas, el equipo puede delimitar el componente afectado, comprobar el impacto y orientar la investigación sin depender de revisar cada servicio por separado.

## Recomendaciones

1. Instrumentar primero los recorridos críticos para el usuario y las dependencias que cruzan límites de servicio.
2. Propagar el contexto de trazas en llamadas síncronas y mensajes asíncronos, y usar identificadores de correlación en los registros.
3. Medir latencia, volumen, errores y saturación; definir alertas que correspondan a impacto observable para el usuario.
4. Usar nombres, atributos y formatos consistentes entre servicios para facilitar consultas y tableros comunes.
5. Limitar atributos de alta cardinalidad —por ejemplo, identificadores únicos como `user_id` en métricas— para controlar costos y evitar series excesivas.
6. Aplicar muestreo de trazas según el volumen y conservar suficiente información de errores y operaciones relevantes.
7. Establecer retención, acceso y controles para datos sensibles. No incluir contraseñas, tokens ni información personal innecesaria en telemetría.
8. Revisar periódicamente que las alertas sean accionables y que los datos retenidos ayuden a resolver incidentes reales.

## Limitaciones y riesgos

- La instrumentación incompleta o inconsistente deja tramos sin contexto y dificulta seguir una solicitud entre servicios.
- El muestreo puede descartar trazas útiles; capturar todo puede ser costoso en sistemas de alto volumen.
- Etiquetas de cardinalidad elevada aumentan el costo y pueden degradar el almacenamiento y las consultas de métricas.
- La telemetría añade consumo de CPU, memoria, red y almacenamiento, además de trabajo operativo.
- Los relojes desincronizados, la pérdida de contexto y las colas de exportación saturadas pueden producir datos confusos o incompletos.
- Los logs y atributos pueden exponer información confidencial si no se diseñan y protegen correctamente.
- Las herramientas muestran indicios, no determinan por sí solas la causa raíz ni sustituyen el conocimiento del sistema.

## OpenTelemetry

[OpenTelemetry](https://opentelemetry.io/) es un proyecto abierto que ofrece APIs, SDKs y convenciones para generar, recopilar y exportar telemetría. Puede ayudar a instrumentar aplicaciones con una base común e integrar distintos backends. No es en sí mismo un backend de observabilidad: normalmente se combina con uno o más sistemas para almacenar, consultar y visualizar los datos.

## Referencias internas

- [Microservicios](../estilos-y-patrones/microservicios/microservice.md)
- [Operación](../operacion/README.md)
- [Arquitecturas de referencia](../guias-conceptuales/arquitecturas-de-referencia/README.md)

