# Salud y disponibilidad

La **disponibilidad** es la proporción de tiempo en que un sistema cumple su función para los usuarios. La **salud** es la información que un componente expone sobre su capacidad de trabajar, y que otros componentes usan para decidir qué hacer: enviarle tráfico, reiniciarlo, desviarlo o avisar a una persona.

Este documento es independiente de productos. Describe los tipos de comprobación de salud, dónde se aplican, las decisiones de diseño y los errores frecuentes. La observabilidad en general se trata en [Observabilidad](../fundamentos/observabilidad.md), y los mecanismos de tolerancia a fallos, en [Resiliencia](../fundamentos/resiliencia.md).

## Propósito y alcance

- Definir qué significa "saludable" para un componente y cómo se comunica.
- Decidir quién consume esa información y qué acción automática dispara.
- Traducir un objetivo de disponibilidad en decisiones de diseño.

Queda fuera la configuración de productos concretos, y el detalle de la respuesta ante un incidente, que está en [Respuesta a incidentes](respuesta-a-incidentes.md).

## Conceptos

| Concepto | Descripción |
|---|---|
| **Health check** | Comprobación que devuelve el estado de un componente. |
| **Vivacidad (*liveness*)** | Indica si el proceso funciona o está bloqueado sin remedio. Si falla, la acción esperada es reiniciarlo. |
| **Disposición (*readiness*)** | Indica si el componente puede atender solicitudes ahora. Si falla, se deja de enviarle tráfico, pero no se reinicia. |
| **Arranque (*startup*)** | Indica que el componente terminó de iniciar. Evita que se le reinicie mientras arranca lentamente. |
| **Comprobación superficial** | Verifica solo que el proceso responde, sin consultar dependencias. |
| **Comprobación profunda** | Verifica el acceso a dependencias (base de datos, cola, servicios) y otras condiciones internas. |
| **Comprobación sintética** | Un cliente simulado recorre un flujo de negocio desde fuera, como lo haría un usuario. |
| **Latido (*heartbeat*)** | Señal periódica de un proceso que no atiende solicitudes (por lotes, consumidores). Su ausencia indica un problema. |
| **Degradación controlada** | Desactivar funciones secundarias para mantener el núcleo del servicio ante un fallo. |
| **Cierre ordenado (*graceful shutdown*)** | Dejar de aceptar tráfico, terminar el trabajo en curso y salir. |
| **Fallo en cascada** | Un fallo local que se propaga y deja fuera a componentes que dependían de él. |
| **Oscilación (*flapping*)** | Cambios rápidos y repetidos entre "saludable" y "no saludable". |

## Tipos de comprobación

| Tipo | Pregunta | Qué verifica | Consumidor | Acción |
|---|---|---|---|---|
| **Vivacidad** | ¿Sigue vivo el proceso? | Solo el proceso y sus recursos internos básicos (por ejemplo, que el ciclo principal avanza). **No** dependencias externas. | Orquestador, supervisor de procesos | Reiniciar |
| **Disposición** | ¿Puede atender tráfico ahora? | Inicialización completa, carga de configuración y cachés, y dependencias **críticas** accesibles. | Balanceador, gateway, descubrimiento de servicios | Incluir o quitar de la rotación |
| **Arranque** | ¿Terminó de iniciar? | Que la inicialización larga (migraciones, cargas) concluyó. | Orquestador | Esperar antes de aplicar vivacidad |
| **Profunda** | ¿Qué dependencias fallan? | Cada dependencia, con detalle. | Personas y herramientas de diagnóstico | Diagnóstico, no decisiones automáticas |
| **Sintética** | ¿Puede un usuario completar un flujo? | El recorrido de extremo a extremo desde fuera. | Monitoreo y alertas | Alertar |
| **Latido** | ¿El proceso periódico sigue ejecutándose? | Marca de tiempo de la última ejecución correcta. | Monitoreo | Alertar por ausencia de señal |

### Reglas de diseño para cada tipo

1. **La vivacidad nunca depende de servicios externos.** Si la base de datos cae y todos los servicios se reinician por ello, se pasa de una caída parcial a una total.
2. **La disposición refleja solo lo necesario para atender tráfico.** Un servicio que pierde una dependencia no crítica sigue disponible con funciones reducidas.
3. **Las comprobaciones profundas no se usan para decisiones automáticas de gran alcance.** Son para diagnóstico.
4. **Las comprobaciones sintéticas miden lo que ve el usuario,** y complementan las internas: un componente puede declararse sano y estar roto para el usuario.
5. **Los procesos sin tráfico entrante usan latido,** con alerta cuando no llega.

## Dónde se aplica

```mermaid
flowchart LR
    U[Usuarios] --> LB[Balanceador / puerta de entrada]
    LB --> S1[Instancia A]
    LB --> S2[Instancia B]
    ORQ[Orquestador / supervisor] -. vivacidad y arranque .-> S1
    ORQ -. vivacidad y arranque .-> S2
    LB -. disposición .-> S1
    LB -. disposición .-> S2
    SYN[Comprobación sintética] --> LB
    S1 --> DB[(Dependencia crítica)]
    S2 --> DB
    MON[Monitoreo y alertas] --- SYN
    MON --- ORQ
```

El diagrama muestra quién consulta qué: el orquestador usa vivacidad y arranque, el balanceador usa disposición, y el monitoreo recibe resultados sintéticos y de latido.

| Lugar | Uso de la salud |
|---|---|
| **Balanceo y puerta de entrada** | Incluir y quitar instancias de la rotación según su disposición. |
| **Orquestación y despliegue** | Reiniciar instancias bloqueadas; avanzar un despliegue progresivo solo cuando la nueva instancia está lista; detener el despliegue si fallan. |
| **Descubrimiento de servicios y malla de servicios** | Registrar y retirar instancias. |
| **Bases de datos y almacenes** | Detectar la caída de una réplica y promover otra (*failover*). |
| **Colas, consumidores y trabajos por lotes** | Latidos, retraso de la cola como señal de salud, detección de trabajos detenidos. |
| **Cierre y escalamiento** | Marcar "no listo" antes de apagar, para no perder solicitudes. |
| **Página de estado y SLO** | Alimentar indicadores de disponibilidad y comunicación a los usuarios. |

## Contrato de respuesta

Todas las comprobaciones de un sistema deberían responder con una **estructura común**, para que los consumidores puedan automatizar sin conocer cada servicio.

Información recomendada:

- **Estado general:** por ejemplo, saludable, degradado, no saludable.
- **Versión del componente** y hora de la comprobación.
- **Detalle por dependencia** (solo en la comprobación profunda y en red interna): nombre, estado, tiempo de respuesta.
- **Un código de resultado simple** para las comprobaciones que consume la infraestructura (éxito o fallo, sin interpretar el cuerpo).

Reglas:

- Las comprobaciones de infraestructura deben ser **rápidas y ligeras**, con un tiempo máximo corto.
- No exponer detalles internos hacia fuera. Un detalle excesivo revela la topología y ayuda a un atacante. El detalle solo se publica en la red interna, con autenticación cuando corresponda (ver [Seguridad](../seguridad/README.md)).
- Evitar efectos secundarios: una comprobación no debe modificar datos.

## Parámetros de la comprobación

| Parámetro | Efecto | Riesgo si es incorrecto |
|---|---|---|
| **Intervalo** | Frecuencia de la comprobación. | Muy corto: carga innecesaria. Muy largo: detección tardía. |
| **Tiempo máximo de espera** | Cuánto se espera una respuesta. | Muy corto: falsos fallos. Muy largo: la detección se retrasa. |
| **Umbral de fallos** | Fallos consecutivos para declarar "no saludable". | Muy bajo: oscilación. Muy alto: detección lenta. |
| **Umbral de éxitos** | Éxitos consecutivos para volver a "saludable". | Muy bajo: la instancia vuelve antes de estar estable. |
| **Retraso inicial / arranque** | Margen antes de empezar a evaluar. | Muy corto: se reinicia un componente que aún arranca. |

El tiempo máximo de detección de un fallo es aproximadamente el intervalo multiplicado por el umbral de fallos, más el tiempo de espera. Conviene calcularlo y compararlo con el objetivo de recuperación.

## Cierre ordenado y despliegues

Un ciclo de vida correcto de una instancia:

1. **Arranque:** inicializa; las comprobaciones de arranque y disposición fallan hasta que termina.
2. **Listo:** la disposición pasa a éxito y empieza a recibir tráfico.
3. **Operación:** la vivacidad y la disposición se evalúan de forma continua.
4. **Cierre:** al recibir la orden de apagar, la disposición pasa a fallo; se espera a que el balanceador retire la instancia, se terminan las solicitudes en curso y se libera el trabajo pendiente.
5. **Salida:** el proceso termina dentro del plazo definido.

Un cierre sin este orden pierde solicitudes durante cada despliegue, escalamiento hacia abajo o reinicio.

## De la salud a la disponibilidad

### Objetivos

Un objetivo de disponibilidad se traduce en un tiempo máximo de indisponibilidad:

| Objetivo | Indisponibilidad aproximada por año | Por mes (30 días) |
|---|---|---|
| 99 % | 3,65 días | 7,2 horas |
| 99,9 % | 8,76 horas | 43,2 minutos |
| 99,95 % | 4,38 horas | 21,6 minutos |
| 99,99 % | 52,6 minutos | 4,3 minutos |
| 99,999 % | 5,3 minutos | 26 segundos |

Cada "nueve" adicional cuesta más y reduce el margen para despliegues, mantenimiento y errores. El objetivo debe salir de la necesidad del negocio y expresarse como un objetivo de nivel de servicio medido desde la perspectiva del usuario (ver [Observabilidad](../fundamentos/observabilidad.md)).

### Disponibilidad de una cadena de dependencias

Las dependencias **en serie** multiplican sus disponibilidades. Tres componentes con 99,9 % cada uno dan una disponibilidad combinada cercana al 99,7 %. Las dependencias **redundantes** (en paralelo) la mejoran, siempre que sus fallos sean independientes.

Consecuencias de diseño:

- Reducir el número de dependencias en la ruta crítica.
- Hacer opcionales las dependencias no críticas, con degradación controlada.
- Evitar que varios componentes redundantes compartan un mismo punto único de fallo (la misma zona, la misma fuente de energía, la misma base de datos).

### Mecanismos que respaldan la disponibilidad

| Mecanismo | Qué aporta | Consideraciones |
|---|---|---|
| **Redundancia** | Varias instancias de cada componente. | Costo; necesita balanceo y comprobaciones de disposición. |
| **Separación por zonas o regiones** | Tolerancia a la caída de un centro de datos. | Latencia, replicación de datos y complejidad. |
| **Replicación y conmutación (*failover*)** | Continuidad ante la pérdida de un nodo de datos. | Riesgo de pérdida de datos o de dos nodos activos a la vez (*split brain*); consistencia. |
| **Reintentos, tiempos máximos y cortacircuitos** | Tolerancia a fallos transitorios y protección de dependencias. | Ver [Resiliencia](../fundamentos/resiliencia.md). |
| **Límites de carga y compartimentación (*bulkheads*)** | Impedir que un consumidor o un fallo agote los recursos de todos. | Dimensionar los límites. |
| **Degradación controlada** | Mantener el núcleo cuando fallan funciones secundarias. | Definir con negocio qué se degrada y cómo se comunica. |
| **Despliegues progresivos y reversión** | Reducir el impacto de un cambio defectuoso. | Necesitan comprobaciones fiables de disposición y métricas de decisión. |
| **Capacidad con margen** | Absorber picos y la pérdida de una parte de la capacidad. | Costo; pruebas de carga. |

## Decisiones clave

| Decisión | Opciones | Criterios |
|---|---|---|
| Qué dependencias cuentan para la disposición | Todas, solo críticas, ninguna | Si el servicio puede cumplir su función sin ella; impacto de sacar todas las instancias de rotación |
| Profundidad de la comprobación de disposición | Superficial, con dependencias críticas | Costo de la comprobación; riesgo de cascada |
| Dónde se expone el detalle | Red interna, autenticado, nunca | Sensibilidad de la información |
| Cómo se mide la disponibilidad | Por tiempo, por solicitudes, por flujo de negocio | Lo que percibe el usuario; facilidad de cálculo |
| Nivel de redundancia | Una zona, varias zonas, varias regiones | Objetivo de disponibilidad; costo; requisitos de datos |
| Respuesta ante la pérdida de una dependencia | Fallar, degradar, usar caché, poner en cola | Criticidad de la función; tolerancia del negocio |

Registrar las decisiones relevantes como [ADR](../decisiones-y-documentacion/plantillas/adr.md).

## Antipatrones

- **Vivacidad que consulta la base de datos:** un fallo de la base reinicia todos los servicios.
- **Comprobación que siempre responde "OK":** no detecta nada y da falsa seguridad.
- **Disposición que depende de todas las dependencias:** un fallo menor deja el servicio completo fuera.
- **Comprobaciones costosas:** consultas pesadas ejecutadas con frecuencia por muchas instancias.
- **Valores de tiempo idénticos en todos los servicios,** sin considerar el tiempo de arranque real.
- **Reiniciar para ocultar un defecto,** sin analizar la causa.
- **Salud sin cierre ordenado:** el despliegue pierde solicitudes.
- **Mostrar demasiado detalle hacia el exterior.**
- **No medir la disponibilidad desde fuera:** solo se mira la salud interna.
- **Ignorar los puntos únicos de fallo compartidos** entre componentes que se creen redundantes.

## Orden de implementación

1. Definir los objetivos de disponibilidad y los flujos críticos.
2. Acordar el contrato de respuesta y la semántica de cada tipo de comprobación.
3. Implementar vivacidad, disposición y arranque en cada servicio, con criterios documentados.
4. Implementar el cierre ordenado y probar que no se pierden solicitudes en un despliegue.
5. Configurar los consumidores (balanceador, orquestador) con los parámetros calculados.
6. Añadir comprobaciones sintéticas de los flujos críticos y latidos para los procesos sin tráfico.
7. Medir la disponibilidad y vincularla con alertas y objetivos de servicio.
8. Ensayar fallos (pérdida de una instancia, una zona o una dependencia) y ajustar.

## Verificación

- [ ] Cada servicio expone vivacidad, disposición y arranque con la misma estructura de respuesta.
- [ ] La vivacidad no consulta servicios externos.
- [ ] La disposición considera solo las dependencias críticas, y está documentado cuáles.
- [ ] Las comprobaciones son ligeras, sin efectos secundarios y con tiempos máximos definidos.
- [ ] Los parámetros están calculados y el tiempo de detección es coherente con el objetivo de recuperación.
- [ ] El detalle de salud no es accesible desde fuera sin control.
- [ ] Un despliegue y un apagado no pierden solicitudes (prueba realizada).
- [ ] Existen comprobaciones sintéticas de los flujos críticos y latidos de los procesos periódicos.
- [ ] Se midió la disponibilidad real y se compara con el objetivo.
- [ ] Se probó la pérdida de una instancia, de una zona y de una dependencia, y el comportamiento fue el esperado.
- [ ] Se identificaron y documentaron los puntos únicos de fallo.

## Documentos relacionados

- [Respuesta a incidentes](respuesta-a-incidentes.md)
- [Observabilidad](../fundamentos/observabilidad.md)
- [Resiliencia](../fundamentos/resiliencia.md)
- [Atributos de calidad](../fundamentos/atributos-de-calidad.md)
- [Health check en microservicios (nota existente)](../comunicacion-e-integracion/specification/health.md)
- [Microservicios](../estilos-y-patrones/microservicios/microservice.md)
- [Arquitecturas de referencia](../guias-conceptuales/arquitecturas-de-referencia/README.md)

## Referencias

- Los porcentajes de disponibilidad de la tabla se calcularon sobre un año de 365 días y un mes de 30 días.
- Añadir las fuentes externas concretas (por ejemplo, literatura de ingeniería de confiabilidad de sitios) con su fecha de consulta al incorporarlas.
