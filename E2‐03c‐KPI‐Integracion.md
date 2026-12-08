# Entrega 2 - Paso 3c - KPI Proceso: Integración

## 1. Identificación del proceso

- **Proceso:** Integración (6.4.8).
- **Caracterización en la Entrega 1:** [[07d-Proceso-Integración]]
- **Por qué fue crítico:** La compra y la reventa dependen del intercambio correcto entre reserva, pago y emisión de entradas así como también La integración también depende de los servicios de correo y notificaciones. 
Un entorno de pruebas indisponible o una interfaz sin comprobar puede retrasar la entrega de la versión integrada a Verificación

## 2. Objetivo GQM

**Objetivo:** Analizar el proceso de Integración con el propósito de controlarlo con respecto a la preparación de dependencias de prueba, la ejecución de recorridos entre módulos y servicios, y la entrega oportuna de versiones con trazabilidad, desde el punto de vista del responsable (coordinador del proceso[Diego Fernando Fula Acosta](https://github.com/Fuladev) ) de integración en el contexto de los incrementos 2 y 3 de TicketGo

## 3. Preguntas

| # | Pregunta | Origen  |
|---|---|---|
| P1 | ¿Cuántas dependencias de prueba requeridas siguen pendientes al inicio del bloque de integración? | [RSG-02] #89 y [RSG-07] #94 |
| P2 | ¿Se ejecutaron / documentaron los recorridos de interfaz priorizados para pagos, correo y notificaciones? | [RNF-15] #60, [RSG-02] #89 y [RSG-07] #94. |
| P3 | ¿Se entregaron a Verificación las versiones integradas en la fecha acordada y ccon sus registros completos? | [ACT-18] #81 y [ACT-21]#84. La entrega a verificación está descrita en la narrativa (pto.4) de [[07d Proceso Integración]] |



## 4. KPI
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1. Dependencias de prueba pendientes al inicio de integracion | P1 | Contar las dependencias exigidas por el plan del bloque que todavía no tienen una comprobación de acceso o funcionamiento al iniciarlo. Usar la lista del entorno de pruebas y sus registros. Dependiendo de cada bloque, incluye el *sandbox* (entorno de pruebas) de pagos, el simulador local y las cuentas de prueba de correo o notificaciones. El simulador cuenta como recurso disponible para los recorridos que lo requieran. | Conteo entero de dependencias: $\ge$ 0 | 0 | $\ge$ 1 | Una sola dependencia pendiente puede impedir ejecutar un recorrido programado, la alerta permite decidir si se usa el sustituto previsto o si se ajusta la secuencia |
| KPI-2. Ejecución documentada de recorridos prioritarios | P2 | 100 * recorridos prioritarios ejecutados y registrados / recorridos prioritarios previstos para el bloque, contar cada recorrido una vez si la bitácora identifica la versión, la respuesta esperada y la observada y enlaza el issue de anomalía cuando corresponda. Medir al cierre del bloque. Incluye, según el alcance, pagos aprobados y rechazados, respuesta posterior al vencimiento, reintentos y avisos previstos. | Porcentaje: de 0 a 100% | 100% | < 100% | Cada recorrido cubre una condición distinta de la interfaz. Una ejecución documentada informa incluso si detecta un fallo |
| KPI-3. Entregas integradas oportunas y trazables | P3 | 100 * entregas a Verificación realizadas a tiempo y con registro completo / entregas previstas para el corte. Una entrega cuenta si, a más tardar en la fecha acordada en el plan de Integración, consta la entrega y su registro identifica la versión integrada, las versiones de sus componentes, los RF cubiertos y el resultado de los recorridos aplicables. Comparar el plan con el registro de entrega al corte. | Porcentaje: de 0 a 100% | 100% | < 100% | Una entrega tardía reduce el tiempo disponible para verificar. Un registro incompleto obliga a identificar de nuevo la versión o a repetir comprobaciones |


**Nota:** Se registra "No aplica" cuando para la fecha de revisión / corte del KPI, hay 0 recorridos o entregas previstas (en este caso el denominador es cero y porcentaje queda indefinido)


