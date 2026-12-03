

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


Se tomó como referencia el PDF *ISO12207 Softwarelifecycle processes.pdf*, que contiene la norma ISO/IEC/IEEE 12207:2017, *Systems and software engineering Software life cycle processes*. Las citas de la tabla se tomaron de la cláusula 6.4.9.3, "Activities and tasks", pag 83–84.

## 3. Caracterización según CMMI



Se selecciona el área de proceso **Verificación** para comprobar que los módulos de TicketGo cumplen los requisitos especificados. En el incremento 2 se verificará la prevención de la doble venta y el rechazo de escaneos repetidos. En el incremento 3 se verificará que, después de una reventa confirmada, el QR anterior quede invalidado y sea rechazado en el ingrso.


| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1** - "Preparar la Verificación" | Se aplica | Antes de ejecutar las pruebas se definirán los artefactos, el entorno (ambiente) y los criterios con los que se determinan el cumplimiento |
| **SP 1.1** - "Seleccionar Artefactos para su Verificación" | Se aplica | Se seleccionarán las versiones integradas de reserva, compra y control de acceso en el incremento 2, y las de reventa y control de acceso en el incremento 3. La selección se basa en [RNF-11], [RNF-16],[RSG-01] y[RSG-04] |
| **SP 1.2** - "Establecer el Ambiente de Verificación" | Se aplica | Se preparará un entorno de pruebas con cuentas, eventos, asientos y entradas de prueba. Para el caso de reventa se usará una confirmación de pago de prueba y un dispositivo con el que se pueda escanear el QR anterior para verificar|
| **SP 1.3** - "Establecer Procedimientos y Criterios de Verificación" |Se aplica|Cada caso indicará el requisito asociado, las condiciones iniciales, los pasos y el resultado esperado. Para [RF-30], después de confirmar la reventa se escaneará el QR anterior. El caso cumple si TicketGo rechaza el ingreso, de acuerdo con [RNF-16] |
|**SG 2** - "Realizar Revisiones de Pares", "Se realizan revisiones de pares sobre artefactos seleccionados" | Se aplica con alcance limitado| Un desarrollador distinto de quien redactó el procedimiento revisará los casos de doble venta y de ingreso con el QR anterior a una reventa antes de ejecutarlos |
| **SP 2.1** -"Preparar la Revisión de pares | Se aplica | El autor compartirá los procedimientos y criterios de aceptación de [RNF-11], [RF-30] y [RNF-16] con el revisor |
|**SP 2.2** - "Conducir la revisión de pares"| Se aplica | El revisor comprobará que el primer procedimiento plantee dos compras simultáneas del mismo asiento y que el segundo indique que la transferencia debe completarse antes de escanear el QR anterior|
|**SP 2.3** - "Analizar Datos de la revisión de pares| Se aplica| El revisor dejará constancia breve de su revisión en el registro del caso. Si se identifica una condición omitida o un resultado esperado ambiguo, el autor ajustará el procedimiento antes de ejecutarlo|
|**SG 3** - "Verificar Artefactos Seleccionados" | Se aplica |Se comprobarán los requisitos sobre la versión integrada de cada incremento y se conservará evidencia del resultado |
|**SP 3.1** - "Realizar la Verificación" | Se applica| Se ejecutarán los casos previstos, se comparará el resultado observado con el esperado y se registrarán la versión probada, el requisito, el resultado y la evidencia. En el incremento 2 se comprobará que el mismo asiento no se venda dos veces y que un QR usado sea rechazado. En el incremento 3 se comprobará el rechazo del QR invalidado por la reventa.|
|**SP 3.2** - "Analizar los resultados de la Verificación e Identificar Acciones Correctivas" | Se aplica|Si un resultado difiere del esperado, se registrará el defecto con los pasos para reproducirlo, la evidencia y el requisito afectado. Tras la corrección se repetirá el caso y se conservará el nuevo resultado |

### 3.1 Objetivo y prácticas genéricas

| Objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **GG 2** - "Institucionalizar un proceso administrado" | Se aplica | La verificación se organizará en cada incremento con actividades previstas, responsables, recursos y registros que permitan revisar su avance. |
| **GP 2.2** - "Planificar el proceso" | Se aplica | Se programarán la preparación, la revisión y la ejecución de los casos dentro del incremento correspondiente, con tiempo para repetir las pruebas afectadas por una corrección. |
| **GP 2.3** - "Proveer Recursos" | Se aplica | Se dispondrá del entorno de prueba, los datos, la pasarela de pruebas, los dispositivos de escaneo (celulares) y GitHub para registrar resultados y defectos. |
| **GP 2.4** - "Asignar responsabilidades" | Se aplica | Se asignará quién prepara, quién revisa y quién ejecuta los casos. Los desarrolladores podrán alternar estos roles entre incrementos, procurando que cada caso prioritario sea revisado por otra persona. |
| **GP 2.6** - "Administrar la configuración" | Se aplica | Los procedimientos se mantendrán versionados y cada ejecución quedará vinculada con la versión evaluada y su evidencia. Así se podrá distinguir el resultado original del obtenido tras una corrección. |
| **GP 2.8** - "Monitorear y controlar los procesos" | Se aplica | Antes del cierre del incremento se revisarán los casos pendientes, los fallidos y los que deban repetirse. Si un fallo afecta un requisito prioritario, se acordará la acción correctiva y se hará seguimiento a su nueva verificación |


Se tomó como referencia el PDF *Practicas CMMI.pdf Una Introducción a CMMI* de Axentia, las prácticas específicas se tomaron del área "Verificación (VE)", pag 26–27. El objetivo y las prácticas genéricas se tomaron de la sección "Objetivos y Prácticas Genéricas" pag 12. La columna de justificacion es como se aplicarán en TicketGo.

## 4. Narrativa de implementación consolidada

Una vez caracterizado el proceso, redacte aquí una única narrativa que **integre absolutamente todas las cláusulas normativas seleccionadas** (ISO y CMMI, de todos los procesos), a modo de historia con un ejemplo práctico de implementación — de la misma forma en que se hizo en [[02a-Tailoring-Normativo-Requisitos]] y en [[04a-Tailoring-Normativo-Planificacion-Proyecto]].

-