# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Redactar una breve introducción de cómo el equipo abordará la
estimación de esfuerzos, el cronograma y el presupuesto, mediante un
ejercicio de *tailoring* de los procesos correspondientes de la norma
de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y
prácticas específicas y genéricas del CMMI asociados a dichos procesos.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes
> del equipo realice un ejercicio completo e independiente de
> *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

### 1. Cómo abordará el equipo la estimación, el cronograma y el presupuesto

El equipo planifica TicketGo a partir de lo ya definido en el Paso 4: la declaración de alcance, la EDT y el modelo de ciclo de vida incremental. Del proceso de Planificación del Proyecto (6.3.1) de la ISO/IEC/IEEE 12207:2017 se aplica la actividad b) (planificar  la gestión  del proyecto y la gestión técnica), porque la actividad a) (definir el proyecto) se ejecutó en el Paso 4 y la actividad c) (activar el proyecto) no entra en el alcance de la entrega. Del CMMI se aplican el objetivo genérico GG 2 y el área de proceso Planificación del Proyecto (PP), con énfasis en estimar atributos y esfuerzo (SP 1.2 y SP 1.4) y en establecer el cronograma y el presupuesto (SP 2.1).

### 2. Uso y adaptación de las normas

#### 2.1 ISO/IEC/IEEE 12207:2017 - Proceso 6.3.1 Planificación del proyecto 

Propósito (6.3.1.1): «The purpose of the Project Planning process is to produce and coordinate effective and workable plans.»

| Cláusula | Cita textual | Decisión | Justificación |
| -------- | ------------ | -------- | ------------- |
| 6.3.1.3 a) 1) | «Identify the project objectives and constraints.» | Ya realizada (Paso 4) | Los objetivos y las restricciones están en 04b, secciones 1 y 2. |
| 6.3.1.3 a) 2) | «Define the project scope as established in the agreement.» | Ya realizada (Paso 4) | El alcance está en 04b, secciones 3 y 4. |
| 6.3.1.3 a) 3) | «Define and maintain a life cycle model that is comprised of stages using the defined life cycle models of the organization.» | Ya realizada (Paso 4) | El modelo incremental está en 04c. |
| 6.3.1.3 a) 4) | «Establish a work breakdown structure (WBS) based on the deliverable products or the evolving architecture of the software system.» | Ya realizada (Paso 4) | La EDT está en 04b, sección 5, y es la base de las actividades del cronograma. |
| 6.3.1.3 a) 5) | «Define and maintain the processes that will be applied on the project.» | Ya realizada (Paso 3) | Los procesos están en 03a y en este tailoring. |
| 6.3.1.3 b) 1) | «Define and maintain a project schedule based on management and technical objectives and work estimates.» | Se aplica | El cronograma se construye con las actividades derivadas de la EDT, con PERT, ruta crítica y Gantt en el Roadmap del Project. |
| 6.3.1.3 b) 2) | «Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs.» | Se aplica parcialmente | Cada incremento es un hito con fecha de entrega y criterio de cierre (verificación y aceptación); se consideran como dependencias externas la pasarela de pagos y el servicio de notificaciones. |
| 6.3.1.3 b) 3) | «Define the costs and plan a budget.» | Se aplica | Se arma el presupuesto a partir del esfuerzo estimado, con reservas de contingencia y de gestión, y se integra en una curva S. La nota de la norma indica que el presupuesto incluye «budget reserves for risk management». |
| 6.3.1.3 b) 4) | «Define roles, responsibilities, accountabilities, and authorities.» | Se aplica parcialmente | Cada actividad tiene un responsable entre los 4 integrantes; no se define una estructura organizacional más amplia. |
| 6.3.1.3 b) 5) | «Define the infrastructure and services required.» | Se aplica parcialmente | La infraestructura de trabajo ya está declarada (GitHub); solo se incluyen en el presupuesto los costos de servicios externos (pasarela de pagos, servicio de notificaciones). |
| 6.3.1.3 b) 6) | «Plan the acquisition of materials and enabling systems and services supplied from outside the project.» | No se aplica | No se planifica un proceso formal de adquisición con solicitud de ofertas ni selección de proveedores. |
| 6.3.1.3 b) 7) | «Generate and communicate a plan for project and technical management and execution, including reviews.» | No se aplica en este paso | La consolidación del plan se hace en el PMP del Paso 8. |
| 6.3.1.3 c) 1) a 3) | «Obtain approval to start the project.» / «Submit requests and obtain commitments for necessary resources to perform the project.» / «Implement project plans.» | No se aplica | Suponen la aprobación formal de inicio y el arranque de la ejecución real, fuera del alcance de esta entrega. |

#### 2.2 CMMI — Objetivo y prácticas genéricas (GG 2)

| Práctica genérica | Cita textual | Decisión | Cómo se cumple en el proyecto |
| ----------------- | ------------ | -------- | ----------------------------- |
| GP 2.1 | «Establecer políticas organizacionales» | No se aplica | No se definen políticas organizacionales por el alcance de la entrega. |
| GP 2.2 | «Planificar el proceso» | Se aplica | Este tailoring y la introducción de la sección 1, con pasos y criterio de salida. |
| GP 2.3 | «Proveer Recursos» | Se aplica | GitHub (wiki, Project con Roadmap e issues de actividad), una hoja de cálculo externa y el tiempo del equipo. |
| GP 2.4 | «Asignar responsabilidades» | Se aplica | Un integrante lidera el Paso 6; cada actividad tiene su responsable. |
| GP 2.5 | «Entrenar al personal» | No se aplica | No se planifica entrenamiento adicional. |
| GP 2.6 | «Administrar la configuración» | Se aplica | Historial de la wiki y del Project; el cronograma y el presupuesto quedan como línea base. |
| GP 2.7 | «Identificar e involucrar a los interesados» | Se aplica | Los interesados del Paso 2; el equipo completo participa en Planning Poker. |
| GP 2.8 | «Monitorear y controlar los procesos» | No se aplica | El monitoreo no se aborda en esta entrega. |
| GP 2.9 | «Evaluar adhesión objetivamente» | No se aplica | No se evalúa la adhesión de forma independiente en esta entrega. |
| GP 2.10 | «Revisar el estado con la alta gerencia» | Se aplica | Se presenta al docente/monitor, que representa al comité evaluador. |

#### 2.3 CMMI — Área de proceso Planificación del Proyecto (PP)

Propósito: «establecer y mantener el plan que será empleado para ejecutar y monitorear el proyecto».

| Objetivo / práctica | Cita textual | Aplicación |
| ------------------- | ------------ | ---------- |
| SG 1 | «Establecer estimaciones: Se realizan y mantienen estimaciones de las magnitudes del proyecto.» | Se aplica |
| SP 1.1 | «Estimar el alcance del proyecto» | Ya realizada en el Paso 4 (04b). |
| SP 1.2 | «Estimar atributos de las tareas y de los productos del proyecto» | Se aplica: tamaño funcional con FPA sobre los requisitos del Paso 2. |
| SP 1.3 | «Definir el ciclo de vida del proyecto» | Ya realizada en el Paso 4 (04c). |
| SP 1.4 | «Estimar esfuerzo y costo del proyecto» | Se aplica: FPA y Planning Poker, y conversión del esfuerzo en costo. |
| SG 2 | «Desarrollar el plan de proyecto: Se establece y mantiene un plan de proyecto que es empleado para administrar el proyecto.» | Se aplica parcialmente |
| SP 2.1 | «Establecer el cronograma y el presupuesto del proyecto» | Se aplica: hitos, actividades, PERT, ruta crítica, Gantt, reservas y curva S. |
| SP 2.2 | «Identificar los riesgos del proyecto» | Se aplica parcialmente: se toma el Registro de Riesgos del Paso 5 para dimensionar la reserva de contingencia. |
| SP 2.3 | «Planificar la administración de datos del proyecto» | No se aplica |
| SP 2.4 | «Planificar recursos necesarios para el proyecto» | Se aplica: personas y herramientas para cada actividad. |
| SP 2.5 | «Planificar la adquisición de conocimiento y habilidades» | No se aplica |
| SP 2.6 | «Planificar la participación de los interesados en el proyecto» | No se aplica |
| SP 2.7 | «Establecer el plan del proyecto» | No se aplica en este paso: se consolida en el PMP (Paso 8). |
| SG 3 | «Obtener el compromiso de los interesados acerca del plan de proyecto: Los compromisos con el plan están formalmente establecidos y son mantenidos a lo largo del proyecto.» | No se aplica: se sustituye por GP 2.10. |

**Fuentes:** ISO/IEC/IEEE 12207:2017, *Systems and software engineering — Software life cycle processes*, cláusula 6.3.1. Una Introducción a CMMI, White Paper 2006 (objetivos y prácticas genéricas y específicas, área PP).

---

## Estimación de esfuerzos (FPA + Planning Poker)

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | 302,5 PF ajustados (275 UFP × VAF 1,10) → 3.630 h técnicas + 363 h de gestión = 3.993 h (≈ 499 días-persona) | 35 transacciones (un RF = una transacción) y 12 funciones de datos (10 ILF y 2 EIF). Productividad de 12 h/PF (rango 10–15 visto en clase). Usa el 91 % de la capacidad del equipo: 4.368 h (4 personas, 42 h por semana, 26 semanas). |
| Planning Poker |  373 puntos ≈ 298 días-persona | Votaron los 4 integrantes sobre los 35 RF, en 1 a 3 rondas, con escala Fibonacci. Calibración inicial: 5 puntos ≈ 4 días-persona (0,8 días-persona por punto), porque aún no hay velocidad histórica. Los RNF no se votan: se reflejan en las 14 características del FPA y en el paquete 1.2.4 de la EDT.  |
| Cronograma | Termina el 19 de julio de 2027 (113 días hábiles, semana 25) | 24 actividades en 5 hitos; 16 están en la ruta crítica. Sobran 9 días frente al plazo de 6 meses. Está en el Roadmap del Project. |

La diferencia entre las dos técnicas es de un 40 %: el FPA parte del tamaño funcional y de un factor de productividad, y el Planning Poker del juicio del equipo y de una calibración acordada por el equipo. El cronograma se planea con el rango y se recalibrará con la velocidad real al terminar los primeros incrementos.

Si el esfuerzo real fuera como lo indica el FPA, el proyecto tardaría unos 135 días hábiles y no cumpliría el plazo, así que habrá que vigilarlo en cada incremento.

El detalle completo, con los votos por ronda y los cálculos, está en la hoja de cálculo adjunta:

[TicketGo-Estimacion-FPA-PlanningPoker.xlsx](https://github.com/user-attachments/files/35645689/TicketGo-Estimacion-FPA-PlanningPoker.xlsx)

[TicketGo-Cronograma-PERT.xlsx](https://github.com/user-attachments/files/35944540/TicketGo-Cronograma-PERT.xlsx)


---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
