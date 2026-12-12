## 1. Identificación del proceso

- **Nombre del proceso:** Validación (6.4.11)
- **Relacionado con:** Calidad, riesgos y ruta crítica.
- **Justificación de la selección:** Verificación comprueba que TicketGo "se construyó bien"; Validación comprueba que "se construyó el producto correcto", es decir, que compradores, revendedores y personal de ingreso pueden completar sus tareas reales. Los requisitos de usabilidad y accesibilidad ([RNF-06], [RNF-07], [RNF-13]) solo se pueden comprobar con usuarios, y [RSG-08] advierte que el mapa de asientos puede excluir a personas que usan teclado o lector de pantalla. Si esto se descubre en la aceptación final, se retrasan [ACT-22] y [ACT-24], que cierran la ruta crítica.

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.4.11.3, a, 1, i** de "Identify the validation scope, including the characteristics of the software system, element, or artifact to be validated, and the expected results of validation." | Se aplica | El alcance son los tres escenarios críticos del negocio: comprar una entrada eligiendo asiento en el mapa, revender una entrada y entrar al evento con el QR. Los resultados esperados son los umbrales de [RNF-06], [RNF-07] y [RNF-13]. |
| **6.4.11.3, a, 1, ii** de "Identify the constraints that potentially limit the feasibility of validation actions." | Se aplica | Restricciones: no se puede validar con un evento real de alta demanda, el número de participantes es pequeño (entre 8 y 10 por ronda) y la pasarela solo está disponible en sandbox. Por eso las rondas usan eventos simulados y la carga real se cubre con las pruebas de carga de [ACT-22]. |
| **6.4.11.3, a, 1, iii** de "Identify validation priorities." | Se aplica | Prioridad 1: el mapa de asientos (concentra [RSG-08] y [RNF-13]). Prioridad 2: el flujo de compra completo con lector de pantalla ([RNF-06]). Prioridad 3: reventa e ingreso. |
| **6.4.11.3, a, 2** de "Identify system constraints from the validation strategy to be incorporated in the stakeholder requirements." | Se adapta | La línea base de requisitos ([ACT-07]) ya está cerrada, así que las restricciones que surjan (por ejemplo, ofrecer una vista en lista además del mapa) no se agregan directamente: entran como solicitud de cambio y se evalúan en Gestión de la configuración (6.3.5). |
| **6.4.11.3, a, 3** de "Define the purpose, conditions and conformance criteria for each validation action." | Se aplica | Ejemplo para el mapa: propósito, comprobar que el usuario elige asiento sin ayuda; condición, evento simulado con 500 asientos y 30 % ocupados; criterio, al menos el 90 % lo logra en menos de 30 segundos ([RNF-13]). |
| **6.4.11.3, a, 4** de "Select appropriate validation methods or techniques and associated criteria for each validation action." | Se aplica | Se eligen pruebas de usabilidad con usuarios representativos, el cuestionario SUS al final de cada sesión ([RNF-07], puntaje de 80 o más) y una revisión de accesibilidad WCAG 2.1 con lector de pantalla y navegación por teclado ([RNF-06]). La norma menciona estas técnicas en la nota 1 de esta tarea. |
| **6.4.11.3, a, 5** de "Identify and plan for the necessary enabling systems or services needed to support validation." | Se aplica | Se requieren participantes (compradores frecuentes, un revendedor y una persona de control de acceso), al menos un participante que use lector de pantalla, celulares Android e iOS y el entorno de pruebas con eventos simulados. |
| **6.4.11.3, b, 1** de "Define the validation procedures, each supporting one or a set of validation actions." | Se aplica | Cada procedimiento es un guion con la tarea que se pide al participante, el requisito que valida, los datos del evento simulado y cómo se registra el resultado (tiempo, éxito y comentarios). |
| **6.4.11.3, b, 2** de "Perform the validation procedures in the defined environment." | Se aplica | Se hace una ronda al cierre del incremento 2 (mapa, compra e ingreso, dentro de [ACT-19]) y otra en [ACT-22] con el sistema completo, incluyendo reventa. |
| **6.4.11.3, c, 1** de "Review validation results and anomalies encountered and identify follow-up actions." | Se aplica | Si el puntaje SUS o el porcentaje de éxito en el mapa no alcanza el umbral, se analiza en qué paso fallaron los participantes y se decide la acción. Si falla la accesibilidad del mapa, se activa el plan de contingencia de [RSG-08] (selector en lista por zona y fila). |
| **6.4.11.3, c, 2** de "Record incidents and problems during validation and track their resolution." | Se aplica | Cada problema se registra como issue con el escenario, el requisito afectado y la severidad, y se sigue hasta que se vuelve a validar. |
| **6.4.11.3, c, 3** de "Obtain stakeholder agreement that the software system or element meets the stakeholder needs." | Se aplica | El cliente que contrató el proyecto (Eventos y Entretenimiento de Colombia S.A.S., ver [[08b-Contrato]]) revisa los resultados de cada ronda y firma su conformidad. Un organizador de eventos participa en las rondas como usuario, pero no firma. La conformidad final es requisito para el acta de cierre de [ACT-24]. |
| **6.4.11.3, c, 4** de "Maintain traceability of the validated system elements." | Se aplica | Cada resultado queda vinculado con la versión validada, el escenario y el requisito ([RNF-06], [RNF-07] o [RNF-13]). |

Se tomó como referencia el PDF *2017 ISO IEC IEEE 12207 Software life cycle processes.pdf*. Las citas de la tabla se tomaron de la cláusula 6.4.11.3, "Activities and tasks", págs. 90–92.

## 3. Caracterización según CMMI

Se selecciona el área de proceso **Validación (VA)**, que "está enfocada en demostrar si el producto (o sus componentes) satisface las necesidades de uso en el ambiente deseado". En TicketGo el ambiente deseado es un celular, en una venta con mucha demanda o en la puerta de un evento.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1** - "Preparar la Validación" | Se aplica | Antes de cada ronda se definen qué se valida, con quién y con qué criterio. |
| **SP 1.1** - "Seleccionar Productos para Validación" | Se aplica | Incremento 2: mapa de asientos, flujo de compra y lectura del QR en el ingreso. Incremento 3: sistema completo, incluida la reventa. La selección se basa en [RNF-06], [RNF-07], [RNF-13] y [RSG-08]. |
| **SP 1.2** - "Establecer el Ambiente de Validación" | Se aplica | Entorno de pruebas con eventos simulados, pasarela en sandbox, celulares Android e iOS y un lector de pantalla (TalkBack o VoiceOver). |
| **SP 1.3** - "Establecer Procedimientos y Criterios de Validación" | Se aplica | Guiones por escenario con el umbral de cada requisito: 90 % de éxito en menos de 30 s en el mapa, SUS de 80 o más y 100 % de pantallas principales conformes con WCAG 2.1. |
| **SG 2** - "Validar el Producto o sus Componentes" | Se aplica | Se comprueba que TicketGo es adecuado para usarse en su ambiente operativo deseado. |
| **SP 2.1** - "Realizar la Validación" | Se aplica | Se ejecutan las rondas con participantes representativos y se registran tiempo, éxito, puntaje SUS y comentarios. |
| **SP 2.2** - "Analizar los Resultados de la Validación" | Se aplica | Se comparan los resultados con los umbrales y se decide si se corrige, si se activa la contingencia de [RSG-08] o si se acepta el resultado con el cliente. |

### 3.1 Objetivo y prácticas genéricas

| Objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **GG 2** - "Institucionalizar un proceso administrado" | Se aplica | La validación se repite en dos rondas, así que necesita plan, recursos, responsables e interesados identificados. |
| **GP 2.2** - "Planificar el proceso" | Se aplica | Las rondas se programan dentro de [ACT-19] y [ACT-22], con margen para una segunda sesión si hay que corregir. |
| **GP 2.3** - "Proveer Recursos" | Se aplica | Participantes, celulares, lector de pantalla, guiones y eventos simulados. |
| **GP 2.4** - "Asignar responsabilidades" | Se aplica | Un integrante modera la sesión, otro registra los resultados y el responsable de [RSG-08] revisa la accesibilidad del mapa. |
| **GP 2.7** - "Identificar e involucrar a los interesados" | Se aplica | Es la práctica central de este proceso: compradores, revendedores, personal de ingreso y un organizador de eventos participan en las rondas como usuarios, y el cliente revisa los resultados y firma la conformidad. |
| **GP 2.8** - "Monitorear y controlar los procesos" | Se aplica | Se revisa antes del cierre de cada incremento cuántos escenarios quedaron por debajo del umbral y qué acciones siguen abiertas. |
| **GP 2.1, 2.5, 2.9 y 2.10** | No se aplican | Son prácticas de nivel organizacional que un equipo académico de 4 personas no puede sostener. La revisión cruzada del Paso 8 cubre en parte la evaluación objetiva (GP 2.9). |

Se tomó como referencia el PDF *Una Introducción a CMMI* (Axentia). Las prácticas específicas se tomaron del área "Validación (VA)", pág. 29. El objetivo y las prácticas genéricas se tomaron de la sección "Objetivos y Prácticas Genéricas", pág. 12.

## 4. Narrativa de implementación consolidada

Al empezar el incremento 2, el equipo define la estrategia de validación (6.4.11.3 a.1): el alcance son los escenarios de compra con mapa de asientos, reventa e ingreso con QR (i); se acepta que no se puede validar con un evento real y que las rondas serán de 8 a 10 participantes con eventos simulados (ii); y se prioriza el mapa de asientos porque concentra [RSG-08] y [RNF-13] (iii). Con esto se seleccionan los productos a validar (SP 1.1) y se planean las rondas dentro de [ACT-19] y [ACT-22] (GP 2.2). Los participantes se eligen entre compradores frecuentes, un revendedor, una persona de control de acceso y al menos una persona que use lector de pantalla (6.4.11.3 a.5; GP 2.7), y se prepara el entorno con celulares Android e iOS, pasarela en sandbox y eventos simulados (SP 1.2; GP 2.3).

Por ejemplo, para el mapa de asientos se escribe un guion (6.4.11.3 b.1): el propósito es comprobar que el usuario elige asiento sin ayuda, la condición es un evento simulado de 500 asientos con el 30 % ocupado, y el criterio es que al menos el 90 % lo logre en menos de 30 segundos (6.4.11.3 a.3; SP 1.3). Los métodos son la prueba de usabilidad con tiempo, el cuestionario SUS al final de la sesión y una revisión WCAG 2.1 con lector de pantalla y teclado (6.4.11.3 a.4). Un integrante modera, otro registra y el responsable de [RSG-08] revisa la accesibilidad (GP 2.4). Se ejecuta la ronda en el entorno definido (6.4.11.3 b.2; SP 2.1).

Supongamos que solo el 80 % elige asiento a tiempo y que el lector de pantalla no anuncia qué asientos están ocupados. El equipo analiza el resultado (6.4.11.3 c.1; SP 2.2), registra cada problema como issue con su escenario y severidad (6.4.11.3 c.2) y activa la contingencia de [RSG-08]: el selector en lista por zona y fila pasa a ser el flujo principal mientras se corrige el mapa. Como la línea base de requisitos ya está cerrada, la vista en lista entra como solicitud de cambio y no como requisito nuevo (6.4.11.3 a.2, adaptada). Antes del cierre del incremento se revisa qué escenarios siguen por debajo del umbral (GP 2.8) y se repite la ronda. Cada resultado queda vinculado con la versión validada y el requisito ([RNF-06], [RNF-07] o [RNF-13]) (6.4.11.3 c.4). En [ACT-22] se hace la ronda final con el sistema completo, y el cliente revisa los resultados y firma su conformidad (6.4.11.3 c.3), que es la condición para firmar el acta de cierre en [ACT-24].