### Paso 8.2 — Plan de Gestión del Proyecto (PMP)

#### Portada y control del documento (Front Matter — ISO/IEC/IEEE 16326:2009, Cláusula 5)

* **Proyecto:** TicketGo — Plataforma Móvil de Venta y Reventa Segura de Entradas.
* **Identificador y versión:** `PMP-TICKETGO-v1.0` (Línea base inicial — Entrega 1).
* **Fecha de emisión:** 2026-12-09.
* **Organización emisora / Equipo ejecutor:** Grupo 08 (`@darestrepob-hash`, `@Distorssion`, `@Fuladev`, `@Davidr030`).
* **Aprobación:** Revisado mediante control cruzado interno por el equipo ejecutor y sujeto a aceptación formal del cliente/licitante en la sustentación de Entrega 1.

##### Historial de cambios (Change history)

| Versión | Fecha | Apartados modificados | Descripción del cambio |
| --- | --- | --- | --- |
| 1.0 | 2026-12-09 | Front matter, Cláusulas 1 a 9 y Anexos | Consolidación de la línea base inicial del PMP conforme a ISO/IEC/IEEE 16326:2009 y alineación contractual |
| 2.0 | — | — | Actualización prevista para la Entrega 2 (métricas SQA y mejora continua) |

##### Prefacio (Preface)
Este Plan de Gestión del Proyecto (PMP) consolida los artefactos de ingeniería de requisitos, procesos, alcance, riesgos, estimación, cronograma y presupuesto desarrollados en los Pasos 1 a 7 para la construcción de **TicketGo**. Está dirigido al equipo de desarrollo (como línea base operativa y de control) y al cliente/licitante (como respaldo técnico y de gestión del contrato [[08b-Contrato]]).

##### Tabla de contenido resumida (Table of contents)
* **Cláusula 1:** Visión general del proyecto (`1.1` Resumen del proyecto: `1.1.1` Propósito, alcance y objetivos; `1.1.2` Supuestos y restricciones; `1.1.3` Entregables; `1.1.4` Resumen de cronograma y presupuesto; `1.2` Evolución del plan).
* **Cláusula 2:** Referencias.
* **Cláusula 3:** Definiciones.
* **Cláusula 4:** Contexto del proyecto (`4.1` a `4.6`).
* **Cláusula 5:** Planificación del proyecto (`5.1` Iniciación del proyecto; `5.2` Planes de trabajo del proyecto).
* **Cláusula 6:** Evaluación y control del proyecto (`6.1` a `6.7`).
* **Cláusula 7:** Entrega del producto.
* **Cláusula 8:** Planes de procesos de apoyo (`8.1` a `8.9`).
* **Cláusula 9:** Planes adicionales.
* **Materia final (End matter):** Anexos e Índice.

*(Nota sobre listas de figuras y tablas: Este documento sintetiza las vistas y diagramas alojados en la Wiki y en GitHub Projects; las tablas resumen de control, organización y finanzas se integran en las cláusulas 4, 5 y 6, y los diagramas gráficos se referencian en los Anexos).*

---

#### 1. Visión general del proyecto (*Project overview*)

##### 1.1 Resumen del proyecto (*Project summary*)
**TicketGo** es una aplicación móvil diseñada para simplificar y asegurar la compra, gestión y reventa de entradas para conciertos, teatro, cine y eventos deportivos. Resuelve las filas presenciales, la falta de transparencia en la disponibilidad de asientos y el fraude por duplicación de boletas mediante mapas interactivos de localidades, bloqueo temporal de 10 minutos sin doble venta, pago por pasarela externa, acceso con código QR dinámico y un mercado de reventa entre usuarios (C2C) con verificación de propiedad e invalidación automática del QR anterior.

El proyecto es ejecutado por **4 desarrolladores** bajo un ciclo de vida **incremental en tres etapas** con duración esperada de **25 semanas** (**113,1 días hábiles** PERT, dentro del límite contractual de **6 meses** / **26 semanas** / 122 días hábiles) y un presupuesto total autorizado de **$182.280.000 COP**.

###### 1.1.1 Propósito, alcance y objetivos (*Purpose, scope and objectives*)
* **Propósito:** Establecer la línea base técnica, administrativa y de control para ejecutar TicketGo cumpliendo los compromisos ofertados en la licitación.
* **Objetivos:** Entregar los **10 módulos** (`MOD-00` a `MOD-09`), compuestos por **35 Requisitos Funcionales (RF)** y **17 Requisitos No Funcionales (RNF)**, dentro del plazo máximo de **6 meses**, respetando el presupuesto con reservas y cumpliendo los umbrales técnicos de calidad definidos (carga < 3 s, respuesta < 2 s, 95 % de transacciones exitosas en primer intento, cero doble venta bajo carga de prueba acordada, disponibilidad del 99,9 % en ventana controlada de pico, escalabilidad del 200 %, cifrado SSL, 2FA y accesibilidad WCAG 2.1). Las metas comerciales posteriores al lanzamiento (mínimo 100.000 usuarios registrados en el primer año y satisfacción ≥ 90 %) corresponden a objetivos de negocio del cliente.
* **Dentro del alcance:** Diseño, implementación, integración, verificación y validación de `MOD-00` a `MOD-09` (incluidas las extensiones del equipo: reserva temporal de 10 minutos, mapa interactivo de asientos, verificación de propiedad en reventa con regeneración de QR y recuperación de contraseña), documentación de gestión (PMP y Contrato), manuales técnicos y de usuario (`ACT-23`), **soporte inicial post-entrega desde el 13/07/2027 hasta el 30/07/2027 con un tope máximo de 108 horas-persona** (`ACT-24`), y **garantía técnica de 60 días calendario** contados a partir de la aceptación del Acta de Cierre o hasta agotar un **tope máximo de 100 horas-persona (lo que ocurra primero)** para defectos imputables al código entregado.
* **Fuera del alcance (Exclusiones):** Comparación de precios con otras plataformas, cobro de comisiones por transacción dentro de la aplicación, gestión de reembolsos o cancelaciones de entradas y mantenimiento evolutivo posterior al vencimiento del soporte inicial.

*Para profundizar, consultar [[01-Extension-Modelo-Verbal]], [[04b-Declaracion-Alcance]] y la vista **Registro de Requisitos** en GitHub Projects.*

###### 1.1.2 Supuestos y restricciones (*Assumptions and constraints*)
* **Restricciones y reserva real:** Plazo máximo de **6 meses** (**26 semanas** calendario / 122 días hábiles en Colombia). Cronograma base: del **01/02/2027** al **30/07/2027** (fecha límite máxima base para la entrega técnica, tras descontar 8 festivos oficiales en Colombia), con ejecución técnica planificada en **25 semanas** (**113,1 días hábiles** PERT, finalizando operaciones técnicas el 19/07/2027) y **8,9 días hábiles** de margen nominal (8,92 días según PERT; 0,9 días del 19/07 más 8 días hábiles del 21/07 al 30/07/2027). Considerando los 5 días hábiles de revisión final tras `ACT-22` (del 13/07 al 21/07/2027, saltando el festivo del 20/07), la reserva efectiva de contingencia para retrasos en ruta crítica es de **aproximadamente 7 días hábiles**. Si el anticipo se paga tarde por causa imputable al cliente, las fechas del cronograma y la fecha límite máxima del 30/07/2027 se desplazan el mismo número de días hábiles (los retrasos imputables al proveedor no desplazan esa fecha límite). Asimismo, si por mora del cliente en pagos posteriores EL PROVEEDOR suspende la ejecución conforme al contrato, los plazos de entrega y la fecha límite máxima vigente se ampliarán por el tiempo que dure la suspensión. Si se consume parte de la reserva por causas imputables al proveedor, el soporte inicial mantiene como fecha límite improrrogable la fecha límite máxima vigente. Equipo fijo de **4 desarrolladores** y pila tecnológica en **JavaScript, Python, SQL y nube**.
* **Supuestos:** El presupuesto cubre alojamiento en la nube, correo/notificaciones, monitoreo/copias y dominio/SSL durante los **6 meses** de ejecución ($3.600.000 COP); el cliente aporta las cuentas comerciales activas de la pasarela de pagos (asumiendo sus comisiones transaccionales y cumplimiento PCI-DSS de tarjetas) y recibe la transferencia de titularidad y facturación de los servicios cloud al aceptarse el **Acta de Cierre** o, en todo caso, automáticamente a partir del **31/07/2027** (fecha base; o el día hábil siguiente a la fecha límite máxima vigente si esta se desplazó por mora en el anticipo), **en todos los casos** (si el Acta se firma antes, la transferencia ocurre en esa fecha). El cliente dispone de **5 días hábiles** de revisión por hito (`H3`, `H4`, `H5`) bajo regla de **aceptación tácita**; en `H3` y `H4` dicha revisión transcurre **en paralelo** con el incremento siguiente sin bloquear la ruta crítica.

*Para profundizar, consultar [[02e-Requisitos-Interfaz]] y [[04b-Declaracion-Alcance]].*

###### 1.1.3 Entregables del proyecto (*Project deliverables*)
1. **Artefactos de gestión y fundamentos técnicos (`H1` y `H2`):** Contrato firmado (01/02/2027) y aprobación de la línea base del PMP v1.0 (`H1` — 08/02/2027), línea base de requisitos (`MOD-00` a `MOD-09`), arquitectura del sistema, entornos configurados y módulo transversal `MOD-00` (`H2` — 26/02/2027).
2. **Incremento 1 (`H3` — Gestión de cuentas, eventos y administración, 15/04/2027):** Módulos `MOD-01` (cuentas y 2FA), `MOD-02` (gestión de eventos y mapas de asientos) y `MOD-03` (administración de la plataforma) — **13 RF**.
3. **Incremento 2 (`H4` — Compra primaria y control de acceso, 08/06/2027):** Módulos `MOD-04` (búsqueda y consulta), `MOD-05` (reserva temporal de 10 minutos sin doble venta), `MOD-06` (compras y pagos con pasarela) y `MOD-07` (generación y validación de QR en puerta) — **14 RF**.
4. **Incremento 3 y Cierre (`H5` — Mercado secundario, notificaciones y soporte, entrega técnica base 13/07/2027, límite máximo base 30/07/2027):** Módulos `MOD-08` (reventa C2C con verificación de propiedad e invalidación de QR anterior) y `MOD-09` (calificaciones y notificaciones) — **8 RF**, pruebas de carga y aceptación integral (`ACT-22`), manuales técnicos y de usuario (`ACT-23`) y soporte inicial (`ACT-24`, tope 108 h). La fecha límite máxima se desplaza solo si hay mora en el anticipo imputable al cliente (misma regla de 1.1.2).

*Para la estructura jerárquica completa, consultar la EDT/WBS en [[04b-Declaracion-Alcance]].*

###### 1.1.4 Resumen de cronograma y presupuesto (*Schedule and budget summary*)
* **Cronograma:** Compuesto por **24 actividades** (`ACT-01` a `ACT-24`) agrupadas en **5 hitos** (`H1` a `H5`) a lo largo de **25 semanas** (**113,1 días hábiles** esperados PERT, del 01/02/2027 al 19/07/2027), dejando **8,9 días hábiles** de margen nominal (8,92 días según PERT) frente al plazo contractual base de **6 meses** (**26 semanas** / 122 días hábiles). La ruta crítica consta de **16 actividades** con holgura cero/prácticamente cero (`ACT-01`, `ACT-02`, `ACT-07`, `ACT-08`, `ACT-10`, `ACT-11`, `ACT-14`, `ACT-16`, `ACT-17`, `ACT-18`, `ACT-19`, `ACT-20`, `ACT-21`, `ACT-22`, `ACT-23` y `ACT-24`).
* **Presupuesto y pagos:** Costo laboral de **$152.080.000 COP** (3.802 horas × $40.000 COP/h) + infraestructura y servicios externos por 6 meses de **$3.600.000 COP** = **costo base de $155.680.000 COP** + reserva de contingencia de **$17.920.000 COP** = **línea base de costos de $173.600.000 COP** + reserva de gestión del 5 % (**$8.680.000 COP**) = **presupuesto total de $182.280.000 COP** (antes de IVA), distribuido semanalmente en una Curva S. Los pagos del cliente se estructuran en cuatro desembolsos: **30 % anticipo ($54.684.000 COP)** a la firma del contrato, **25 % ($45.570.000 COP)** tras `H3`, **25 % ($45.570.000 COP)** tras `H4` y **20 % ($36.456.000 COP)** tras `H5`, conforme a [[08b-Contrato]].

*Para profundizar, consultar [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] y la vista **Roadmap** en GitHub Projects.*

##### 1.2 Evolución del plan (*Evolution of the plan*)
Este PMP constituye la **versión 1.0 (línea base inicial)**. Toda actualización programada (al cierre de cada incremento o en la Entrega 2) o no programada (por solicitudes de cambio aprobadas o activación de reservas) será sometida a revisión cruzada del equipo, versionada en el historial de Git de la Wiki y registrada en la tabla *Historial de cambios* al inicio de este documento.

---

#### 2. Referencias (*References*)

* **Normativa externa:**
  * ISO/IEC/IEEE 16326:2009 — *Systems and software engineering — Life cycle processes — Project management*.
  * ISO/IEC/IEEE 12207:2017 — *Systems and software engineering — Software life cycle processes*.
  * CMMI-DEV v1.3 — *CMMI for Development*.
  * ISO/IEC 25010:2011, ISO/IEC 25022:2016 e ISO/IEC 25023:2016 — *Systems and software Quality Requirements and Evaluation (SQuaRE)*.
  * IIBA — *BABOK Guide v3*.
  * W3C — *Web Content Accessibility Guidelines (WCAG) 2.1*.
* **Documentos internos del repositorio (`entregas-1-2-grupo-08`):**
  * [[01-Extension-Modelo-Verbal]], [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]], [[02e-Requisitos-Interfaz]].
  * [[03a-Mapa-Procesos-Caracterizacion]] y `docs/mapa-procesos.md`.
  * [[04b-Declaracion-Alcance]] y [[04c-Modelo-Ciclo-Vida]].
  * [[05a-Intro-Gestion-Riesgos]], [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]].
  * [[07a-Aplicacion-Normativa]], [[07d-Proceso-Integración]], [[07c‐Proceso‐Verificación]] y [[07e-Proceso-Validación]].
  * [[08b-Contrato]].

---

#### 3. Definiciones (*Definitions*)

* **ACT-XX:** Identificador de actividad del cronograma asociada a paquetes de trabajo de la EDT.
* **C2C (*Consumer-to-Consumer*):** Reventa directa de entradas entre usuarios registrados dentro de TicketGo.
* **EDT / WBS:** Estructura de Desglose del Trabajo (*Work Breakdown Structure*).
* **FPA:** Análisis de Puntos de Función (*Function Point Analysis*).
* **Línea base de costos:** Suma del costo base de las actividades más la reserva de contingencia ($173.600.000 COP).
* **MOD-XX:** Identificador de módulo funcional o transversal de TicketGo.
* **PERT:** Técnica de estimación de tiempos a partir de valores optimista, probable y pesimista.
* **QR Dinámico:** Código QR único por boleta que se invalida y regenera automáticamente tras una transferencia en reventa.
* **RF / RNF:** Requisito Funcional / Requisito No Funcional.
* **RSG-XX:** Identificador de riesgo registrado en la línea base de riesgos.
* **Tailoring:** Adaptación justificada de procesos y prácticas de ISO 12207 y CMMI al contexto y tamaño de TicketGo.

---

#### 4. Contexto del proyecto (*Project context*)

##### 4.1 Modelo de procesos (*Process model*)
El proyecto adapta los procesos de **ISO/IEC/IEEE 12207:2017** en tres niveles articulados mediante un **ciclo de vida incremental en tres etapas**:
1. **Procesos estratégicos:** Suministro (`6.1.2`), Planificación del proyecto (`6.3.1`), Evaluación y control del proyecto (`6.3.2`) y Gestión de la calidad (`6.2.5`).
2. **Procesos de apoyo:** Gestión de riesgos (`6.3.4`), Gestión de configuración (`6.3.5`), Aseguramiento de calidad (`6.3.8`), Verificación (`6.4.9`) y Validación (`6.4.11`). Conforme a la **Tabla I.1 de ISO/IEC/IEEE 12207:2017**, las actividades de resolución de problemas (antiguo proceso `7.2.8` de 2008) quedan cubiertas dentro de los resultados de `6.3.2` (*Project Assessment and Control*) y `6.3.8` (*Quality Assurance*, resultados `6.3.8.2.e` y `6.3.8.2.f`).
3. **Procesos clave/misionales:** Análisis del negocio o misión (`6.4.1`), Definición de necesidades y requisitos de los interesados (`6.4.2`), Definición de requisitos del sistema/software (`6.4.3`), Definición de la arquitectura (`6.4.4`), Implementación (`6.4.7`), Integración (`6.4.8`), Transición (`6.4.10`) y Operación (`6.4.12`).

*Para profundizar, consultar [[03a-Mapa-Procesos-Caracterizacion]], `docs/mapa-procesos.md` y [[04c-Modelo-Ciclo-Vida]].*

##### 4.2 Plan de mejora de procesos (*Process improvement plan*)
* **Brecha declarada:** La definición formal de un plan organizacional de mejora continua de procesos (ciclo PDCA sobre KPI de procesos y prácticas de mejora continua) queda fuera del alcance de la Entrega 1 y será abordada en la **Entrega 2** (`E2-04a` y `E2-05a`).

##### 4.3 Plan de infraestructura (*Infrastructure plan*)
* **Entorno de ingeniería y gestión:** Repositorio centralizado en **GitHub** (documentación, Wiki, Issues, GitHub Projects y GitHub Actions) para control de versiones y trazabilidad.
* **Infraestructura técnica de desarrollo, pruebas y producción:** En `ACT-09` se configuran los ambientes aislados sobre servicios en la nube (JavaScript, Python y SQL), presupuestados por los **6 meses** del proyecto en **$3.600.000 COP** ($2.400.000 COP hosting en la nube, $600.000 COP correo y notificaciones, $480.000 COP monitoreo y copias de seguridad, y $120.000 COP dominio y certificado SSL), complementados con entornos *sandbox* de la pasarela de pagos y herramientas *open source* de pruebas de carga y seguridad.
* **Brecha declarada:** No se incluye aprovisionamiento de hardware físico propio ni administración operativa de infraestructura posterior a la transferencia de entornos al cierre contractual (`31/07/2027`).

##### 4.4 Métodos, herramientas y técnicas (*Methods, tools and techniques*)
* **Requisitos:** Elicitación bajo **BABOK v3**, especificación en historias de usuario con criterios de aceptación y métricas cuantitativas para RNF.
* **Estimación y programación:** **FPA** (302,5 PF ajustados, equivalentes a **3.993 horas** paramétricas: 3.630 h técnicas + 363 h de gestión) y **Planning Poker** (esfuerzo por RF), consolidando **3.802 horas probables** totales (3.543 h técnicas promediadas con Planning Poker + 259 h de gestión continua en `ACT-03` a `ACT-06`) como base oficial del cronograma y presupuesto; **PERT** (**113,1 días hábiles** esperados frente a **122 días hábiles** disponibles tras descontar 8 festivos oficiales en Colombia) y **CPM** (16 actividades críticas y 8,9 días hábiles de margen nominal —8,92 según PERT— / ~7 días hábiles efectivos de contingencia al descontar la ventana de 5 días hábiles de revisión/aceptación).
* **Construcción y verificación:** Desarrollo incremental, control de versiones en Git, revisión cruzada entre pares, pruebas de carga/concurrencia (prevención de doble venta) y pruebas de seguridad/accesibilidad (WCAG 2.1).

##### 4.5 Plan de aceptación del producto (*Product acceptance plan*)
La aceptación se realiza por etapas al cierre de cada incremento (`ACT-14` en `H3`, `ACT-19` en `H4` y `ACT-22` en `H5`) mediante actas formales de verificación y validación. Cada entrega exige el 100 % de los criterios de aceptación de sus RF y el cumplimiento de los RNF asociados bajo el protocolo de pruebas acordado antes de `H4`. El cliente dispone de **5 días hábiles** para emitir aceptación o reportar no conformidades objetivas (con hasta 3 días hábiles de subsanación y 2 días hábiles de segunda revisión), aplicando **aceptación tácita** en caso de silencio y ejecutándose las revisiones de `H3` y `H4` **en paralelo** con el incremento siguiente.

*Para profundizar, consultar [[07c‐Proceso‐Verificación]], [[07e-Proceso-Validación]] y la Cláusula Cuarta de [[08b-Contrato]].*

##### 4.6 Organización del proyecto (*Project organization*)

###### 4.6.1 Interfaces externas (*External interfaces*)
Se articulan con el cliente/licitante (validación de requisitos, actas de incremento en el plazo de **5 días hábiles** y provisión de cuentas comerciales de pasarela de pagos) y con los proveedores externos de pasarela de pagos, alojamiento en la nube y mensajería.

###### 4.6.2 Interfaces internas (*Internal interfaces*)
El equipo está conformado por **4 integrantes** con roles técnicos compartidos y comunicación interna mediante GitHub (Issues, Wiki, Projects y revisión cruzada entre pares). No existen subcontratistas; la coordinación interna cubre desarrollo, integración, verificación, validación y gestión.

###### 4.6.3 Autoridades y responsabilidades (*Authorities and responsibilities*)
Roles y liderazgo explícito sobre los **5 ejercicios de tailoring normativo** exigidos en la guía del curso:
* **`@darestrepob-hash`:** Líder de Gestión de Riesgos (Paso 5 — [[05a-Intro-Gestion-Riesgos]]) y responsable de riesgos técnicos y de concurrencia.
* **`@Distorssion`:** Líder de Estimación, Cronograma y Presupuesto (Paso 6 — [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]]).
* **`@Fuladev`:** Líder de Caracterización Normativa de **Integración** (Paso 7 — [[07d-Proceso-Integración]]) y **Verificación** (Paso 7 — [[07c‐Proceso‐Verificación]]).
* **`@Davidr030`:** Líder de Caracterización Normativa de **Validación** (Paso 7 — [[07e-Proceso-Validación]]) y coordinador de revisión cruzada de entregables.

*Para verificar la matriz completa de roles y actores, consultar [[Home]] y [[02b-Actores]].*

---

#### 5. Planificación del proyecto (*Project planning*)

##### 5.1 Iniciación del proyecto (*Project initiation*)
* **5.1.1 Plan de estimación:** Se aplica **FPA** y **Planning Poker** para obtener estimaciones optimista, probable y pesimista de esfuerzo en horas (**3.802 horas probables** en las 24 actividades), convertidas a días hábiles PERT según la capacidad efectiva del equipo; las reestimaciones se realizan al cierre de cada incremento (`H3`, `H4`).
* **5.1.2 Plan de personal:** Equipo fijo de **4 desarrolladores** durante las **25 semanas** (42 h/semana por integrante; 7,86 h/día efectivas en actividades técnicas tras descontar 259 h de gestión continua), con dedicación asignada por actividad entre 0,70 y 4,00 personas-equivalente.
* **5.1.3 Plan de adquisición de recursos:** Las herramientas de ingeniería (GitHub y suites de prueba *open source*) son de acceso abierto; los servicios en la nube, correo/notificaciones, monitoreo y dominio/SSL durante **6 meses** se financian en el presupuesto del proyecto ($3.600.000 COP).
* **5.1.4 Plan de capacitación del personal:** **Brecha declarada.** Dado que el equipo domina la pila tecnológica definida (JavaScript, Python, SQL), no se contempla un plan formal de capacitación técnica ni presupuestal en la Entrega 1.

##### 5.2 Planes de trabajo del proyecto (*Project work plans*)
* **5.2.1 Actividades de trabajo:** El alcance se desglosa en la EDT/WBS en **24 actividades** (`ACT-01` a `ACT-24`), incluidas las actividades transversales continuas de gestión de riesgos, calidad, configuración e informes (`ACT-03` a `ACT-06`).
* **5.2.2 Asignación de cronograma:** Secuenciación con precedencias, cálculo PERT y análisis de ruta crítica en **25 semanas** (**113,1 días hábiles**, del 01/02/2027 al 19/07/2027, fecha base), manteniendo **8,9 días hábiles** de margen nominal (8,92, ~7 días hábiles efectivos de contingencia al descontar la ventana de 5 días hábiles de revisión/aceptación) frente al límite contractual base de **6 meses** (**26 semanas** / 30/07/2027). Si el anticipo se paga tarde por causa imputable al cliente, las fechas y el límite máximo se desplazan el mismo número de días hábiles. El cronograma es visible en el **Roadmap** de GitHub Projects.
* **5.2.3 Asignación de recursos:** Distribución nominal de los 4 integrantes en los Issues `[ACT-XX]` y `[RSG-XX]` garantizando balance de carga y cobertura de las **16 actividades** de la ruta crítica.
* **5.2.4 Asignación de presupuesto:** Costo laboral de **$152.080.000 COP** + infraestructura de **$3.600.000 COP** = **costo base de $155.680.000 COP**, más reserva de contingencia de **$17.920.000 COP** = **línea base de costos de $173.600.000 COP**, más reserva de gestión del 5 % (**$8.680.000 COP**) = **presupuesto total de $182.280.000 COP** (antes de IVA), consolidado semanalmente en la Curva S.
* **5.2.5 Plan de adquisiciones:** **No aplica** un proceso formal de licitación de proveedores ni compra de hardware (`6.3.1.3 b) 6)` de ISO 12207), dado que el equipo contrata directamente servicios estándar en la nube presupuestados en el rubro de infraestructura ($3.600.000 COP).

*Para profundizar, consultar [[04b-Declaracion-Alcance]], [[06a-Intro-Estimacion]] y [[06b-Presupuesto-Curva-S]].*

---

#### 6. Evaluación y control del proyecto (*Project assessment and control*)

##### 6.1 Plan de gestión de requisitos (*Requirements management plan*)
Los **35 RF** y **17 RNF** se gestionan como sub-issues de los **10 módulos padre (`[MOD-XX]`)** en GitHub Issues, manteniendo trazabilidad bidireccional desde las necesidades de negocio (`02c`) hasta las actividades (`ACT-XX`) y pruebas de aceptación.

##### 6.2 Plan de control de cambios al alcance (*Scope change control plan*)
Cualquier solicitud de cambio sobre la línea base aprobada o sobre las exclusiones declaradas debe formalizarse por escrito, evaluarse en su impacto sobre las **16 actividades** de la ruta crítica (considerando la reserva efectiva de ~7 días hábiles frente al tope base de **6 meses**), esfuerzo y presupuesto, y aprobarse mediante Otrosí formal antes de ejecutarse, conforme a [[08b-Contrato]].

##### 6.3 Plan de control del cronograma (*Schedule control plan*)
Monitoreo semanal del avance de los Issues `[ACT-XX]` en el **Roadmap** de GitHub Projects frente a las fechas planificadas, priorizando las **16 actividades** con **holgura cero/prácticamente cero (ruta crítica)** y aplicando acciones correctivas tempranas ante desviaciones (riesgo `RSG-09`).

##### 6.4 Plan de control del presupuesto (*Budget control plan*)
Seguimiento semanal del gasto acumulado frente a la **Curva S** de la línea base de costos (**$173.600.000 COP**). La reserva de contingencia (**$17.920.000 COP**) solo se libera ante la activación documentada del disparador (*trigger*) de alguno de los 10 riesgos identificados, mientras que la reserva de gestión (**$8.680.000 COP**) requiere autorización formal ante imprevistos fuera de alcance previsto.

##### 6.5 Plan de aseguramiento de calidad (*Quality assurance plan*)
Control continuo (`ACT-04`) basado en el cumplimiento de los 17 RNF, revisión cruzada obligatoria entre pares antes de cerrar cualquier artefacto o incremento y aplicación de los controles definidos en los procesos críticos del Paso 7 (`07a`).

##### 6.6 Plan de gestión de subcontratistas (*Subcontractor management plans*)
* **No aplica:** El desarrollo, integración y pruebas de TicketGo son ejecutados íntegramente por los 4 integrantes del equipo sin subcontratación de terceros, por lo que no se requieren planes de selección ni gestión de subcontratistas.

##### 6.7 Plan de cierre del proyecto (*Project closeout plan*)
Se ejecuta en la ventana de cierre base entre el 13/07/2027 y el **30/07/2027** (fechas base; desplazables solo por mora en el anticipo imputable al cliente, en el mismo número de días hábiles): tras la entrega técnica en `ACT-22` (13/07/2027 base) y los manuales (`ACT-23`), corre el soporte inicial (`ACT-24`, tope **108 horas-persona** hasta la fecha límite máxima vigente) y el plazo de **5 días hábiles** de aceptación del cliente (hasta el 21/07/2027 base), procediendo a la suscripción (expresa o tácita) del **Acta de Cierre (`H5`)** y la transferencia de titularidad de los entornos cloud conforme a [[08b-Contrato]]. La transferencia de titularidad/facturación cloud ocurre al aceptarse el Acta o, en todo caso, automáticamente desde el 31/07/2027 (fecha base, o día hábil siguiente al límite vigente) en todos los casos; si el Acta se firma antes, la transferencia ocurre en esa fecha. A partir de la aceptación del Acta de Cierre inicia la **garantía técnica de 60 días calendario** o **100 horas-persona (lo que ocurra primero)** como bolsa independiente del soporte inicial.
* **Brecha declarada:** No se incluye un plan administrativo de liquidación de activos físicos ni de operación continua posterior al cierre contractual.

---

#### 7. Entrega del producto (*Product delivery*)

La entrega de TicketGo se realiza de forma incremental en tres hitos (`H3`, `H4` y `H5`) sobre entornos de pruebas y producción en la nube, culminando con la entrega técnica máxima base el **30 de julio de 2027** (fecha desplazable solo por mora en el anticipo imputable al cliente, en el mismo número de días hábiles), manuales de operación y usuario (`ACT-23`), soporte inicial (`ACT-24`, tope 108 h), licencia provisional de uso hasta el pago del 100 % y posterior cesión de derechos patrimoniales, y garantía técnica independiente de **60 días calendario** o **100 horas-persona (lo que ocurra primero)** bajo las condiciones estipuladas en [[08b-Contrato]]. La titularidad/facturación cloud se transfiere al aceptarse el Acta o, en todo caso, desde el 31/07/2027 (fecha base o día hábil siguiente al límite vigente) en todos los casos.

---

#### 8. Planes de procesos de apoyo (*Supporting process plans*)

##### 8.1 Supervisión del proyecto y entorno de trabajo (*Project supervision and work environment*)
La coordinación diaria y semanal se gestiona en GitHub Projects (*Registro de Requisitos*, *Registro de Riesgos* y *Roadmap*) y mediante los informes periódicos de avance (`ACT-06`), asegurando visibilidad compartida y resolución temprana de bloqueos entre los 4 integrantes.

##### 8.2 Gestión de decisiones (*Decision management*)
Las decisiones relevantes (extensión del modelo verbal, selección del ciclo de vida incremental y priorización de procesos críticos por Pareto) se documentan con su justificación en la Wiki y se validan mediante revisión cruzada del equipo.

##### 8.3 Gestión de riesgos (*Risk management*)
Se aplica el proceso adaptado de **ISO 12207 (6.3.4)** y **CMMI RSKM**, evaluando la exposición mediante **Probabilidad × Impacto** (escala 1 a 5). Se gestionan **10 riesgos del dominio (`[RSG-01]` a `[RSG-10]`)** con responsable asignado en GitHub Issues: doble venta de asientos (`RSG-01`), caída de pasarela de pagos (`RSG-02`), compromiso de cuentas (`RSG-03`), fraude/duplicación de QR (`RSG-04`), degradación de respuesta (`RSG-05`), saturación en horas pico (`RSG-06`), fallos en notificaciones (`RSG-07`), incumplimiento WCAG 2.1 (`RSG-08`), desviación de cronograma (`RSG-09`) y demoras en la aceptación del cliente (`RSG-10`).

*Para profundizar, consultar [[05a-Intro-Gestion-Riesgos]] y la vista **Registro de Riesgos** en GitHub Projects.*

##### 8.4 Gestión de configuración (*Configuration management*)
Control de versiones en Git (`ACT-05`) sobre todos los artefactos del repositorio y la Wiki, con mensajes de *commit* descriptivos, trazabilidad por autor y control formal de líneas base de requisitos, riesgos, cronograma y presupuesto.

##### 8.5 Gestión de la información (*Information management*)
Centralización en GitHub (documentación narrativa en la Wiki indexada en `_Sidebar.md` y registros operativos estructurados en Issues y Projects):
* **8.5.1 Documentación:** Elaboración y control de los artefactos exigidos en los Pasos 1 a 8 y de los manuales finales (`ACT-23`).
* **8.5.2 Comunicación y publicidad:** **Brecha declarada.** No se incluye un plan de difusión comercial o marketing externo; la comunicación se restringe a la coordinación interna en GitHub y a las actas formales de revisión con el cliente.

##### 8.6 Aseguramiento de calidad (*Quality assurance*)
Auditoría interna continua (`ACT-04`) de adherencia a plantillas, estándares normativos y criterios de aceptación mediante revisión cruzada entre pares antes de cada cierre de hito.

##### 8.7 Medición (*Measurement*)
En la Entrega 1 se establecen las métricas de tamaño (**FPA**), esfuerzo (**Planning Poker**), tiempo (**PERT**), costo (**Curva S**) y los umbrales cuantitativos de los **17 RNF**.
* **Brecha declarada:** El plan completo de medición de calidad de producto y calidad en uso bajo **ISO/IEC 25010:2011**, **ISO/IEC 25023:2016** e **ISO/IEC 25022:2016** (con enfoque GQM) corresponde a la **Entrega 2** (`E2-01a` a `E2-03b`).

##### 8.8 Revisiones y auditorías (*Reviews and audits*)
Comprende la **revisión cruzada interna** obligatoria de todos los artefactos de la Wiki e Issues entre integrantes del equipo y las **revisiones formales de hito** (`H3`, `H4` y `H5`) junto con el cliente para autorizar el avance de etapa.

##### 8.9 Verificación y validación (*Verification and validation*)
Seleccionados junto con *Integración* (`6.4.8`) como los 3 procesos críticos del Paso 7:
* **Verificación (`6.4.9` / CMMI VER):** Pruebas unitarias, de integración con pasarela/correo, de concurrencia (cero doble venta en `MOD-05`) y de seguridad (invalidación de QR en `MOD-08` y 2FA en `MOD-01`).
* **Validación (`6.4.11` / CMMI VAL):** Pruebas de aceptación en condiciones operativas reales (carga en horas pico, lectura QR en puerta y accesibilidad WCAG 2.1) para confirmar la satisfacción de compradores, revendedores y organizadores.

*Para profundizar en las citas textuales y narrativas de implementación, consultar [[07d-Proceso-Integración]], [[07c‐Proceso‐Verificación]] y [[07e-Proceso-Validación]].*

---

#### 9. Planes adicionales (*Additional plans*)

* **No aplica / Brecha declarada:** Conforme al alcance contractual de la Entrega 1, no se requieren planes adicionales (tales como migración de sistemas heredados, seguridad física de instalaciones o despliegue masivo post-soporte).

---

#### Anexos e Índice (*End matter — ISO/IEC/IEEE 16326:2009, 5.10*)

* **Anexo A — Estimación de esfuerzos (FPA y Planning Poker):** Hoja de cálculo adjunta en [[06a-Intro-Estimacion]] (`TicketGo-Estimacion-FPA-PlanningPoker.xlsx`).
* **Anexo B — Cronograma PERT, Ruta Crítica y Presupuesto (Curva S):** Gráfico de Curva S, desglose semanal y hoja de cálculo adjunta (`TicketGo-Presupuesto-CurvaS.xlsx`) en [[06b-Presupuesto-Curva-S]], y diagrama de Gantt en la vista **Roadmap** de GitHub Projects.
* **Anexo C — Diagramas gráficos:** Mapa de procesos en [[03a-Mapa-Procesos-Caracterizacion]], EDT/WBS en [[04b-Declaracion-Alcance]] y Modelo Incremental en [[04c-Modelo-Ciclo-Vida]].
* **Índice de trazabilidad:** Tabla maestra de localización de todos los artefactos en [[Home]] y [[04b-Declaracion-Alcance]].