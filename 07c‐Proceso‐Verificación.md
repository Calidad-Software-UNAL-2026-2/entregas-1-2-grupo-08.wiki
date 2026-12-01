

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

> **Es obligatorio citar textualmente cada cláusula seleccionada.**

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| | "..." | |

## 4. Narrativa de implementación consolidada

Una vez caracterizado el proceso, redacte aquí una única narrativa que **integre absolutamente todas las cláusulas normativas seleccionadas** (ISO y CMMI, de todos los procesos), a modo de historia con un ejemplo práctico de implementación — de la misma forma en que se hizo en [[02a-Tailoring-Normativo-Requisitos]] y en [[04a-Tailoring-Normativo-Planificacion-Proyecto]].

-