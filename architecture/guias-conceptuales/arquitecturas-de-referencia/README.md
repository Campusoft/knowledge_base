# Arquitecturas de referencia

Esta carpeta reúne arquitecturas de referencia: modelos de solución reutilizables, agnósticos a la tecnología, que describen qué componentes forman una solución completa para una clase de problema, qué responsabilidad tiene cada uno, cómo colaboran y qué decisiones deben tomarse al adaptarla.

Sigue el alcance de las [guías conceptuales](../README.md): debe ser independiente de lenguajes, frameworks, plataformas y productos, pero lo bastante concreta para que una persona pueda diseñar e implementar la solución.

## Qué es una arquitectura de referencia

Es un punto de partida probado y adaptable. Se compone de una **visión de la solución** (contexto, componentes y flujos), **principios y restricciones** que la hacen válida, **decisiones y variantes** que el equipo debe resolver y **criterios de verificación**. No es una solución lista para copiar: cada equipo la ajusta a sus requisitos, su escala y sus restricciones.

### Diferencias con otros documentos

| Documento | Qué describe | Diferencia con una arquitectura de referencia |
|---|---|---|
| [Estilo o patrón](../../estilos-y-patrones/README.md) | Una forma de organizar un sistema o resolver un problema recurrente (capas, CQRS, eventos). | Es más abstracto y aislado. Una arquitectura de referencia puede combinar varios estilos y patrones. |
| [Guía conceptual](../README.md) de mecanismo | Cómo implementar una pieza concreta (Saga, Outbox, bus de eventos). | Cubre un mecanismo. Una arquitectura de referencia cubre una solución completa y puede apoyarse en varias guías. |
| [Componente](../../componentes/README.md) | Ficha de un elemento reutilizable (gateway, caché, broker). | Describe una pieza. La arquitectura de referencia explica cómo se combinan varias. |
| [Plantilla de arquitectura de software](../../decisiones-y-documentacion/plantillas/arquitectura-software.md) | Cómo documentar la arquitectura de **una** solución concreta. | Es el formato para un proyecto. La arquitectura de referencia es el modelo del que un proyecto puede partir. |
| [ADR](../../decisiones-y-documentacion/plantillas/adr.md) | Una decisión tomada, con su contexto y consecuencias. | Registra decisiones de un proyecto. La arquitectura de referencia lista las decisiones que hay que tomar. |
| Documento de arquitectura de un sistema | La arquitectura real de un sistema existente. | Es específico. La arquitectura de referencia es genérica y reutilizable. |

## Criterios para incluir un documento

Un tema pertenece aquí cuando cumple estas condiciones:

1. Resuelve una **clase de problema** que se repite entre proyectos, y no un caso único.
2. Involucra **varios componentes** que colaboran, normalmente de más de una categoría de arquitectura (datos, comunicación, seguridad, operación).
3. Se puede expresar **sin depender de un producto**. Si solo tiene sentido con una tecnología concreta, va en el área de esa tecnología.
4. Permite **decisiones y variantes** reales, y no una única forma correcta.
5. Se puede **verificar**: es posible comprobar que una solución concreta respeta la arquitectura.

## Principios de redacción

- **Agnóstica a la tecnología.** Describir roles y responsabilidades (por ejemplo, "colector", "almacén", "puerta de entrada") y no productos. Los nombres de productos solo aparecen en la sección de implementaciones tecnológicas, como enlaces a material de otras áreas.
- **Estándares abiertos permitidos.** Se pueden citar especificaciones abiertas y neutrales (por ejemplo, protocolos o formatos estandarizados) cuando aportan precisión.
- **Concreta en lo importante.** Indicar qué hace cada componente, qué recibe, qué entrega y qué ocurre cuando falla. No basta con definir el concepto ni listar ventajas.
- **Decisiones explícitas.** Señalar las alternativas, los criterios para elegir y las consecuencias de cada una.
- **Calidad medible.** Vincular las decisiones con los atributos de calidad que protegen y con cómo se comprueban.
- **Sin duplicar.** Enlazar los estilos, patrones, guías y componentes ya documentados, en lugar de repetirlos.
- **Un solo nivel de abstracción por vista.** Separar contexto, componentes y flujos, en lugar de mezclarlos en un solo diagrama.

## Estructura obligatoria

Todas las arquitecturas de referencia usan estas secciones, en este orden. Las marcadas como *opcional* se pueden omitir cuando no aplican, indicando por qué.

| # | Sección | Contenido |
|---|---|---|
| 1 | **Propósito y alcance** | Problema que resuelve, a quién va dirigida, qué incluye y qué queda fuera. |
| 2 | **Cuándo usarla y cuándo evitarla** | Señales que la hacen adecuada, y casos en que añade costo o complejidad sin aportar valor. |
| 3 | **Contexto y supuestos** | Actores, sistemas externos, restricciones y supuestos de partida. |
| 4 | **Atributos de calidad y objetivos** | Atributos que prioriza (por ejemplo, disponibilidad, rendimiento, seguridad, costo), con objetivos medibles de ejemplo y compensaciones aceptadas. |
| 5 | **Principios de diseño** | Reglas que guían la solución y que no deben romperse al adaptarla. |
| 6 | **Vista general** | Diagrama de contexto y de componentes, con un párrafo que explique cómo leerlos. |
| 7 | **Componentes y responsabilidades** | Para cada componente: responsabilidad, entradas y salidas, estado que gestiona y qué no debe hacer. |
| 8 | **Contratos e información** | Datos, mensajes e interfaces que intercambian los componentes, con las reglas de identificación, versionado y compatibilidad. |
| 9 | **Flujos principales** | Flujos de ejecución paso a paso (camino normal y variantes), con un diagrama de secuencia cuando ayude. |
| 10 | **Fallos, límites y recuperación** | Escenarios de error, degradación controlada, reintentos, límites de capacidad y recuperación. |
| 11 | **Decisiones clave y alternativas** | Tabla con cada decisión, opciones, criterios para elegir y consecuencias. Indicar cuáles conviene registrar como ADR. |
| 12 | **Seguridad y privacidad** | Controles, límites de confianza, tratamiento de datos sensibles y acceso. Enlazar la categoría de [seguridad](../../seguridad/README.md). |
| 13 | **Operación y observabilidad** | Qué señales emite, cómo se despliega, se monitorea, se respalda y se actualiza. |
| 14 | **Variantes y escalamiento** | Adaptaciones por tamaño, criticidad, entorno o restricciones, y cómo evoluciona la solución al crecer. |
| 15 | **Antipatrones y riesgos** | Errores comunes, deuda previsible y riesgos que deben vigilarse. |
| 16 | **Orden de implementación** | Secuencia recomendada para construirla de forma incremental, con hitos verificables. |
| 17 | **Verificación** | Lista de comprobación y pruebas que demuestran que la solución respeta la arquitectura (por ejemplo, pruebas de fallo y de carga, y revisión de contratos). |
| 18 | **Implementaciones tecnológicas** (*opcional*) | Enlaces a guías por lenguaje, framework, plataforma o producto, si existen. Es el único lugar donde se nombran productos. |
| 19 | **Documentos relacionados** | Estilos, patrones, guías, componentes, ADR y plantillas relacionados. |
| 20 | **Glosario** (*opcional*) | Términos propios del tema. |
| 21 | **Referencias** | Fuentes utilizadas, con la fecha de consulta cuando sean externas. |

### Notas sobre las secciones

- **Cuándo usarla y cuándo evitarla (2)** es obligatoria: evita aplicar el modelo donde no corresponde.
- **Decisiones clave (11)** es el núcleo del documento. Cada decisión debe enunciar la pregunta, las opciones, los criterios y las consecuencias.
- **Verificación (17)** convierte la arquitectura en algo comprobable. Se redacta como criterios que alguien pueda revisar.
- **Implementaciones tecnológicas (18)** no debe incluir código, comandos ni configuración. Solo enlaces a las áreas tecnológicas del repositorio.

## Diagramas

- Usar Mermaid cuando sea posible, para que el diagrama se mantenga como texto.
- Incluir como mínimo un diagrama de **contexto o de componentes** y, cuando haya interacción relevante, un **diagrama de secuencia**.
- Los nombres de los elementos deben ser roles genéricos, no productos.
- Cada diagrama va acompañado de un texto que explique qué muestra y cómo leerlo.

## Plantilla para copiar

````markdown
# Arquitectura de referencia: [Nombre]

**Clase de problema:** [Una frase.]
**Estado:** [Borrador | En revisión | Vigente]
**Última revisión:** [AAAA-MM-DD]

## 1. Propósito y alcance
Problema que resuelve, destinatarios, qué incluye y qué queda fuera.

## 2. Cuándo usarla y cuándo evitarla
- Usarla cuando: ...
- Evitarla cuando: ...

## 3. Contexto y supuestos
Actores, sistemas externos, restricciones y supuestos.

## 4. Atributos de calidad y objetivos
| Atributo | Prioridad | Objetivo medible de ejemplo | Compensación aceptada |
|---|---|---|---|

## 5. Principios de diseño
1. ...

## 6. Vista general
```mermaid
flowchart LR
    A[Actor] --> B[Componente]
```
Cómo leer el diagrama.

## 7. Componentes y responsabilidades
| Componente | Responsabilidad | Entradas | Salidas | Estado que gestiona | No debe hacer |
|---|---|---|---|---|---|

## 8. Contratos e información
Datos, mensajes e interfaces; identificación, versionado y compatibilidad.

## 9. Flujos principales
### Flujo: [nombre]
1. ...
```mermaid
sequenceDiagram
    participant A
    participant B
    A->>B: Solicitud
```

## 10. Fallos, límites y recuperación
| Escenario | Efecto | Respuesta esperada | Recuperación |
|---|---|---|---|

## 11. Decisiones clave y alternativas
| Decisión | Opciones | Criterios para elegir | Consecuencias | ¿ADR? |
|---|---|---|---|---|

## 12. Seguridad y privacidad
Controles, límites de confianza y datos sensibles.

## 13. Operación y observabilidad
Señales, despliegue, monitoreo, respaldo y actualización.

## 14. Variantes y escalamiento
| Variante | Cuándo aplica | Cambios respecto al modelo base |
|---|---|---|

## 15. Antipatrones y riesgos
- ...

## 16. Orden de implementación
1. [Paso] — hito verificable.

## 17. Verificación
- [ ] Criterio comprobable.

## 18. Implementaciones tecnológicas
- [Guía o documento de una tecnología](ruta.md)

## 19. Documentos relacionados
- ...

## 20. Glosario
- **Término:** definición.

## 21. Referencias
- Fuente (consulta: AAAA-MM-DD).
````

## Lista de revisión antes de publicar

- [ ] No nombra productos fuera de la sección de implementaciones tecnológicas.
- [ ] Define el problema, el alcance y cuándo no usarla.
- [ ] Cada componente tiene responsabilidad, entradas, salidas y límites.
- [ ] Incluye diagramas de contexto o componentes y, si aplica, de secuencia.
- [ ] Describe el camino normal y los fallos principales.
- [ ] Las decisiones clave tienen alternativas, criterios y consecuencias.
- [ ] Tiene orden de implementación y criterios de verificación comprobables.
- [ ] Enlaza estilos, patrones, guías y componentes existentes sin duplicarlos.
- [ ] Los enlaces relativos funcionan y las fuentes externas indican la fecha de consulta.
- [ ] Está registrada en el inventario de este README y en el de [guías conceptuales](../README.md).

## Nombres y organización

- Nombre de archivo en minúsculas y con guiones, que describa la clase de problema (por ejemplo, `observabilidad.md`).
- Si una arquitectura necesita más espacio, usar una subcarpeta con su propio README y documentos de apoyo.
- Cada arquitectura nueva se agrega a la lista de documentos de esta carpeta y al README de [guías conceptuales](../README.md).

## Documentos

- Aún no hay arquitecturas de referencia publicadas. La primera prevista es la de observabilidad.
