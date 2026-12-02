## 1. Identificación del proceso

- **Nombre del proceso:** Integración (6.4.8)
- **Relacionado con:** Calidad, riesgos y ruta crítica.
- **Justificación de la selección:** TicketGo depende de servicios externos (pasarela de pago, servicio de notificaciones y servicio de correo) y de módulos internos que se encadenan (reserva → pago → entrada con QR → reventa). Si la respuesta de la pasarela no se asocia con la reserva correcta, o si una alerta o un comprobante no llega, el defecto aparece recién cuando los módulos se juntan. Una falla de integración detectada tarde retrasa [ACT-18] y [ACT-21], que están en la ruta crítica, y afecta [RNF-15].

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.4.8.3, a, 1** de "Define the integration strategy." | Se aplica | La integración sigue el orden de dependencias del modelo incremental (04c): en el incremento 2 se integra reserva (MOD-05) con compras y pagos (MOD-06) y luego con la generación del QR (MOD-07). En el incremento 3 se integran reventa (MOD-08) y notificaciones (MOD-09). Cada módulo se integra apenas se verifica, no al final del incremento. |
| **6.4.8.3, a, 2** de "Identify and define criteria for integration and points at which the correct operation and integrity of the interfaces and the selected software system functions will be verified." | Se aplica | Se definen tres puntos de control: (1) una respuesta aprobada o rechazada de la pasarela queda asociada con la reserva que la originó ([RF-20]); (2) el pago al vendedor solo se ordena después de transferir la entrada ([RF-24], [RF-30]); (3) una alerta de evento próximo se entrega al servicio de notificaciones solo si coincide con las preferencias del usuario ([RF-33]). |
| **6.4.8.3, a, 3** de "Identify and plan for the necessary enabling systems or services needed to support integration." | Se aplica | Se planean el *sandbox* de la pasarela, un *mock* local del *webhook* de pagos, una cuenta de pruebas del servicio de correo y del servicio de notificaciones, y el entorno de pruebas de [ACT-09]. |
| **6.4.8.3, a, 4** de "Obtain or acquire access to the enabling systems or services to be used to support integration." | Se aplica | Las credenciales del *sandbox* y de los servicios de correo y notificaciones se solicitan durante la base común (H2), antes de que empiece el incremento 2. Así un retraso del proveedor no bloquea [ACT-18], tal como prevé [RSG-02]. |
| **6.4.8.3, a, 5** de "Identify constraints for integration to be incorporated in the system/software requirements, architecture or design." | Se aplica | De la integración salen dos restricciones de diseño: las llamadas a la pasarela usan una llave de idempotencia por transacción (evita cobros dobles por reintentos, [RSG-02]) y el envío de correos y alertas se hace por una cola asíncrona con reintentos ([RSG-07]). |
| **6.4.8.3, b, 1** de "Obtain implemented software system elements in accordance with agreed schedules." | Se aplica | Cada módulo entra a integración desde la rama verificada y en la fecha de su actividad: MOD-05 al cerrar [ACT-16] (30/04/2027), MOD-07 al cerrar [ACT-18] (02/06/2027). |
| **6.4.8.3, b, 2** de "Integrate the implemented elements." | Se aplica | Se integra por piezas y de forma continua: cada cambio aceptado genera un *build* en el entorno de pruebas. Si un servicio externo no está disponible se usa el *mock* correspondiente, como permite la nota 2 de esta tarea. |
| **6.4.8.3, b, 3** de "Check that the integrated software interfaces or functions run from initiation to an expected termination within an expected range of data values." | Se aplica | Se recorren los flujos completos: compra con pago aprobado, compra con pago rechazado, reserva que vence mientras la pasarela responde ([RF-21]) y reventa con pago al vendedor. Cada flujo debe terminar en un estado válido (entrada emitida o asientos liberados), nunca en una transacción huérfana. |
| **6.4.8.3, c, 1** de "Record integration results and anomalies encountered." | Se aplica | Cada anomalía se registra como issue con los pasos para reproducirla, el servicio involucrado y el requisito afectado. Si la tasa de error hacia la pasarela supera el 2 % o los correos tardan más de 2 minutos, se activan los disparadores de [RSG-02] y [RSG-07]. |
| **6.4.8.3, c, 2** de "Maintain traceability of the integrated software system elements." | Se aplica | Cada *build* integrado queda vinculado con la versión de cada módulo, los RF que cubre y el resultado de los recorridos. |
| **6.4.8.3, c, 3** de "Provide key artifacts and information items that have been selected for baselines." | Se adapta | Solo se llevan a línea base la estrategia de integración y los casos de regresión de los flujos de pago y reventa. Los registros de cada *build* se conservan en GitHub, pero no se versionan como línea base porque en un proyecto académico de 6 meses el costo de administrarlos supera su valor. |

Se tomó como referencia el PDF *2017 ISO IEC IEEE 12207 Software life cycle processes.pdf*. Las citas de la tabla se tomaron de la cláusula 6.4.8.3, "Activities and tasks", págs. 79–81.

## 3. Caracterización según CMMI

Se selecciona el área de proceso **Integración del Producto (PI)**, cuyo propósito es "ensamblar el producto a partir de sus componentes, garantizando que su funcionamiento sea el previsto". En TicketGo los componentes son los módulos internos y los servicios externos de pago, correo y notificaciones.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1** - "Preparar la Integración del Producto" | Se aplica | Antes de integrar se fijan el orden, el entorno y los criterios, como se describió en la tarea 6.4.8.3 a. |
| **SP 1.1** - "Determinar la Secuencia de Integración" | Se aplica | Reserva → pago → QR en el incremento 2; reventa → pago al vendedor → notificaciones en el incremento 3. El orden sigue las predecesoras del cronograma ([ACT-16] → [ACT-18]). |
| **SP 1.2** - "Establecer el Ambiente de Integración" | Se aplica | Entorno de pruebas de [ACT-09] con base de datos SQL de prueba, *sandbox* de la pasarela, *mock* del *webhook* y cuentas de prueba de correo y notificaciones. |
| **SP 1.3** - "Establecer Procedimientos y Criterios de Integración" | Se aplica | Un módulo entra a integración solo si pasó su verificación. Un flujo se considera integrado si termina en un estado válido y cumple el umbral de [RNF-15] (95 % de pagos exitosos al primer intento) en el *sandbox*. |
| **SG 2** - "Garantizar la Compatibilidad de las Interfaces" | Se aplica | La mayoría de los riesgos de integración de TicketGo están en las interfaces externas de 02e. |
| **SP 2.1** - "Revisar las Descripciones de las Interfaces" | Se aplica | Al inicio de cada incremento se revisa 02e contra la documentación vigente de la API de la pasarela y del servicio de notificaciones, para detectar cambios de versión o de formato. |
| **SP 2.2** - "Administrar Interfaces" | Se aplica | Cada interfaz externa tiene un responsable y un contrato de datos versionado. Un cambio en la interfaz se trata como solicitud de cambio y se evalúa su impacto en los módulos que la usan. |
| **SG 3** - "Ensamblar las Componentes y Liberar el Producto" | Se aplica | Al cierre de cada incremento se entrega una versión integrada a verificación y validación. |
| **SP 3.1** - "Confirmar Aptitud de Componentes para la Integración" | Se aplica | Se confirma que el módulo pasó sus pruebas y que su versión coincide con la registrada en GitHub. |
| **SP 3.2** - "Ensamblar las Componentes del Producto" | Se aplica | Se ensamblan siguiendo la secuencia de SP 1.1, con *builds* continuos en el entorno de pruebas. |
| **SP 3.3** - "Evaluar los Componentes Ensamblados" | Se aplica | Se ejecutan los recorridos completos de compra, reventa y alertas, y se revisan los disparadores de [RSG-02] y [RSG-07]. |
| **SP 3.4** - "Empaquetar y Entregar el Producto o Componente" | Se adapta | Se entrega la versión integrada al entorno de verificación (Verificación, 6.4.9) y no directamente a producción. El paso a producción corresponde a Transición (6.4.10). |

### 3.1 Objetivo y prácticas genéricas

| Objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **GG 2** - "Institucionalizar un proceso administrado" | Se aplica | La integración se repite en cada incremento, así que debe tener plan, recursos, responsables y seguimiento. |
| **GP 2.2** - "Planificar el proceso" | Se aplica | La integración se programa dentro de [ACT-16], [ACT-18] y [ACT-21], con tiempo reservado para repetir recorridos tras una corrección. |
| **GP 2.3** - "Proveer Recursos" | Se aplica | *Sandbox* de la pasarela, cuentas de prueba de correo y notificaciones, celulares con cámara y entorno de pruebas. |
| **GP 2.4** - "Asignar responsabilidades" | Se aplica | Cada interfaz externa tiene un responsable: pasarela (responsable de [RSG-02]), correo y notificaciones (responsable de [RSG-07]). |
| **GP 2.6** - "Administrar la configuración" | Se aplica | Cada *build* integrado se identifica con la versión de sus módulos, para saber qué combinación falló o pasó. |
| **GP 2.8** - "Monitorear y controlar los procesos" | Se aplica | Al cierre de cada incremento se revisan las anomalías abiertas y la tasa de éxito de pagos contra [RNF-15]. |
| **GP 2.1, 2.5, 2.9 y 2.10** | No se aplican | Son prácticas de nivel organizacional (políticas, entrenamiento formal, auditoría independiente y revisión con la alta gerencia) que un equipo académico de 4 personas no puede sostener. Su intención se cubre parcialmente con la revisión cruzada del Paso 8. |

Se tomó como referencia el PDF *Una Introducción a CMMI* (Axentia). Las prácticas específicas se tomaron del área "Integración del Producto (PI)", pág. 26. El objetivo y las prácticas genéricas se tomaron de la sección "Objetivos y Prácticas Genéricas", pág. 12.

## 4. Narrativa de implementación consolidada

Durante la base común (H2), el equipo define la estrategia de integración (6.4.8.3 a.1; SP 1.1) siguiendo el orden de dependencias del modelo incremental: primero reserva, luego pago y luego QR en el incremento 2, y reventa, pago al vendedor y notificaciones en el incremento 3. En esa misma etapa se solicitan las credenciales del *sandbox* de la pasarela y de las cuentas de prueba de correo y notificaciones (6.4.8.3 a.3 y a.4; GP 2.3), y se prepara el entorno de integración de [ACT-09] con un *mock* del *webhook* de pagos (SP 1.2). De esta preparación salen dos restricciones de diseño que se registran en la arquitectura: llave de idempotencia en cada transacción y envío asíncrono con reintentos para correos y alertas (6.4.8.3 a.5).

Por ejemplo, en el incremento 2, cuando termina [ACT-16] el 30/04/2027, el responsable de la pasarela (GP 2.4) confirma que MOD-05 pasó su verificación y que su versión es la registrada (SP 3.1; 6.4.8.3 b.1). Se integra con MOD-06 mediante *builds* continuos (6.4.8.3 b.2; SP 3.2) y se recorren cuatro flujos completos: pago aprobado, pago rechazado, reserva que vence mientras la pasarela responde ([RF-21]) y reintento por *timeout* (6.4.8.3 b.3; SP 3.3). El criterio es que cada flujo termine en un estado válido y que, en el *sandbox*, al menos el 95 % de los pagos se complete al primer intento ([RNF-15]) (6.4.8.3 a.2; SP 1.3). Antes de empezar, el equipo revisa la documentación vigente de la API contra 02e (SP 2.1) y, si cambió, abre una solicitud de cambio (SP 2.2).

Supongamos que en un recorrido la pasarela responde después de que la reserva venció y el asiento queda liberado y cobrado a la vez. La anomalía se registra como issue con los pasos para reproducirla y el requisito afectado (6.4.8.3 c.1), se corrige en Implementación y se repite el recorrido. Como la tasa de error superó el 2 %, se activa el disparador de [RSG-02] y se revisa al cierre del incremento (GP 2.8). El *build* que pasa queda vinculado con la versión de cada módulo y los RF que cubre (6.4.8.3 c.2; GP 2.6), y la estrategia y los casos de regresión de pago pasan a línea base (6.4.8.3 c.3). La versión integrada se entrega al entorno de Verificación (SP 3.4), no a producción. En el incremento 3 se repite el mismo ciclo para reventa y notificaciones, con [RSG-07] como disparador si los correos tardan más de 2 minutos, todo dentro del tiempo planeado en [ACT-18] y [ACT-21] (GP 2.2).
