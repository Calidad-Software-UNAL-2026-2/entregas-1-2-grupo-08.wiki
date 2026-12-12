# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre el proceso crítico **Integración (6.4.8)**. Todos los valores son **simulados**: el sistema todavía no está construido y el ciclo ocurre en una fecha futura del cronograma de la Entrega 1.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** **Integración (6.4.8)**, con sus KPI en [[E2‐03c‐KPI‐Integracion]] y su caracterización en [[07d-Proceso-Integración]]. Se elige porque es el proceso donde se juntan los módulos que están en la **ruta crítica** del incremento 2 (reserva → pago → QR: #79 `[ACT-16]`, #80 `[ACT-17]`, #81 `[ACT-18]`, todas con holgura 0) y porque depende de un tercero que el equipo no controla, la pasarela de pagos (#89 `[RSG-02]`, exposición 12, Alto / Crítico). Un fallo de integración detectado tarde retrasa la entrega a Verificación y el cierre del incremento 2 (#82 `[ACT-19]`), y afecta directamente #60 `[RNF-15]` (95 % de pagos exitosos al primer intento).
- **Momento del cronograma en que ocurre:** incremento 2 (hito `H4`), durante #80 `[ACT-17]` *MOD-06 Compras y pagos* (30/04/2027 – 02/06/2027). El bloque de integración reserva + pagos arranca el **30/04/2027**, cuando termina #79 `[ACT-16]`, y tiene un **corte intermedio el viernes 14/05/2027** (mitad del bloque) y su cierre el 28/05/2027, para entregar la versión integrada a Verificación el 02/06/2027.
- **KPI que cruzó su umbral de alerta:** **KPI-2. Ejecución documentada de recorridos prioritarios** (pregunta P2 de [[E2‐03c‐KPI‐Integracion]]).
- **Qué pasó:** el plan del bloque fijó **8 recorridos prioritarios** para la interfaz reserva ↔ pasarela, derivados de la narrativa de [[07d-Proceso-Integración]] y de #89 `[RSG-02]`:

  | # | Recorrido prioritario | Origen | Estado al 14/05/2027 |
  |---|---|---|---|
  | R-01 | Pago aprobado → entrada emitida | #30 `[RF-20]`, #60 `[RNF-15]` | ✅ Ejecutado y registrado |
  | R-02 | Pago rechazado → asientos liberados | #30 `[RF-20]` | ✅ Ejecutado y registrado |
  | R-03 | La reserva vence mientras la pasarela responde | #31 `[RF-21]` | ❌ No ejecutado |
  | R-04 | Reintento por *timeout* de la pasarela (idempotencia) | #89 `[RSG-02]` | ❌ No ejecutado |
  | R-05 | *Webhook* de confirmación duplicado | #89 `[RSG-02]` | ⚠️ Ejecutado, registro incompleto |
  | R-06 | Doble clic en "Pagar" (misma llave de idempotencia) | #89 `[RSG-02]` | ✅ Ejecutado y registrado |
  | R-07 | Conciliación por consulta de estado (*polling*) tras caída | #89 `[RSG-02]` (plan de contingencia) | ✅ Ejecutado y registrado |
  | R-08 | Pago aprobado de varios asientos de una misma reserva | #30 `[RF-20]` | ✅ Ejecutado y registrado |

  R-03 y R-04 no se pudieron ejecutar porque ni el *sandbox* del proveedor ni el *mock* local del *webhook* permitían provocar una respuesta tardía o un *timeout*. R-05 sí se ejecutó, pero su entrada en la bitácora no indica la versión integrada ni la respuesta observada, así que según la definición operativa del KPI **no cuenta**.
- **Valor observado del KPI (línea base del ciclo):** **62,5 %** (5 de 8 recorridos prioritarios ejecutados y con registro completo).
- **Umbral de alerta del KPI:** < 100 % (meta: 100 %).
- **Por qué es una señal real de desviación y no una variación normal:**
  1. **El KPI no tiene banda de tolerancia por diseño.** En [[E2‐03c‐KPI‐Integracion]] la meta y el umbral coinciden (100 %) porque cada recorrido cubre una condición distinta de la interfaz: no hay "ruido" aceptable, un recorrido faltante es una condición de la pasarela que nadie comprobó.
  2. **La brecha es grande y no puntual:** faltan 3 de 8 (37,5 puntos por debajo de la meta), no un caso aislado.
  3. **Los faltantes siguen un patrón, no el azar:** los tres son justamente los que simulan respuestas anómalas de la pasarela (tardía, *timeout*, duplicada), es decir, el modo de falla de #89 `[RSG-02]` y #31 `[RF-21]` que hizo crítico a este proceso en la Entrega 1. Los cinco que sí se registraron solo necesitaban respuestas normales (aprobado o rechazado).
  4. **No hay historial para calcular límites de control** (es el primer bloque de integración con la pasarela), así que la decisión se apoya en la definición del KPI y en el patrón, no en una estadística.
  5. **Impacto en el cronograma:** #80 `[ACT-17]` tiene holgura 0. Si la situación se repite al cierre del bloque (28/05/2027), la versión integrada llegaría a Verificación sin cubrir el caso que puede dejar un asiento liberado y cobrado a la vez, y se comprometería KPI-3 (entrega oportuna y trazable) y el cierre #82 `[ACT-19]`.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

![Ishikawa — Proceso de Integración, bloque reserva + pagos](<img width="3120" height="1720" alt="ishikawa-integracion" src="https://github.com/user-attachments/assets/390b894c-4b9d-4eed-9242-f7e498d168e1" />)



| Categoría | Causa | Explicación |
|---|---|---|
| Personas | **P1.** Se asumió que el *sandbox* simulaba respuestas tardías | Quien preparó el bloque dio por hecho que el *sandbox* del proveedor permitía demorar la respuesta, sin comprobarlo antes del 30/04. Es un síntoma de R1/R2: si existiera una revisión de preparación por recorrido, la suposición se habría verificado. *Descartada como causa raíz.* |
| Personas | **P2.** El responsable de #80 `[ACT-17]` también tiene #81 `[ACT-18]` en paralelo | Ambas actividades corren del 30/04 al 02/06/2027 con el mismo responsable, lo que reduce el tiempo para preparar escenarios. *Descartada:* los 5 recorridos que solo requerían respuestas normales se ejecutaron a tiempo, así que la carga no explica por qué faltaron justo los 3 anómalos. Se vigila con #96 `[RSG-09]`. |
| Proceso | **R1.** El plan del bloque lista los recorridos, pero no la dependencia ni el escenario que requiere cada uno | El plan dice *qué* recorridos ejecutar, pero no *con qué* (por ejemplo, "R-03 requiere que el *mock* responda después de 10 minutos"). Sin ese dato, nadie sabe antes del bloque qué escenario de simulación falta. |
| Proceso | **R2.** No hay revisión de preparación por recorrido antes de iniciar el bloque | El criterio de entrada de [[07d-Proceso-Integración]] (6.4.8.3 a.3 – a.4; SP 1.2) exige que el entorno exista, no que esté listo para cada recorrido. Por eso el bloque empezó "con entorno disponible" y sin capacidad de ejecutar 2 de los 8 recorridos. |
| Proceso | **R3.** Sin revisión por pares de la bitácora antes del corte | Nadie distinto de quien ejecutó revisa la bitácora antes del corte, así que el registro incompleto de R-05 llegó al corte sin ser detectado. Explica solo 1 de los 3 faltantes. |
| Herramientas | **H1.** El *mock* del *webhook* solo simula "aprobado" y "rechazado" | El *mock* que prevé 07d se configuró en H2 con los dos casos básicos. No tiene escenarios de respuesta tardía, *timeout* ni *webhook* duplicado, que son justo los que no se pudieron ejecutar o documentar bien. |
| Herramientas | **H2.** La bitácora de recorridos es texto libre, sin campos obligatorios | Cada ejecución se anota como comentario libre en el issue. Nada obliga a escribir la versión integrada, la respuesta esperada y la observada, que son los campos que exige la definición operativa del KPI-2. |
| Entorno / proveedor | **E1.** El *sandbox* del proveedor no permite forzar *timeouts* | Es una limitación del tercero. *No controlable por el equipo:* por eso 07d (6.4.8.3 b.2, nota 2) prevé el *mock*, y el problema real es que el *mock* no cubra esos casos (H1). |
| Entorno / proveedor | **E2.** Límite de peticiones del *sandbox* en horario laboral | Retrasó algunas ejecuciones, pero los 5 recorridos que dependían del *sandbox* se completaron. *Descartada.* |
| Medición | **M1.** KPI-1 cuenta dependencias por servicio, no por recorrido | Al iniciar el bloque (30/04) KPI-1 marcó **0 dependencias pendientes** porque el *sandbox* y el *mock* "estaban disponibles". La medición no distinguía que al *mock* le faltaban escenarios, así que la alerta temprana que debía dar KPI-1 nunca se activó. |
| Medición | **M2.** KPI-2 solo se mide en el corte | Detectar el problema el 14/05 en lugar del 30/04 consumió dos semanas del bloque. Es consecuencia de M1: si KPI-1 midiera bien, la alerta llegaría al inicio. *Descartada como causa raíz.* |

### 1.2 Cinco porqués

Causas seleccionadas del Ishikawa: **R1, R2, H1, H2 y M1** (en rojo en el diagrama).

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué solo 5 de 8 recorridos prioritarios quedaron ejecutados y con registro completo al 14/05/2027? | Porque R-03 y R-04 no se ejecutaron y R-05 se ejecutó sin versión ni respuesta observada en la bitácora. |
| 2 | ¿Por qué no se ejecutaron R-03 y R-04, y R-05 quedó sin registro completo? | Porque ni el *sandbox* ni el *mock* permitían provocar una respuesta tardía o un *timeout* (H1), y la bitácora no exige esos campos (H2). |
| 3 | ¿Por qué el *mock* no tenía esos escenarios si 07d ya preveía usarlo? | Porque se configuró en H2 solo con "aprobado" y "rechazado", y nadie comparó los escenarios del *mock* con la lista de recorridos del bloque antes del 30/04 (R2). |
| 4 | ¿Por qué nadie hizo esa comparación, ni KPI-1 dio la alerta? | Porque el plan del bloque no registra, para cada recorrido, qué dependencia y qué escenario necesita (R1), y KPI-1 cuenta servicios disponibles y no escenarios listos por recorrido (M1). |
| 5 | ¿Por qué el plan y la medición no tienen ese nivel de detalle? | Porque el criterio de entrada al bloque definido en [[07d-Proceso-Integración]] (6.4.8.3 a.3 – a.4; SP 1.2 – 1.3) pide que **el entorno exista**, no que **cada recorrido esté preparado**, y el equipo no tiene una plantilla de preparación ni de bitácora que lo obligue. Esto **sí lo controla el equipo**. |

### 1.3 Hipótesis de causa raíz

> **Los recorridos prioritarios quedan sin ejecutar o sin registro completo porque el proceso de Integración no verifica, antes de iniciar cada bloque, que cada recorrido tenga su dependencia y su escenario de simulación listos, ni exige una bitácora con campos obligatorios.**

Se agrupan R1, R2, H1, H2 y M1 porque son la misma falla vista desde lados distintos: la preparación y el registro se definen por servicio y en texto libre, en lugar de por recorrido y con campos fijos. P1, P2, E2 y M2 se descartan por lo explicado en la tabla, y E1 no es controlable (se compensa con el *mock*). Si la hipótesis es correcta, al preparar cada recorrido con su escenario y usar una bitácora con campos obligatorios, KPI-2 debe volver al 100 % en el siguiente corte **sin** cambiar la carga del equipo ni el proveedor.

### 1.4 Plan de acción

| # | Acción | Causa que ataca | Responsable | Plazo |
|---|---|---|---|---|
| A1 | Crear la **matriz de preparación de recorridos**: para cada recorrido del bloque, la dependencia (*sandbox*, *mock*, cuenta de prueba), el escenario requerido, el responsable y el estado (listo / pendiente). Revisarla y firmarla 2 días hábiles antes de cada bloque o corte. | R1, R2 | [Diego Fernando Fula Acosta](https://github.com/Fuladev) (coordinador de Integración) | 18/05/2027 |
| A2 | Ampliar el *mock* del *webhook* con tres escenarios: respuesta tardía configurable (> 10 min), *timeout* y confirmación duplicada. | H1 | [@Davidr030](https://github.com/Davidr030) (responsable de #80 `[ACT-17]`) | 19/05/2027 |
| A3 | Crear la **plantilla de bitácora de recorridos** con campos obligatorios: recorrido, versión integrada, versiones de los módulos, dependencia usada (*sandbox* o *mock*), respuesta esperada, respuesta observada, resultado e issue de anomalía. | H2 | [Juan Pablo Muñoz](https://github.com/Distorssion) (coordinador de Verificación, quien recibe la versión integrada) | 18/05/2027 |
| A4 | Revisión por pares de la bitácora antes de cada corte, por un integrante distinto de quien ejecutó. | R3 (refuerzo de H2) | [@darestrepob-hash](https://github.com/darestrepob-hash) (responsable de #89 `[RSG-02]`) | Desde el corte del 28/05/2027 |
| A5 | Cambiar la definición operativa de KPI-1 en [[E2‐03c‐KPI‐Integracion]] para que cuente **escenarios requeridos por recorrido** sin comprobar, no servicios. | M1 | [Diego Fernando Fula Acosta](https://github.com/Fuladev) | 18/05/2027 |

- **Valor del KPI que se espera alcanzar:** **KPI-2 = 100 %** (8 de 8) en el corte de cierre del bloque, el **28/05/2027**, y KPI-1 = 0 con la nueva definición antes de repetir los recorridos.

## 2. Hacer

El plan se ejecutó **como piloto**, solo en lo que quedaba del bloque reserva + pagos de #80 `[ACT-17]` (17/05 – 28/05/2027). El bloque paralelo del QR (#81 `[ACT-18]`) siguió con el procedimiento anterior para no cambiar dos frentes a la vez, y servirá de comparación.

- **17 – 18/05/2027.** Se armó la matriz de preparación (A1) con los 8 recorridos. Al llenarla aparecieron de inmediato los 3 escenarios faltantes del *mock*, más uno que nadie había notado: R-07 (conciliación por *polling*) dependía de un *endpoint* de consulta de estado del *sandbox* con límite de peticiones. Se decidió ejecutarlo con el *mock*, que la definición del KPI acepta como recurso válido. La plantilla de bitácora (A3) se publicó como formulario de issue, y KPI-1 se redefinió (A5): medido con la nueva definición, daba **3 escenarios pendientes**, la alerta que no se había visto el 30/04.
- **19 – 20/05/2027.** Se amplió el *mock* (A2). **Desviación:** el escenario de *timeout* tomó un día más de lo previsto (quedó listo el 20/05, no el 19/05), porque el cliente HTTP de MOD-06 reintentaba de forma automática y ocultaba el *timeout*. Hubo que desactivar ese reintento en el entorno de pruebas. El retraso se absorbió dentro del bloque, sin mover el corte.
- **21 – 27/05/2027.** Se ejecutaron de nuevo R-03, R-04 y R-05, y se repitieron los demás sobre la versión integrada vigente. En R-03 apareció un **defecto real**: con la reserva vencida, la pasarela aprobó el pago y el asiento quedó liberado y cobrado a la vez, el caso que describe la narrativa de [[07d-Proceso-Integración]]. Se registró como issue de anomalía, se corrigió en Implementación y se repitió el recorrido. Según la definición del KPI, una ejecución documentada cuenta **aunque detecte un fallo**.
- **27/05/2027.** La revisión por pares (A4) encontró que en un registro faltaba la versión del módulo MOD-05. Se completó antes del corte. **Desviación:** la revisión tomó 2 horas, más de lo estimado, porque la plantilla era nueva.

## 3. Verificar

| Línea base (14/05/2027) | Meta | Valor nuevo (simulado, 28/05/2027) |
|---|---|---|
| 62,5 % (5 de 8) | 100 % | **100 % (8 de 8)** |

- **Comparación con la línea base y con la meta:** KPI-2 pasó de 62,5 % a 100 % (+37,5 puntos) y **alcanza la meta**. Los tres recorridos que faltaban son los que se recuperaron, y lo hicieron justo después de preparar su escenario (A1 + A2) y de usar la bitácora con campos obligatorios (A3 + A4). Como control, el bloque del QR (#81 `[ACT-18]`), que siguió con el procedimiento anterior, cerró con 5 de 6 recorridos con registro completo (KPI-2 = 83,3 %). Esto indica que la mejora se debe a las acciones y no a que el segundo corte fuera más fácil. Indicadores relacionados: KPI-1 con la nueva definición = **0** al reiniciar los recorridos, y KPI-3 = **100 %**, porque la versión integrada de reserva + pagos se entregó a Verificación el 02/06/2027 con su registro completo.
- **¿Se confirma la hipótesis?** **Sí.** Al atacar solo la preparación por recorrido y el registro (sin cambiar la carga del equipo ni el proveedor), el KPI volvió a la meta, y el bloque que no aplicó las acciones siguió desviado. Como el resultado sale de un solo bloque, se confirmará con los bloques del incremento 3 (#83 `[ACT-20]` y #84 `[ACT-21]`).

## 4. Actuar

**La mejora es suficiente**, así que se **estandariza**:

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| Definición del proceso: [[07d-Proceso-Integración]], tareas 6.4.8.3 a.2 – a.4 y CMMI SP 1.2 – SP 1.3 | Nuevo criterio de entrada a cada bloque: la **matriz de preparación de recorridos** debe estar completa (cada recorrido con su dependencia y su escenario en estado "listo") 2 días hábiles antes de iniciar. |
| Definición del proceso: [[07d-Proceso-Integración]], tarea 6.4.8.3 c.1 | Los resultados se registran con la **plantilla de bitácora de recorridos** (campos obligatorios) y se revisan por pares antes de cada corte. |
| KPI del proceso: [[E2‐03c‐KPI‐Integracion]], KPI-1 | La definición operativa cuenta **escenarios requeridos por recorrido** sin comprobar, no servicios. |
| PMP: [[08a-PMP]], §4.2 *Plan de mejora de procesos* y §8.7 *Medición* | Se registra este ciclo PDCA como primera aplicación del plan de mejora y el cambio en la definición de KPI-1. Se anota en el historial de revisiones del PMP (versión 2.0, Paso 6). |
| Plantilla del equipo | La bitácora de recorridos queda como plantilla reutilizable (formulario de issue). El *mock* con los 5 escenarios (aprobado, rechazado, tardía, *timeout*, duplicado) pasa a la línea base de casos de regresión de pagos (6.4.8.3 c.3). |
| Práctica del equipo | Revisión por pares de la bitácora antes de cada corte, por un integrante distinto de quien ejecutó. Se documenta como práctica de mejora continua en [[E2-05a-Practicas-Mejora-Continua]]. |

**Lección aprendida (aunque se alcanzó la meta):** "entorno disponible" no significa "recorrido preparado". Una dependencia externa se debe comprobar escenario por escenario y antes de empezar, porque los casos anómalos son justo los que el proveedor no permite reproducir.

**Seguimiento propuesto:** aplicar la matriz y la bitácora desde el inicio del incremento 3 (08/06/2027) en los bloques de reventa (#83 `[ACT-20]`) y notificaciones (#84 `[ACT-21]`). Allí el escenario equivalente es el retraso de correos y alertas de #94 `[RSG-07]` (más de 2 minutos), que también requiere un escenario de simulación propio. Si KPI-2 vuelve a bajar del 100 %, se abre un nuevo ciclo.

---

### Anexo — Plantilla de bitácora de recorridos (estandarizada en *Actuar*)

| Campo | Contenido |
|---|---|
| Recorrido | Código y nombre (por ejemplo, R-03 La reserva vence mientras la pasarela responde) |
| Bloque y fecha de ejecución | Actividad del cronograma (`#NN`) y fecha |
| Versión integrada | *Tag* o *commit* del *build* integrado |
| Versiones de los módulos | MOD-05 vX, MOD-06 vY, … |
| Dependencia usada | *Sandbox* del proveedor / *mock* (escenario) / cuenta de prueba |
| Respuesta esperada | Estado final válido esperado (entrada emitida, asientos liberados, …) |
| Respuesta observada | Lo que ocurrió |
| Resultado | Conforme / no conforme |
| Issue de anomalía | `#NN`, si aplica |
| Revisado por | Integrante distinto de quien ejecutó, y fecha |
