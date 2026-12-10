# Paso 8.3 — Contrato de Desarrollo de Software (TicketGo)

**CONTRATO DE PRESTACIÓN DE SERVICIOS DE DESARROLLO DE SOFTWARE A LA MEDIDA N.° 001-2027**

Entre los suscritos, a saber: **EVENTOS Y ENTRETENIMIENTO DE COLOMBIA S.A.S.**, entidad legalmente constituida e identificada con NIT **901.452.819-3**, domiciliada en **Medellín, Antioquia, Colombia**, representada por **Carlos Andrés Mejía Restrepo**, quien en adelante se denominará **EL CLIENTE**, por una parte; y por la otra, **GRUPO 08 CONSULTORÍA DE SOFTWARE S.A.S.**, identificada con NIT **901.884.310-7**, conformada por **Daniel Restrepo Barrera** (`@darestrepob-hash`), **Juan Pablo Muñoz Jiménez** (`@Distorssion`), **Diego Fernando Fula Acosta** (`@Fuladev`) y **Juan David Rodríguez Bonilla** (`@Davidr030`), quien en adelante se denominará **EL PROVEEDOR**, hemos celebrado el presente Contrato de Desarrollo de Software, regido por las siguientes consideraciones y cláusulas:

**PREÁMBULO:**  
Que **EL CLIENTE** requiere una solución móvil que simplifique y asegure la compra, gestión y reventa de entradas para conciertos, teatro, cine y eventos deportivos, eliminando filas presenciales, falta de transparencia en la disponibilidad de asientos y fraudes por duplicación de boletas; y que **EL PROVEEDOR** presentó una propuesta técnica, metodológica y financiera consolidada en el Plan de Gestión del Proyecto (**`08a-PMP`**, versión 1.0), aprobada por ambas partes como línea base para la ejecución de **“TicketGo”**.

---

#### CLÁUSULA PRIMERA — OBJETO Y ALCANCE DEL CONTRATO
**EL PROVEEDOR** se obliga para con **EL CLIENTE** a diseñar, desarrollar, integrar, verificar, validar y entregar la plataforma móvil **“TicketGo”**, ejecutada bajo un ciclo de vida **incremental en tres (3) etapas**, conforme a la línea base aprobada en **`08a-PMP`** y en los registros del repositorio oficial.

1. **Alcance incluido:**
   * Implementación de los **diez (10) módulos** funcionales y transversales (`MOD-00` a `MOD-09`), integrados por **35 Requisitos Funcionales (RF)** y **17 Requisitos No Funcionales (RNF)**, incluidas las extensiones funcionales acordadas: reserva temporal de localidades por diez (10) minutos sin doble venta, mapa interactivo de asientos, verificación de propiedad en reventa C2C con invalidación inmediata del código QR anterior y flujo de recuperación de contraseña.
   * Entrega de artefactos de gestión y arquitectura (`H1` y `H2`), manuales técnicos y de usuario (`ACT-23`), despliegue en entornos de pruebas y producción en la nube, **soporte inicial post-entrega** (`ACT-24`) y **garantía técnica** en los términos de las Cláusulas Novena y Décima.
2. **Exclusiones expresas (Fuera del alcance):**
   * Quedan expresamente excluidos del objeto contractual: (a) comparación de precios con plataformas o boleterías externas; (b) cobro, retención o liquidación de comisiones comerciales por transacción dentro de la aplicación; (c) gestión financiera o operativa de reembolsos y cancelaciones de eventos/entradas; y (d) mantenimiento evolutivo, nuevas funcionalidades o administración operativa continua posterior al vencimiento del soporte inicial.
3. **Metas comerciales y operativas de EL CLIENTE:**
   * Las metas de negocio proyectadas por **EL CLIENTE** (tales como alcanzar un mínimo de 100.000 usuarios registrados en el primer año o niveles de satisfacción comercial posteriores al despliegue) constituyen objetivos empresariales propios de **EL CLIENTE** que dependen de su gestión comercial, mercadeo y operación, por lo que no constituyen obligaciones de resultado exigibles a **EL PROVEEDOR**.

---

#### CLÁUSULA SEGUNDA — PLAZO DE EJECUCIÓN, ENTREGA TÉCNICA Y PLAZO DE GRACIA
El plazo de ejecución técnica del proyecto es de **seis (6) meses calendario** (**veintiséis [26] semanas** / **122 días hábiles** en Colombia), comprendidos entre el **1 de febrero de 2027** (fecha base, o el día hábil siguiente al pago efectivo del anticipo) y el **30 de julio de 2027** como fecha límite máxima base para la **entrega técnica** del producto completo (`ACT-22` y `ACT-23`).

1. **Planificación base PERT/CPM y plazo de gracia:** Las actividades técnicas (`ACT-01` a `ACT-24`) están planificadas en **veinticinco (25) semanas** (**113,1 días hábiles** esperados PERT, culminando operaciones técnicas el **19 de julio de 2027** como fecha base). Cada hito de entrega (`H3`, `H4` y `H5`) contará con un **plazo de gracia de cinco (5) días hábiles** contados desde la fecha prevista en la tabla de hitos antes de causarse penalizaciones, sin que la entrega técnica final en `H5` exceda la fecha límite máxima vigente conforme al parágrafo de desplazamiento por anticipo.
2. **Desplazamiento por mora en el anticipo (imputable a EL CLIENTE):** Cuando el anticipo se pague con posterioridad al 1 de febrero de 2027 por causa imputable a **EL CLIENTE**, todas las fechas del cronograma —incluidos los hitos, la fecha de entrega técnica base y la fecha límite máxima del 30 de julio de 2027— se desplazarán el mismo número de días hábiles de mora. Este desplazamiento **no** aplica ante retrasos imputables a **EL PROVEEDOR**; en tal caso, la fecha límite máxima del 30 de julio de 2027 (o la vigente ya desplazada únicamente por mora de anticipo) se mantiene como tope, conforme a la Cláusula Novena.
3. **Distinción entre entrega técnica y cierre administrativo:** La fecha límite máxima vigente (30 de julio de 2027 como base) aplica exclusivamente para la **entrega técnica y puesta a disposición** del sistema completo por parte de **EL PROVEEDOR**. Si los plazos de revisión del cliente (5 días hábiles), subsanación (3 días hábiles), segunda revisión (2 días hábiles) o suscripción del Acta de Cierre Final se extienden con posterioridad a dicha fecha límite, esa extensión administrativa no constituirá mora ni retraso imputable a **EL PROVEEDOR**.
4. **Hitos de entrega:**

| Hito | Descripción del entregable | Fecha prevista de entrega | Criterio de cumplimiento |
| :--- | :--- | :---: | :--- |
| **H1** | Firma del contrato (`ACT-01`) y aprobación de la línea base inicial del PMP v1.0 (`ACT-02`) | 08/02/2027 | Contrato suscrito (01/02/2027) y PMP v1.0 aprobado como línea base; las actividades continuas (`ACT-03` a `ACT-06`) acompañan la ejecución hasta el cierre. |
| **H2** | Fundamentos técnicos (`ACT-07` a `ACT-10`): línea base de requisitos, arquitectura, entornos y módulo transversal `MOD-00` | 26/02/2027 | 17 RNF transversales arquitecturados, entornos activos y seguridad/rendimiento base de `MOD-00` verificados. |
| **H3** | **Incremento 1 (`ACT-11` a `ACT-14`):** `MOD-01` (Cuentas/2FA), `MOD-02` (Eventos/Mapas) y `MOD-03` (Admin) | 15/04/2027 | 100 % de los **13 RF** del Incremento 1 verificados y aceptados. |
| **H4** | **Incremento 2 (`ACT-15` a `ACT-19`):** `MOD-04` (Búsqueda), `MOD-05` (Reserva 10 min), `MOD-06` (Pagos) y `MOD-07` (QR) | 08/06/2027 | 100 % de los **14 RF** del Incremento 2 verificados y aceptados. |
| **H5** | **Incremento 3 y Cierre (`ACT-20` a `ACT-24`):** `MOD-08` (Reventa C2C), `MOD-09` (Alertas/Calificaciones), pruebas de carga, manuales y soporte inicial | Entrega técnica máxima el 30/07/2027 (base PERT 13/07/2027) | 100 % de los **8 RF** restantes verificados, aceptación integral y firma (expresa o tácita) del Acta de Cierre conforme a la Cláusula Cuarta. |

---

#### CLÁUSULA TERCERA — PRECIO DEL CONTRATO, FORMA DE PAGO Y MORA
El precio total fijo del presente contrato por alcance cerrado es de **CIENTO OCHENTA Y DOS MILLONES DOSCIENTOS OCHENTA MIL PESOS M/CTE ($182.280.000 COP)** **antes de IVA** (impuesto que, de causarse conforme al régimen tributario vigente en Colombia, será asumido adicionalmente por **EL CLIENTE**, aplicándose las retenciones de ley).

1. **Esquema de pagos por hitos:**
   * **Primer pago — Anticipo (30 % — $54.684.000 COP):** Pagadero dentro de los **cinco (5) días hábiles** siguientes a la firma del presente contrato, sin requerir acta técnica previa. **EL PROVEEDOR** no estará obligado a iniciar la ejecución de actividades técnicas hasta recibir efectivamente este desembolso; en caso de demora imputable a **EL CLIENTE**, las fechas del cronograma y la fecha límite máxima del 30 de julio de 2027 (fecha base) se desplazarán día hábil por día hábil, conforme a la Cláusula Segunda.
   * **Segundo pago (25 % — $45.570.000 COP):** Contra la aceptación (expresa o tácita) del **Incremento 1 (`H3`)**.
   * **Tercer pago (25 % — $45.570.000 COP):** Contra la aceptación (expresa o tácita) del **Incremento 2 (`H4`)**.
   * **Cuarto pago (20 % — $36.456.000 COP):** Contra la aceptación (expresa o tácita) del **Incremento 3 y Acta de Cierre Final (`H5`)**, entrega de manuales y transferencia de entornos.
2. **Plazo de factura, intereses de mora y suspensión:** Los pagos segundo, tercero y cuarto se desembolsarán dentro de los **diez (10) días hábiles** siguientes a la radicación de la factura respaldada por el acta de aceptación (expresa o tácita) del hito. En caso de mora en cualquier pago por parte de **EL CLIENTE**, se causarán intereses moratorios a la tasa máxima legal comercial certificada en Colombia; si la mora supera **diez (10) días hábiles**, **EL PROVEEDOR** podrá **suspender temporalmente la ejecución** del proyecto sin incurrir en incumplimiento, ampliándose automáticamente los plazos de entrega y la fecha límite máxima vigente por el tiempo que dure la suspensión, sin que ello constituya retraso imputable a **EL PROVEEDOR**.

---

#### CLÁUSULA CUARTA — VERIFICACIÓN, VALIDACIÓN Y ACEPTACIÓN (MITIGACIÓN `RSG-10`)
Al concluir cada incremento (`H3`, `H4` y `H5`), **EL PROVEEDOR** entregará el acta de verificación y validación con la evidencia de cumplimiento de los RF y RNF correspondientes.

1. **Definición de no conformidad objetiva:** Se entenderá únicamente como el incumplimiento verificable y reproducible de un criterio de aceptación de los 35 RF o de un umbral cuantitativo de los 17 RNF aprobados en la línea base, medido conforme a la Cláusula Quinta. No constituyen causales de rechazo apreciaciones subjetivas ni solicitudes de cambio de alcance.
2. **Primera y segunda revisión:**
   * **EL CLIENTE** dispondrá de **cinco (5) días hábiles** contados desde el día hábil siguiente a cada entrega para emitir el Acta de Aceptación o reportar por escrito no conformidades objetivas.
   * De reportarse no conformidades objetivas procedentes, **EL PROVEEDOR** tendrá hasta **tres (3) días hábiles** para subsanarlas y presentar la versión corregida, disponiendo **EL CLIENTE** de **dos (2) días hábiles** adicionales para ejecutar la segunda y definitiva verificación sobre los puntos corregidos.
   * Si tras la segunda revisión persiste desacuerdo técnico sobre la objetividad de una observación, las partes activarán el mecanismo de arreglo directo previsto en la Cláusula Decimotercera sin bloquear la operación ni los pagos no controvertidos.
3. **Revisión en paralelo (`H3` y `H4`):** Para proteger la ruta crítica del cronograma, la revisión de **EL CLIENTE** en los hitos `H3` y `H4` transcurrirá **en paralelo** con el inicio de las actividades del incremento siguiente sin detener su ejecución.
4. **Aceptación tácita del hito y del Acta de Cierre:** Vencido el plazo de primera revisión (5 días hábiles) o segunda revisión (2 días hábiles) sin pronunciamiento escrito fundado en no conformidades objetivas, el hito —incluido el **Acta de Cierre Final en `H5`**— se entenderá **aceptado y suscrito tácitamente** para todos los efectos contractuales y de facturación. En `H5`, tras la entrega técnica base del 13 de julio de 2027 (`ACT-22`, fecha base), la primera revisión vencerá el **21 de julio de 2027** (excluyendo el festivo del 20 de julio), quedando hasta el **30 de julio de 2027** (fecha base) para subsanaciones, segunda revisión y cierre; estas fechas se desplazarán en el mismo número de días hábiles cuando aplique la Cláusula Segunda (mora en el anticipo).

---

#### CLÁUSULA QUINTA — PROTOCOLO DE MEDICIÓN DE RNF Y RENDIMIENTO (`RSG-01`, `RSG-05`, `RSG-06`, `RSG-08`)
1. **Aprobación previa del plan de pruebas:** A más tardar al cierre del Incremento 2 (`H4`, 08/06/2027), **EL PROVEEDOR** presentará el **Protocolo de Pruebas de Carga, Concurrencia y Usabilidad**, detallando perfiles de usuarios concurrentes, escenarios de prueba y muestra de evaluación SUS. **EL CLIENTE** dispondrá de cinco (5) días hábiles para aprobarlo, aplicando aprobación tácita en caso de silencio.
2. **Condiciones controladas de verificación:** Los umbrales de desempeño y confiabilidad pactados (tiempo de carga < 3 s, tiempo de respuesta < 2 s, 95 % de transacciones exitosas en primer intento, cero doble venta en reserva temporal de 10 minutos, disponibilidad del 99,9 % durante la ventana controlada de prueba y escalabilidad del 200 %) y accesibilidad (**WCAG 2.1**) se verificarán durante `ACT-22` en el entorno de pruebas de carga acordado y sobre la infraestructura dimensionada por **EL PROVEEDOR**.
3. **Exclusión post-transferencia:** Tras la transferencia de los entornos conforme a la Cláusula Séptima, **EL PROVEEDOR** no responderá por degradaciones de latencia, disponibilidad o capacidad derivadas de reducciones de capacidad de servidor, cambios de proveedor o tráfico superior al dimensionado por **EL CLIENTE**.

---

#### CLÁUSULA SEXTA — GESTIÓN DE CAMBIOS AL ALCANCE (MITIGACIÓN `RSG-09`)
Toda solicitud de adición, modificación o exclusión sobre los 35 RF, 17 RNF o exclusiones de la Cláusula Primera requerirá una **Solicitud Formal de Cambio**. **EL PROVEEDOR** evaluará en un máximo de tres (3) días hábiles su impacto en esfuerzo (FPA/Planning Poker), ruta crítica (PERT/CPM) y precio. Ningún cambio será obligatorio ni ejecutado sin la firma previa de un **Otrosí** que ajuste precio, plazo o alcance.

---

#### CLÁUSULA SÉPTIMA — INFRAESTRUCTURA EN LA NUBE Y SERVICIOS DE TERCEROS (`RSG-02`, `RSG-07`)
1. **Cobertura durante el desarrollo:** **EL PROVEEDOR** aprovisionará y costeará los entornos de desarrollo, pruebas y producción en la nube, correo transaccional/notificaciones, monitoreo, copias de seguridad y dominio/SSL durante los **seis (6) meses** de vigencia contractual (hasta el **30 de julio de 2027**), hasta por el monto presupuestado de $3.600.000 COP.
2. **Transferencia de titularidad y costos:** En la fecha de aceptación (expresa o tácita) del **Acta de Cierre Final** —o automáticamente a partir del **31 de julio de 2027** (fecha base, o el día hábil siguiente a la fecha límite máxima vigente si esta se desplazó por mora en el anticipo conforme a la Cláusula Segunda)— **EL PROVEEDOR** transferirá a **EL CLIENTE** la titularidad administrativa, credenciales y facturación de los servicios en la nube, dominio y mensajería. Desde esa fecha (31 de julio de 2027 como base), **en todos los casos**, todos los costos operativos recurrentes correrán exclusivamente por cuenta de **EL CLIENTE**, incluso si la revisión o el cierre se extienden por subsanaciones o por causas no atribuibles a **EL CLIENTE**; si el Acta de Cierre se firma antes, la transferencia ocurre en la fecha de firma.
3. **Servicios externos aportados por EL CLIENTE:** **EL CLIENTE** suministrará oportunamente las cuentas comerciales activas (*sandbox* y producción) de la **pasarela de pagos externa**, asumiendo directamente las comisiones transaccionales cobradas por dicho tercero.
4. **Exención por fallos de terceros:** **EL PROVEEDOR** garantiza la correcta integración y manejo resiliente de errores/reintentos conforme a `MOD-06` y `MOD-09`, sin asumir responsabilidad por indisponibilidad, latencias o rechazos originados en la pasarela de pagos, operadores móviles o proveedores cloud externos.

---

#### CLÁUSULA OCTAVA — PROTECCIÓN DE DATOS PERSONALES Y SEGURIDAD (`RSG-03`, `RSG-04`)
1. **Tratamiento de datos (Ley 1581 de 2012):** **EL CLIENTE** actuará como **Responsable del Tratamiento** de los datos personales de usuarios y organizadores recolectados en TicketGo, y **EL PROVEEDOR** actuará como **Encargado del Tratamiento** únicamente durante el desarrollo, pruebas y soporte inicial, obligándose a seguir las instrucciones de **EL CLIENTE** y eliminar copias de prueba tras el cierre.
2. **Datos financieros y tarjetas:** El procesamiento y almacenamiento de datos sensibles de tarjetas débito o crédito será realizado exclusivamente por la **pasarela de pagos externa** contratada por **EL CLIENTE** bajo estándares PCI-DSS; **TicketGo** y **EL PROVEEDOR** no capturan, procesan ni almacenan números de tarjeta ni códigos CVV.
3. **Controles técnicos:** **EL PROVEEDOR** implementará cifrado SSL/TLS en tránsito, autenticación de dos factores (2FA) e invalidación criptográfica inmediata del código QR anterior tras cada transferencia de propiedad en reventa C2C (`MOD-07`, `MOD-08`).

---

#### CLÁUSULA NOVENA — SOPORTE INICIAL POST-ENTREGA (`ACT-24`)
**EL PROVEEDOR** prestará un servicio de **soporte técnico inicial y acompañamiento de estabilización** comprendido entre la entrega técnica del sistema completo (**13 de julio de 2027**, fecha base) y el vencimiento del plazo contractual (**30 de julio de 2027**, fecha base), con un **tope máximo acumulado de ciento ocho (108) horas-persona** (`ACT-24`).
* Si por retrasos imputables a **EL PROVEEDOR** se consumiera parte del margen de cronograma, la ventana de soporte inicial mantendrá como fecha límite improrrogable el **30 de julio de 2027** (o la fecha límite máxima vigente si esta se desplazó únicamente por mora en el anticipo conforme a la Cláusula Segunda), sin extender la duración del contrato por causas imputables a **EL PROVEEDOR**.
* Agotado el tope de 108 horas o llegada la fecha del 30 de julio de 2027 (lo que ocurra primero), toda atención de defectos de código se regirá exclusivamente por la Cláusula Décima. Las horas consumidas en soporte inicial son independientes y no descuentan del tope de horas de garantía técnica.

---

#### CLÁUSULA DÉCIMA — GARANTÍA TÉCNICA POR DEFECTOS
**EL PROVEEDOR** otorga una **garantía técnica por un término de sesenta (60) días calendario**, contados a partir de la aceptación (expresa o tácita) del **Acta de Cierre Final (`H5`)**, o hasta agotar un **tope máximo acumulado de cien (100) horas-persona**, **lo que ocurra primero** (constituyendo una bolsa independiente del soporte inicial), bajo las siguientes condiciones:
1. **Cobertura:** Cubre únicamente la corrección sin costo adicional de defectos reproducibles (*bugs*) imputables al código entregado que impidan el cumplimiento de los 35 RF o 17 RNF aprobados.
2. **Exclusiones:** No cubre nuevas funcionalidades, cambios de alcance, fallos de servicios de terceros (pasarela de pagos, proveedor cloud o correo), degradaciones de rendimiento derivadas de subdimensionamiento de infraestructura elegido por **EL CLIENTE** tras la transferencia, ni errores causados por modificaciones al código, configuración o base de datos realizadas por **EL CLIENTE** o terceros.
3. **Condición suspensiva de acceso:** Para hacer efectiva la garantía sobre los entornos transferidos conforme a la Cláusula Séptima, **EL CLIENTE** deberá otorgar acceso técnico seguro y controlado a **EL PROVEEDOR**; mientras dicho acceso no esté habilitado, los tiempos de respuesta quedarán suspendidos.
4. **Acuerdos de Nivel de Servicio (ANS) en garantía:** Para efectos de esta cláusula se entiende por *hora hábil* el horario de lunes a viernes de 8:00 a. m. a 5:00 p. m. (hora de Colombia), excluyendo festivos oficiales:
   * *Severidad Crítica (caída total atribuible a código, doble venta o fallo de validación QR):* Tiempo de respuesta ≤ 8 horas hábiles; mitigación o solución ≤ 24 horas hábiles.
   * *Severidad Alta (fallo bloqueante en flujo de compra o publicación de eventos):* Tiempo de respuesta ≤ 16 horas hábiles; solución ≤ 48 horas hábiles.
   * *Severidad Media/Baja (incidencias menores o visuales no bloqueantes):* Tiempo de respuesta ≤ 24 horas hábiles; solución ≤ 5 días hábiles.

---

#### CLÁUSULA UNDÉCIMA — PROPIEDAD INTELECTUAL, SOFTWARE DE TERCEROS Y CONFIDENCIALIDAD
1. **Licencia provisional de uso:** Desde la entrega y transferencia de los entornos conforme a la Cláusula Séptima y hasta que se verifique el pago del cien por ciento (100 %) del precio contractual ($182.280.000 COP), **EL PROVEEDOR** otorga a **EL CLIENTE** una **licencia temporal, no exclusiva e intransferible** de uso operativo sobre TicketGo, condicionada al cumplimiento oportuno de los pagos pendientes.
2. **Cesión definitiva de derechos patrimoniales:** Una vez pagado el 100 % del precio contractual, operará automáticamente la cesión total y definitiva de los derechos patrimoniales de autor sobre el código fuente, bases de datos y documentación desarrollados a la medida para **TicketGo** (formalizándose mediante acta escrita de cesión conforme a la Ley 23 de 1982 y la Decisión Andina 351), conservando **EL PROVEEDOR** los derechos morales (Convenio de Berna) y la facultad de reutilizar componentes genéricos o conocimientos previos.
3. **Componentes de código abierto y terceros:** Las librerías, frameworks y herramientas de terceros o de código abierto (*open source*) integrados en la solución conservarán sus respectivas licencias originales (MIT, Apache 2.0, BSD, entre otras), las cuales serán documentadas en el manual técnico (`ACT-23`).
4. **Confidencialidad:** Ambas partes mantendrán estricta confidencialidad sobre la información técnica, comercial, claves criptográficas y datos personales tratados durante el proyecto y por **tres (3) años** posteriores a su terminación.

---

#### CLÁUSULA DUODÉCIMA — PENALIZACIONES, LIMITACIÓN DE RESPONSABILIDAD Y FUERZA MAYOR
1. **Penalizaciones por mora imputable a EL PROVEEDOR:** Superado el plazo de gracia de cinco (5) días hábiles establecido en la Cláusula Segunda sin causa justificada, **EL PROVEEDOR** reconocerá a **EL CLIENTE** una penalización equivalente al **0,5 % del valor del pago asociado al hito retrasado** (`H3`: $45.570.000; `H4`: $45.570.000; `H5`: $36.456.000) por cada semana completa de retraso imputable, con un **tope máximo acumulado del cinco por ciento (5 %) del precio total del contrato ($9.114.000 COP)**. *(Los hitos intermedios sin desembolso asociado como `H2` no generan penalización autónoma, absorbiéndose su impacto en el hito pagadero siguiente).*
2. **Limitación general de responsabilidad:** Salvo dolo o culpa grave, la responsabilidad total acumulada de **EL PROVEEDOR** por cualquier concepto derivado del contrato no excederá el **diez por ciento (10 %) del precio total del contrato ($18.228.000 COP)**, excluyendo lucro cesante, pérdida de ingresos por eventos o daños indirectos.
3. **Fuerza mayor o caso fortuito:** Ninguna de las partes será responsable por retrasos o incumplimientos causados por eventos de fuerza mayor o caso fortuito debidamente comprobados (desastres naturales, fallos masivos de telecomunicaciones nacionales, actos de autoridad o interrupciones globales de infraestructura cloud), suspendiéndose los plazos afectados mientras persista el evento.

---

#### CLÁUSULA DECIMOTERCERA — TERMINACIÓN, LEY APLICABLE Y SOLUCIÓN DE CONTROVERSIAS
El contrato terminará por cumplimiento del objeto y aceptación del Acta de Cierre, por mutuo acuerdo o por incumplimiento grave de cualquiera de las partes previa notificación escrita con diez (10) días hábiles para subsanación; en caso de terminación anticipada sin culpa de **EL PROVEEDOR**, **EL CLIENTE** pagará los hitos aceptados y el avance técnico comprobado hasta la fecha de corte. Si alguna cláusula fuere declarada inválida o ineficaz, las demás conservarán plena validez.

Este contrato se rige por las leyes de la República de Colombia. Toda controversia se resolverá inicialmente mediante arreglo directo entre las partes en un plazo de diez (10) días hábiles; de persistir, se acudirá a mediación/conciliación o ante la jurisdicción ordinaria en **Medellín, Antioquia**.

Para constancia se suscribe en Medellín, el **1 de febrero de 2027**.

| **POR EL CLIENTE** | **POR EL PROVEEDOR** |
| :--- | :--- |
| ___________________________________ | ___________________________________ |
| **Carlos Andrés Mejía Restrepo** | **Grupo 08 Consultoría de Software S.A.S.** |
| C.C. / NIT: **901.452.819-3** | Firmantes: **Daniel Restrepo Barrera, Juan Pablo Muñoz Jiménez, Diego Fernando Fula Acosta y Juan David Rodríguez Bonilla** |