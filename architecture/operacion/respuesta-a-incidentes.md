# Respuesta a incidentes

Un **incidente** es un evento no planificado que interrumpe un servicio o reduce su calidad por debajo de lo aceptable. La **respuesta a incidentes** es el conjunto de procesos, roles, materiales y capacidades de diseño que permiten detectarlo, restablecer el servicio y aprender para que no se repita.

Este documento es independiente de productos. Se centra en lo que un arquitecto debe conocer: el ciclo de vida de un incidente, las prácticas organizativas, y las capacidades que el diseño del sistema debe ofrecer para que la respuesta sea rápida y segura. La detección se apoya en [Observabilidad](../fundamentos/observabilidad.md) y en [Salud y disponibilidad](salud-y-disponibilidad.md).

## Propósito y alcance

- Definir cómo se clasifica, atiende, comunica y revisa un incidente.
- Establecer qué debe tener un servicio para ser operable durante un incidente.
- Conectar las alertas con personas, guías de actuación y mejoras de diseño.

Los incidentes de seguridad usan un proceso propio, con requisitos de confidencialidad, evidencia y notificación, y se tratan en la categoría de [seguridad](../seguridad/README.md). Este documento los menciona solo como interfaz.

## Conceptos

| Concepto | Descripción |
|---|---|
| **Incidente** | Interrupción o degradación no planificada de un servicio. |
| **Evento, alerta, incidente** | Un evento es cualquier hecho registrado. Una alerta es un aviso accionable. Un incidente es un problema que requiere respuesta coordinada. |
| **Severidad** | Nivel de gravedad según el impacto en usuarios y negocio. Define la urgencia y quién se moviliza. |
| **Guardia (*on-call*)** | Persona o equipo disponible para atender alertas en un horario definido. |
| **Escalamiento** | Paso de un incidente a un nivel superior de decisión o conocimiento. |
| **Comandante del incidente** | Persona que coordina la respuesta y decide. No necesariamente es quien ejecuta los cambios. |
| **Runbook (guía de actuación)** | Procedimiento para diagnosticar o mitigar un problema conocido. |
| **Mitigación** | Acción que reduce el impacto sin resolver la causa (revertir un cambio, desviar tráfico, desactivar una función). |
| **Resolución** | Corrección de la causa que elimina el problema. |
| **Posmortem (revisión posterior)** | Análisis posterior al incidente, sin buscar culpables, que produce acciones de mejora. |
| **Causa raíz y factores contribuyentes** | Un incidente rara vez tiene una causa única; suele haber varios factores. |
| **Presupuesto de error** | Cantidad de indisponibilidad o error que el objetivo de servicio tolera. |
| **RTO y RPO** | Tiempo máximo de recuperación aceptable y pérdida máxima de datos aceptable. |

## Ciclo de vida del incidente

```mermaid
flowchart LR
    D[Detección] --> C[Clasificación<br/>y movilización]
    C --> M[Mitigación]
    M --> R[Resolución]
    R --> L[Cierre y<br/>revisión posterior]
    L -->|acciones de mejora| P[Diseño, señales,<br/>runbooks y alertas]
    P --> D
    C -.-> K[Comunicación continua]
    M -.-> K
    R -.-> K
```

| Fase | Objetivo | Actividades principales |
|---|---|---|
| **Detección** | Enterarse del problema lo antes posible. | Alertas, comprobaciones sintéticas, reportes de usuarios o de soporte. |
| **Clasificación y movilización** | Evaluar el impacto y reunir a las personas adecuadas. | Asignar severidad, abrir un canal de coordinación, designar roles. |
| **Mitigación** | Reducir el impacto cuanto antes. | Revertir, desviar tráfico, desactivar funciones, escalar capacidad. |
| **Resolución** | Eliminar la causa. | Diagnóstico, corrección, verificación de que el servicio volvió a la normalidad. |
| **Comunicación** | Mantener informados a interesados y usuarios. | Actualizaciones periódicas, página de estado, aviso de cierre. |
| **Cierre y revisión** | Aprender y mejorar. | Línea de tiempo, análisis, acciones con responsable y fecha. |

**Principio central:** mitigar antes de diagnosticar. Restaurar el servicio es la prioridad. Encontrar la causa puede esperar a que el impacto termine.

## Severidad

Definir niveles con criterios **objetivos** y vinculados con los objetivos de servicio. Ejemplo de escala:

| Nivel | Criterio de impacto (ejemplo) | Respuesta esperada (ejemplo) |
|---|---|---|
| **Crítico** | Servicio o función esencial caído para muchos usuarios, o pérdida o exposición de datos. | Movilización inmediata, comandante asignado, comunicación frecuente, dirección informada. |
| **Alto** | Degradación importante o parte de los usuarios afectados. | Respuesta inmediata de la guardia, comunicación periódica. |
| **Medio** | Funciones secundarias afectadas, con alternativa. | Atención en horario laboral o con prioridad alta. |
| **Bajo** | Problema menor sin impacto relevante. | Seguimiento normal en la lista de trabajo. |

Los criterios exactos, los tiempos y los canales se definen con negocio y operación. La severidad puede cambiar durante el incidente.

## Roles

| Rol | Responsabilidad |
|---|---|
| **Comandante del incidente** | Coordina, decide prioridades y evita trabajo duplicado. Delega. |
| **Responsable técnico (líder de diagnóstico)** | Dirige la investigación y propone mitigaciones. |
| **Ejecutores / especialistas** | Aplican cambios y comprueban resultados. |
| **Responsable de comunicación** | Informa a interesados y usuarios, y mantiene la línea de tiempo visible. |
| **Escriba / registro** | Anota decisiones, hallazgos y acciones con su hora. |
| **Representante de negocio** (si procede) | Decide compensaciones y comunica con clientes. |

En incidentes pequeños, una persona puede asumir varios roles. En los grandes, separarlos reduce la confusión. Lo importante es que **siempre haya un responsable de decidir** y otro de comunicar.

## Guardias y escalamiento

Decisiones de diseño de la guardia:

- **Cobertura:** horario laboral, 24x7 o "seguir al sol" entre zonas horarias.
- **Estructura:** guardia primaria y secundaria; escalamiento a especialistas y a gerencia.
- **Carga sostenible:** limitar el volumen de alertas y la frecuencia de llamadas nocturnas. Una guardia agotada responde peor.
- **Propiedad:** cada servicio tiene un equipo responsable y un contacto de guardia identificable en el catálogo de servicios.
- **Traspaso:** procedimiento claro entre turnos y para incidentes en curso.
- **Compensación y descanso:** política explícita.
- **Acceso:** la guardia debe tener los permisos necesarios sin depender de aprobaciones lentas, con auditoría de uso.

## Guías de actuación (*runbooks*)

Un runbook responde: **qué hacer cuando ocurre X**. Cada alerta accionable debería enlazarse a uno.

Contenido recomendado:

- **Síntoma o alerta** a la que responde.
- **Impacto probable** y severidad sugerida.
- **Comprobaciones iniciales:** qué señales revisar y en qué orden.
- **Mitigaciones conocidas,** con los pasos, los riesgos y cómo verificar que funcionaron.
- **Cuándo escalar** y a quién.
- **Información para el escalamiento.**
- **Responsable** del documento y fecha de última revisión.

Buenas prácticas:

- Redactarlo para alguien que no conoce el sistema y está bajo presión: pasos cortos y verificables.
- Automatizar los pasos repetibles; el runbook pasa a describir cuándo y por qué ejecutarlos.
- Revisarlo con el equipo y **probarlo** en ensayos.
- Actualizarlo después de cada incidente en que no fue suficiente.
- No convertirlo en un manual extenso que nadie lee.

### Plantilla de runbook

```markdown
# Runbook: [nombre del síntoma o alerta]

**Servicio:** [nombre]    **Responsable:** [equipo]    **Última revisión:** [fecha]

## Síntoma
Qué se observa y cómo se detecta.

## Impacto y severidad sugerida
A quién afecta y qué tan grave es.

## Comprobaciones iniciales
1. ...
2. ...

## Mitigaciones
| Acción | Cuándo usarla | Riesgos | Cómo verificar |
|---|---|---|---|

## Escalamiento
Cuándo y a quién; qué información entregar.

## Enlaces
Tableros, servicios relacionados y runbooks vinculados.
```

## Comunicación

- **Interna:** un canal único por incidente, con la línea de tiempo y las decisiones. Evitar hilos paralelos.
- **A interesados:** actualizaciones con frecuencia definida por severidad, incluso si "no hay novedades".
- **A usuarios:** mensaje claro sobre qué está afectado, qué se hace y cuándo habrá novedades. Sin tecnicismos ni especulación.
- **De cierre:** aviso de resolución y, si procede, resumen del impacto.
- Una plantilla acelera la redacción y evita omisiones.

## Revisión posterior (posmortem)

Su fin es **aprender**, no buscar culpables. Se centra en los sistemas, los procesos y las decisiones, no en las personas.

Cuándo realizarla: incidentes de severidad alta o crítica, los que consumen mucho presupuesto de error, los repetidos y los que revelan una brecha de detección o de respuesta.

Contenido recomendado:

- **Resumen** y severidad.
- **Impacto:** usuarios afectados, duración, efecto en el negocio.
- **Línea de tiempo** con horas de detección, movilización, mitigación y resolución.
- **Causas y factores contribuyentes.**
- **Qué funcionó y qué no** (detección, comunicación, herramientas, guías de actuación).
- **Acciones de mejora:** con responsable, fecha y prioridad, y seguimiento hasta su cierre.
- **Lecciones y cambios de diseño** a considerar.

### Plantilla de posmortem

```markdown
# Posmortem: [título del incidente]

**Fecha:** [fecha]    **Severidad:** [nivel]    **Duración:** [tiempo]    **Autores:** [nombres]

## Resumen
Qué ocurrió en pocas líneas.

## Impacto
Usuarios, servicios y negocio afectados.

## Línea de tiempo
| Hora | Evento |
|---|---|

## Causas y factores contribuyentes
- ...

## Qué funcionó
- ...

## Qué no funcionó
- ...

## Acciones de mejora
| Acción | Responsable | Fecha | Estado |
|---|---|---|---|

## Lecciones
- ...
```

## Qué debe ofrecer el diseño para facilitar la respuesta

La rapidez de la respuesta depende, en gran parte, de decisiones de arquitectura.

| Capacidad | Para qué sirve | Consideraciones |
|---|---|---|
| **Reversión rápida de cambios** | Mitigar los incidentes causados por un despliegue o una configuración. | Despliegues versionados; compatibilidad entre versiones y de datos. |
| **Interruptores de funciones (*feature flags*)** | Desactivar una función sin desplegar. | Gobierno de los interruptores; pruebas de ambos estados. |
| **Interruptor de emergencia (*kill switch*)** | Aislar un componente defectuoso o un integrador. | Definir qué se corta y con qué efecto. |
| **Desvío y limitación de tráfico** | Proteger recursos y mantener el núcleo. | Reglas definidas con anticipación. |
| **Degradación controlada y compartimentación** | Contener el fallo y mantener funciones críticas. | Ver [Salud y disponibilidad](salud-y-disponibilidad.md) y [Resiliencia](../fundamentos/resiliencia.md). |
| **Observabilidad correlacionada** | Reducir el tiempo de diagnóstico. | Señales con identificadores de correlación; tableros por flujo. |
| **Propiedad y catálogo de servicios** | Saber a quién llamar. | Mantener actualizado el contacto de guardia. |
| **Mapa de dependencias** | Estimar el impacto y el orden de recuperación. | Actualización continua. |
| **Respaldo y recuperación probados** | Cumplir los RTO y RPO. | Ensayos periódicos. |
| **Acceso de emergencia controlado** | Permitir intervenciones urgentes con auditoría. | Acceso temporal y registrado. |
| **Registro de cambios** | Correlacionar incidentes con cambios recientes. | Despliegues, configuraciones e infraestructura en una línea de tiempo común. |

Una buena práctica es incluir estas capacidades como **requisitos de operabilidad** en la definición de "terminado" de un servicio nuevo.

## Indicadores

| Indicador | Qué mide | Precauciones |
|---|---|---|
| **MTTD** (tiempo medio de detección) | Desde el inicio del problema hasta su detección. | Difícil de fijar el inicio real. |
| **MTTA** (tiempo medio de reconocimiento) | Desde la alerta hasta que alguien la atiende. | Depende de la política de guardia. |
| **MTTR** (tiempo medio de recuperación) | Desde la detección hasta la restauración del servicio. | Un promedio oculta casos extremos; conviene mirar la distribución. |
| **Frecuencia de incidentes** | Cuántos ocurren, por severidad y servicio. | Interpretar junto con los cambios y el tamaño del sistema. |
| **Detectados por alertas frente a reportados por usuarios** | Calidad de la detección. | Un porcentaje bajo de detección propia indica brechas de señales. |
| **Cumplimiento de acciones de posmortem** | Si el aprendizaje se traduce en cambios. | Medir plazo y cierre. |
| **Consumo del presupuesto de error** | Efecto de los incidentes en el objetivo de servicio. | Vincular con decisiones de prioridad. |

Los indicadores guían la mejora. No deben usarse para evaluar a las personas.

## Relación con otros procesos

- **Gestión de cambios y despliegues:** muchos incidentes provienen de cambios. Enlazar incidentes con cambios recientes y exigir reversión viable.
- **Continuidad y recuperación ante desastres:** un incidente grave puede activar el plan de recuperación.
- **Seguridad:** los incidentes de seguridad tienen un proceso paralelo; coordinar la comunicación y la preservación de evidencia.
- **Gestión de problemas:** el análisis de causas recurrentes y la eliminación de la raíz, a partir de los posmortems.
- **Objetivos de servicio:** definen qué es un incidente y cuánto riesgo se acepta; el presupuesto de error orienta la prioridad entre nuevas funciones y estabilidad.
- **Ensayos y pruebas de caos:** validan que los mecanismos y los runbooks funcionan antes de que se necesiten.

## Antipatrones

- **Alertas sin runbook ni responsable.**
- **Alertas ruidosas** que producen cansancio y se ignoran.
- **Runbooks obsoletos** o que nadie ha probado.
- **Todos diagnostican y nadie coordina ni comunica.**
- **Buscar culpables** en la revisión posterior.
- **Posmortems sin acciones,** o con acciones que no se siguen.
- **Diagnosticar antes de mitigar** mientras el impacto continúa.
- **Depender de una persona** que "lo sabe todo".
- **Ausencia de reversión** o de interruptores en el diseño.
- **No ensayar** hasta que ocurre un incidente real.
- **Comunicación tardía o contradictoria** con los usuarios.
- **Medir solo promedios** y usar los indicadores para castigar.

## Orden de implementación

1. Definir las severidades y su vinculación con los objetivos de servicio.
2. Identificar los servicios críticos y asignar un equipo responsable a cada uno.
3. Establecer la guardia, el escalamiento y los canales de coordinación.
4. Definir los roles y una plantilla de comunicación.
5. Vincular cada alerta accionable con un runbook, empezando por los servicios críticos.
6. Implementar las capacidades de mitigación en el diseño: reversión, interruptores y desvío de tráfico.
7. Adoptar la revisión posterior con su plantilla y un seguimiento de acciones.
8. Medir los indicadores y revisar la carga de la guardia.
9. Realizar ensayos periódicos y actualizar guías y diseño según los resultados.

## Verificación

- [ ] Existe una escala de severidad con criterios objetivos y vinculada a los objetivos de servicio.
- [ ] Cada servicio crítico tiene un equipo responsable y un contacto de guardia vigente.
- [ ] Las alertas accionables enlazan a un runbook con responsable y fecha de revisión.
- [ ] Los roles de un incidente están definidos y entrenados.
- [ ] Hay un canal y una plantilla de comunicación interna y externa.
- [ ] Cada servicio puede revertirse y tiene al menos un mecanismo de mitigación probado.
- [ ] Se realizan revisiones posteriores a los incidentes relevantes, con acciones seguidas hasta su cierre.
- [ ] Se miden detección, reconocimiento y recuperación, y se revisan sin fines punitivos.
- [ ] Se ensayan incidentes y recuperación al menos una vez al año o tras cambios importantes.
- [ ] La carga de la guardia es sostenible y se revisa.

## Documentos relacionados

- [Salud y disponibilidad](salud-y-disponibilidad.md)
- [Observabilidad](../fundamentos/observabilidad.md)
- [Resiliencia](../fundamentos/resiliencia.md)
- [Atributos de calidad](../fundamentos/atributos-de-calidad.md)
- [Seguridad](../seguridad/README.md)
- [ADR](../decisiones-y-documentacion/plantillas/adr.md)
- [Arquitecturas de referencia](../guias-conceptuales/arquitecturas-de-referencia/README.md)

## Referencias

- Prácticas de gestión de incidentes, guardias y revisiones sin culpables descritas en la literatura de ingeniería de confiabilidad de sitios (SRE) y de gestión de servicios de TI. Añadir las fuentes concretas con su fecha de consulta al incorporarlas.
