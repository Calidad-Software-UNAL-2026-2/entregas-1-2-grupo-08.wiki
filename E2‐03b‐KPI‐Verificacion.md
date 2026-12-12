# Entrega 2 - Paso 3b - KPI Proceso: Verificación

## 1. Identificación del proceso

- **Proceso: Verificación**
- **Caracterización en la Entrega 1:** [[07c‐Proceso‐Verificación]]
- **Por qué fue crítico:** Tomando en cuenta [[07a-Aplicacion-Normativa]], una cobertura insuficiente puede dejar pasar una doble venta o la aceptación de un QR inválido. En el incremento 2 se comprueban las compras simultáneas y los escaneos repetidos. En el incremento 3 se comprueba que el QR anterior quede invalidado tras una reventa confirmada

## 2. Objetivo GQM

**Objetivo:** Analizar el proceso de Verificación con el propósito de controlarlo con respecto a la ejecución de casos prioritarios, su revisión por pares y la comprobación de las correcciones, Desde el punto de vista del desarrollador encargado de coordinar la verificación ( [Juan Pablo Muñoz](https://github.com/Distorssion) ), en el contexto de los incrementos 2 y 3 de TicketGo. 


## 3. Preguntas

Las preguntas permiten juzgar el objetivo y se derivan de lo que hizo crítico al proceso en la Entrega 1. Indique de qué RNF, riesgo o actividad de la ruta crítica proviene cada una, con su número (por ejemplo, `#14`).

| # | Pregunta | Origen|
|---|---|---|
| P1 | ¿Se ejecutaron con evidencia todos los casos prioritarios previstos para el corte del incremento? | [RNF-11] (#56)][56], [RNF-16] #56, [ACT-19] #82 y [ACT-22] #85 |
| P2 | ¿Se revisaron por pares los procedimientos de doble venta y rechazo del QR anterior a una reventa antes de su primera ejecución? | [RSG-01] #88 y RSG-04 #91. Con alcance limitado en 07c |
| P3 | ¿Cuántos defectos de los casos prioritarios siguen sin una corrección verificada al momento del cierre?| [RNF-11] #56, [RNF-16] #61, [ACT-19] #82 y [ACT-22] #85. |


## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1. Ejecución con evidencia de casos prioritarios | P1 | 100 * casos prioritarios ejecutados con evidencia / casos prioritarios previstos para el corte. Contar cada caso una vez si el registro identifica el requisito, la versión probada, el resultado observado y la evidencia. Una ejecución fallida cuenta si está propiamente documentada. Medir antes del cierre de [ACT-19] y [ACT-22] con la lista prevista para cada corte. | Un porcentaje de 0 a 100% | 100% | < 100% | Cada caso cubre un comportamiento critico distinto. Una omision impide saber si se verificó ese comportamiento antes del cierre |
| KPI-2. Revisión previa de procedimientos prioritarios | P2 | 100 * procedimientos ejecutados con revisión previa documentada / procedimientos ejecutados sujetos a revisión por pares. Comparar el registro de revisión, firmado o identificado por un desarrollador distinto, con la fecha de la primera ejecución. Aplicar al caso de doble venta en el incremento 2 y al del QR anterior en el incremento 3. Medir en el corte correspondiente. | Porcentaje: de 0 a 100% | 100% | < 100% | Son dos procedimientos seleccionados por el impacto de sus fallos. Una revisión posterior ya perdió la oportunidad de corregir el guion antes de la primera prueba. |
| KPI-3. Defectos prioritarios pendientes de reverificación | P3 | Contar: una vez por issue los defectos de casos prioritarios que siguen afectando el alcance del corte y carecen de una repetición conforme documentada sobre la versión corregida. Cruzar los issues de defecto con el registro de ejecuciones antes de [ACT-19] y [ACT-22]. | Conteo entero de defectos: $\ge$ 0 | 0 | $\ge$ 1 | Una corrección pendiente de comprobar deja abierto el riesgo de doble venta o de ingreso con un QR inválido. Un solo caso justifica revisar el cierre |

**Nota:** Se registra "No aplica" cuando para la fecha de revisión / corte del KPI, hay 0 recorridos o entregas previstas (en este caso el denominador es cero y porcentaje queda indefinido)

