# Entrega 2 - Paso 3d - KPI Proceso: Validación

## 1. Identificación del proceso

- **Proceso:** Validación (6.4.11)
- **Caracterización en la Entrega 1:** [[07e-Proceso-Validación]].
- **Por qué fue crítico:** Las rondas permiten detectar barreras al comprar con el mapa de asientos, usar el QR en el ingreso y realizar una reventa. Detectarlas recién en la aceptación final deja menos tiempo para corregir y puede retrasar la conformidad del cliente.


## 2. Objetivo GQM

**Objetivo:** Analizar el proceso de Validación con el propósito de controlarlo con respecto a la preparación de las rondas, la ejecución documentada de los escenarios prioritarios y el tiempo de respuesta del cliente, desde el punto de vista del responsable (coordinador del proceso[Diego Fernando Fula Acosta](https://github.com/Fuladev) ) de Validación, en el contexto del cierre del incremento 2 y de la aceptación del sistema completo de TicketGo.

## 3. Preguntas

| # | Pregunta | Origen|
|---|---|---|
| P1 | ¿Se confirmaron antes de cada ronda los perfiles de participantes y las condiciones de uso requeridas por los guiones? | [RNF-06] #51, [RSG-08] #95 y [ACT-19] |
| P2 | ¿Se ejecutaron los escenarios prioritarios de la ronda con registros suficientes para tomar una decisión? | [RNF-07] #52, [RNF-13] #58, [ACT-19] #82 y [ACT-22] #85 |
| P3 | ¿Cuánto tiempo transcurre entre la demostración y la respuesta formal del cliente? | [RSG-10] #97, [ACT-19] #82, [ACT-22] #85 y [ACT-24] #87 |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1. Condiciones de validación pendientes al inicio de la ronda | P1 | Contar los perfiles de participantes y las condiciones de uso previstos en el guion que siguen sin confirmación inmediatamente antes de la ronda. Usar la lista de convocados y el registro de preparación. Para el escenario de compra accesible, comprobar la participación de una persona que use lector de pantalla y la disponibilidad del dispositivo previsto. | Conteo entero de condiciones pendientes, $\ge$ 0 | 0 | $\ge$ 1 | Una condición faltante puede dejar sin evaluar a un perfil o contexto crítico, como la compra con lector de pantalla. |
| KPI-2. Escenarios prioritarios validados con registro completo | P2 | 100 × escenarios prioritarios ejecutados según el guion y con registro completo ÷ escenarios prioritarios previstos para la ronda. Contar cada escenario una vez si se identifica la versión, el perfil, la tarea, el contexto y el resultado, con las observaciones y mediciones que prevea el guion. Medir al término de cada ronda. | Porcentaje, de 0 a 100% | 100% | < 100 % | Una ejecución documentada permite decidir sobre el escenario aunque el participante no complete la tarea. Un escenario omitido deja esa decisión sin evidencia. |
| KPI-3. Tiempo hasta la respuesta formal del cliente | P3 | Contar las horas hábiles desde el fin de la demostración hasta la primera respuesta formal del cliente, con conformidad u observaciones. Usar la hora de cierre registrada y la fecha y hora del acta o comunicación escrita. Mientras la respuesta esté pendiente, actualizar el conteo al corte de seguimiento. | Horas hábiles, $\ge$ 0 | $\le$ 24 horas hábiles | 48 horas hábiles sin respuesta formal | La meta propuesta deja un margen de 24 horas hábiles para dar seguimiento antes del disparador de [RSG-10]. Una vez alcanzado el umbral, se registra la alerta aunque llegue una respuesta después |

**Nota:** Se registra "No aplica" cuando para la fecha de revisión / corte del KPI, hay 0 recorridos o entregas previstas (en este caso el denominador es cero y porcentaje queda indefinido)
