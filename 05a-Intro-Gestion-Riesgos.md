# Paso 5.1 — Introducción a la Gestión de Riesgos

> **Líder de ejercicio de tailoring:** @darestrepob-hash

---

#### 1. Introducción

##### 1.1 Propósito
Establecer el marco metodológico y normativo mediante el cual el equipo identificará, analizará, tratará y monitoreará continuamente las incertidumbres que puedan afectar los objetivos de alcance, cronograma, presupuesto y calidad de TicketGo. Este documento adapta formalmente los estándares ISO/IEC/IEEE 12207:2017 y CMMI-DEV v1.3 al contexto de una plataforma de venta y reventa de entradas desarrollada bajo un modelo incremental de tres etapas, consolidando su ejecución operativa en la vista Registro de Riesgos de GitHub Projects.

##### 1.2 Documentos que son complementarios
| Página / Artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[01-Extension-Modelo-Verbal]] | Extensión del modelo verbal | Insumo de contexto y funcionalidades extendidas (pagos, mapas de asientos, reventa C2C) |
| [[03a-Mapa-Procesos-Caracterizacion]] | Mapa de procesos | Ubica el proceso de gestión de riesgos dentro del ciclo de vida del proyecto |
| [[04b-Declaracion-Alcance]] | Alcance, restricciones y EDT/WBS | Delimita los paquetes de trabajo y exclusiones sobre los que se acotan los riesgos |
| [[04c-Modelo-Ciclo-Vida]] | Modelo incremental (3 incrementos) | Define los hitos de verificación con el cliente y la cadencia de monitoreo de riesgos |
| Issues (`label:riesgo`) + vista Registro de Riesgos | Riesgos identificados (`[RSG-XX]`) | Resultado operativo y línea base viva de riesgos del proyecto |

---

#### 2. Tailoring ISO/IEC/IEEE 12207:2017

A continuación se documenta la adaptación de la cláusula 6.3.4 Risk Management process (perteneciente a *6.3 Technical Management processes*), incluyendo la cita textual íntegra de cada actividad y tarea aplicable al proyecto:

| Cláusula / Actividad / Tarea (Cita textual) | Decisión | Justificación en TicketGo |
|---|---|---|
| 6.3.4.3 a) Plan risk management: *"1) Define the risk management strategy. 2) Define and record the context of the Risk Management process."* | Aplica | Se formaliza en este documento (`05a`), estableciendo las categorías de riesgo, las escalas comunes de evaluación y los límites acotados al alcance del Paso 4. |
| 6.3.4.3 b) Manage the risk profile: *"1) Define and record the risk thresholds and conditions under which a level of risk may be accepted. 2) Establish and maintain a risk profile. 3) Periodically provide the relevant risk profile to stakeholders based upon their needs."* | Aplica | Se establecen umbrales de tolerancia mediante la matriz Probabilidad × Impacto y se mantiene actualizado el perfil de riesgos en la vista Registro de Riesgos del Project para revisión en cada incremento. |
| 6.3.4.3 c) Analyze risks: *"1) Identify risks in the categories described in the risk management context. 2) Estimate the likelihood of occurrence and consequences of each identified risk. 3) Evaluate each risk against its risk thresholds. 4) For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures."* | Aplica | Cada riesgo del dominio (concurrencia en reserva de asientos, pasarela de pago, fraude en reventa C2C) se redacta en formato condición–consecuencia en un Issue `[RSG-XX]`, se estima cualitativamente y se le define estrategia y plan de acción. |
| 6.3.4.3 d) Treat risks: *"1) Identify recommended alternatives for risk treatment. 2) Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable. 3) When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed. 4) Once a risk treatment is selected, coordinate management action."* | Aplica / Parcial | En la Entrega 1 se seleccionan y documentan las alternativas de tratamiento (mitigar, transferir, evitar o aceptar) y sus disparadores; su implementación técnica y coordinación operativa se ejecutan durante la fase base común y los tres incrementos. |
| 6.3.4.3 e) Monitor risks: *"1) Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed. 2) Implement and monitor measures to evaluate the effectiveness of risk treatments. 3) Continually monitor for the emergence of new risks and sources throughout the life cycle."* | Aplica / Parcial | Se adopta el esquema de monitoreo continuo mediante estados en GitHub Issues, realizando auditorías obligatorias al cierre de la base común y al finalizar cada uno de los tres incrementos. |

---

#### 3. Tailoring CMMI-DEV v1.3 (Risk Management — RSKM)

##### 3.1 Objetivos y Prácticas Específicas (SG / SP)
| Objetivo / Práctica específica (Cita textual) | Decisión | Justificación en TicketGo |
|---|---|---|
| SG 1 Prepare for Risk Management: *"Preparation for risk management is conducted."* | Aplica | Se establece la infraestructura de gestión (plantilla de Issues, etiquetas, vista en Project y criterios comunes) antes de iniciar la construcción de los incrementos. |
| SP 1.1 Determine Risk Sources and Categories: *"Determine risk sources and categories."* | Aplica | Se definen cuatro categorías alineadas a la EDT: Técnicos/Arquitectura, Seguridad e Integraciones Externas (pagos y notificaciones), Alcance/Requisitos y Gestión/Equipo. |
| SP 1.2 Define Risk Parameters: *"Define parameters used to analyze and categorize risks and to control the risk management effort."* | Aplica | Se adoptan escalas numéricas de 1 a 5 para probabilidad e impacto y umbrales de exposición (Bajo, Medio, Alto) para evitar ambigüedades entre los integrantes. |
| SP 1.3 Establish a Risk Management Strategy: *"Establish and maintain the strategy to be used for risk management."* | Aplica | Queda documentada en la Sección 4 de esta página, articulando la revisión de riesgos con el ciclo incremental de tres entregas. |
| SG 2 Identify and Analyze Risks: *"Risks are identified and analyzed to determine their relative importance."* | Aplica | Permite priorizar qué riesgos críticos (como caída en horas pico de venta o fallos de pasarela) requieren mitigación temprana en la base común o Incremento 1. |
| SP 2.1 Identify Risks: *"Identify and document risks."* | Aplica | Se documenta un Issue independiente por riesgo (`[RSG-XX]`) detallando causa, condición y consecuencia acotadas a `04b-Declaracion-Alcance`. |
| SP 2.2 Evaluate, Categorize, and Prioritize Risks: *"Evaluate and categorize each identified risk using defined risk categories and parameters, and determine its relative priority."* | Aplica | Cada riesgo recibe su calificación de Probabilidad × Impacto, determinando su orden de atención en el Registro de Riesgos. |
| SG 3 Mitigate Risks: *"Risks are handled and mitigated as appropriate, to reduce adverse impacts on achieving objectives."* | Aplica / Parcial | Se planifican respuestas preventivas y de contingencia para todos los riesgos medios y altos; la ejecución de planes técnicos queda programada para los incrementos correspondientes. |
| SP 3.1 Develop Risk Mitigation Plans: *"Develop a risk mitigation plan in accordance with the risk management strategy."* | Aplica | Cada Issue `[RSG-XX]` incluye estrategia (Evitar, Transferir, Mitigar, Aceptar), plan de acción preventivo, disparador (*trigger*) y plan de contingencia. |
| SP 3.2 Implement Risk Mitigation Plans: *"Monitor the status of each risk periodically and implement the risk mitigation plan as appropriate."* | Parcial | Durante la planificación (Entrega 1) se deja establecida la línea base y los responsables; la ejecución activa y el cierre de mitigaciones ocurren en el desarrollo de los 3 incrementos. |

##### 3.2 Objetivos y Prácticas Genéricas (GG / GP — Nivel de Madurez 2)
| Objetivo / Práctica genérica (Cita textual) | Decisión | Justificación en TicketGo |
|---|---|---|
| GG 2 Institutionalize a Managed Process: *"The process is institutionalized as a managed process."* | Aplica | Garantiza que la gestión de riesgos en TicketGo sea un proceso planificado, con responsables asignados, monitoreado y trazable dentro de GitHub. |
| GP 2.1 Establish an Organizational Policy: *"Establish and maintain an organizational policy for planning and performing the process."* | Aplica | Se adopta como regla obligatoria del equipo registrar todo riesgo nuevo bajo el formato `[RSG-XX]` con `label:riesgo` y auditar los riesgos altos antes de cerrar cada incremento. |
| GP 2.2 Plan the Process: *"Establish and maintain the plan for performing the process."* | Aplica | Documentado en `05a-Intro-Gestion-Riesgos` y vinculado al Plan de Gestión del Proyecto (`08a-PMP`). |
| GP 2.3 Provide Resources: *"Provide adequate resources for performing the process, developing the work products, and providing the services of the process."* | Aplica | Se disponen las plantillas de formularios en GitHub Issues, la vista filtrada en GitHub Projects y tiempo dedicado en las ceremonias de cierre de incremento. |
| GP 2.4 Assign Responsibility: *"Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* | Aplica | El líder del Paso 5 vela por la integridad del proceso general y cada Issue `[RSG-XX]` tiene un dueño explícito mediante el campo *Assignee*. |
| GP 2.5 Train People: *"Train the people performing or supporting the process as needed."* | Aplica | Se realiza una sesión interna de socialización de esta guía (`05a`) y calibración de las escalas 1–5 entre todos los integrantes antes de levantar y puntuar los `[RSG-XX]`. |
| GP 2.6 Manage Configurations: *"Place designated work products of the process under appropriate levels of control."* | Aplica | Tanto esta página de la Wiki (mediante historial de commits) como los Issues en el Project mantienen trazabilidad de cambios y línea base. |
| GP 2.7 Identify and Involve Relevant Stakeholders: *"Identify and involve the relevant stakeholders as planned."* | Aplica | Todo el equipo participa en la identificación y revisión cruzada de riesgos, y los riesgos que afecten alcance o aceptación se revisan con el cliente al cierre de cada incremento. |
| GP 2.8 Monitor and Control the Process: *"Monitor and control the process against the plan for performing the process and take appropriate corrective action."* | Aplica | Se verifica el cumplimiento de las fechas de revisión, la actualización de estados de los Issues y la efectividad de las mitigaciones en cada incremento. |
| GP 2.9 Objectively Evaluate Adherence: *"Objectively evaluate adherence of the process and selected work products against the process description, standards, and procedures, and address noncompliance."* | Aplica | Revisión cruzada entre pares para verificar que todos los Issues `[RSG-XX]` cumplan con la plantilla (causa, efecto, escala 1–5, estrategia y plan) antes de cerrar la entrega. |
| GP 2.10 Review Status with Higher Level Management: *"Review the activities, status, and results of the process with higher-level management and resolve issues."* | Aplica / Parcial | Revisión formal del estado de los riesgos críticos y su impacto en las entregas junto con el docente/cliente en los hitos de validación de cada incremento. |

---

#### 4. Marco Metodológico del Equipo (Abordaje de Riesgos)

##### 4.1 Roles y responsabilidades
* **Líder de Gestión de Riesgos:** Responsable de mantener actualizada esta guía metodológica, velar por la calidad y consistencia de los Issues `[RSG-XX]` en la vista Registro de Riesgos y facilitar las revisiones periódicas.
* **Dueño del Riesgo (*Assignee*):** Cada riesgo identificado se asigna a un integrante del equipo en GitHub Issues, quien es responsable de vigilar su disparador (*trigger*), ejecutar las acciones preventivas y reportar cambios en su probabilidad o impacto.

##### 4.2 Escalas comunes, evaluación cualitativa y umbrales
Para garantizar criterios homogéneos entre todo el equipo, se utilizan escalas de 1 a 5 tanto para Probabilidad como para Impacto (evaluado sobre alcance, cronograma, costo o calidad):

* **Escala de Probabilidad:** `1` Muy baja (< 10 %) | `2` Baja (10–30 %) | `3` Media (31–50 %) | `4` Alta (51–75 %) | `5` Muy alta (> 75 %).
* **Escala de Impacto:** `1` Insignificante | `2` Menor (retraso leve sin afectar hito) | `3` Moderado (requiere ajuste interno en el incremento) | `4` Mayor (compromete la entrega o calidad de un incremento) | `5` Catastrófico (bloquea la operación crítica, pagos o seguridad del sistema).
* **Equivalencia con el formulario de GitHub Issues:** Para diligenciar los campos desplegables de la plantilla `Riesgo`, las puntuaciones `1–2` corresponden a **Bajo/Baja**, `3` a **Medio/Media** y `4–5` a **Alto/Alta**.
* **Nivel de Exposición (Probabilidad × Impacto) y Umbrales:**
  * **Bajo (1 – 4):** Riesgo aceptable; se monitorea de forma pasiva sin requerir planes complejos.
  * **Medio (5 – 9):** Requiere plan de mitigación preventivo y seguimiento quincenal.
  * **Alto / Crítico (10 – 25):** Supera el umbral de tolerancia; exige acción de mitigación inmediata, plan de contingencia explícito y seguimiento semanal.

##### 4.3 Estrategias de respuesta
Para cada amenaza identificada se selecciona una de las siguientes estrategias estándar:
* **Evitar:** Modificar el diseño, alcance o decisión técnica para eliminar la causa raíz del riesgo.
* **Transferir:** Trasladar la gestión o impacto financiero del riesgo a un tercero especializado (por ejemplo, delegar el procesamiento y cumplimiento PCI-DSS de tarjetas a una pasarela de pagos certificada).
* **Mitigar:** Ejecutar acciones preventivas (pruebas de carga, bloqueo temporal atómico de asientos, simuladores de API) para reducir la probabilidad de ocurrencia o el impacto antes de que el riesgo se materialice.
* **Aceptar:** Asumir el riesgo cuando su exposición es baja (1–4) o el costo de mitigación supera el impacto esperado, documentando la justificación y un plan de contingencia si aplica.

##### 4.4 Frecuencia de revisión articulada al Modelo Incremental
En coherencia con el modelo incremental en tres etapas definido en [[04c-Modelo-Ciclo-Vida]], el monitoreo del Registro de Riesgos sigue dos cadencias:
1. **Revisión por hitos de incremento:** Al cierre de la base común (antes de iniciar el Incremento 1) y al finalizar cada uno de los tres incrementos (durante la verificación y aceptación con el cliente), el equipo audita la totalidad de los riesgos activos, recalcula su exposición y registra nuevos riesgos emergentes para el siguiente bloque funcional.
2. **Seguimiento continuo:** Los riesgos de nivel Alto (10–25) se revisan semanalmente, y los de nivel Medio (5–9) cada quince días, actualizando directamente el estado y comentarios dentro de su Issue correspondiente.

---

*El Registro de Riesgos completo (causa, efecto, responsable, análisis cualitativo, estrategia y plan de acción) se lleva como Issues con `label:riesgo` — ver vista "Registro de Riesgos" en el Project.*