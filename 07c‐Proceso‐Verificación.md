

## 1. Identificación del proceso

- **Nombre del proceso: Verificación (6.4.9)**
- **Relacionado con:** Calidad, riesgos y ruta crítica.
- **Justificación de la selección:** Se prioriza porque una cobertura insuficiente puede dejar pasar defectos que permitan vender dos veces el mismo asiento o aceptar un QR inválido. Si esos defectos se descubren al cierre de un incremento, su corrección y la repetición de pruebas pueden retrasar una actividad crítica

## 2. Caracterización según ISO/IEC/IEEE 12207:2017


| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.4.9.3, a, 3** de "Define the purpose, conditions and conformance criteria for each verification action" | Se aplica | Para verificar [RF-30], la condición inicial será una reventa confirmada. Al escanear el QR anterior, el resultado esperado es que TicketGo rechace el ingreso, conforme a [RNF-16] |
| **6.4.9.3, b, 2** de "Perform the verification procedures." | Se aplica | En el incremento 3 se ejecutará el caso en el entorno de pruebas y se comparará el resultado observado con el esperado |
| **6.4.9.3, c, 4** de "Maintain traceability of the verified software system elements" | Se aplica | El registro de prueba vinculará la versión verificada, el caso, [RF-30], [RNF-16] y la evidencia del resultaddo |

## 3. Caracterización según CMMI

Se selecciona el área de proceso **Verificación** para comprobar que los módulos de TicketGo cumplen los requisitos especificados. En el incremento 2 se verificará la prevención de la doble venta y el rechazo de escaneos repetidos. En el incremento 3 se verificará que, después de una reventa confirmada, el QR anterior quede invalidado y sea rechazado en el ingrso.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1** - "Preparar la Verificación" | Se aplica | Antes de ejecutar las pruebas se definirán los artefactos, el entorno (ambiente) y los criterios con los que se determinan el cumplimiento |
| **SP 1.1** - "Seleccionar Artefactos para su Verificación" | Se aplica | Se seleccionarán las versiones integradas de reserva, compra y control de acceso en el incremento 2, y las de reventa y control de acceso en el incremento 3. La selección se basa en [RNF-11], [RNF-16],[RSG-01] y[RSG-04] |
| | | |

## 4. Narrativa de implementación consolidada

Una vez caracterizado el proceso, redacte aquí una única narrativa que **integre absolutamente todas las cláusulas normativas seleccionadas** (ISO y CMMI, de todos los procesos), a modo de historia con un ejemplo práctico de implementación — de la misma forma en que se hizo en [[02a-Tailoring-Normativo-Requisitos]] y en [[04a-Tailoring-Normativo-Planificacion-Proyecto]].

-