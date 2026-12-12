# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Se revisaron los 21 procesos del mapa (03a) contra los 17 RNF, los 10 riesgos `[RSG-XX]` y las actividades con label `ruta-critica`. Las tablas incluyen todos los procesos que tienen una relación directa, no solo los seleccionados, para que la selección de la sección 2 se pueda justificar con el principio de Pareto.

Procesos seleccionados y su caracterización:
1. **Verificación (6.4.9):** [[07c‐Proceso‐Verificación]]
2. **Integración (6.4.8):** [[07d-Proceso-Integración]]
3. **Validación (6.4.11):** [[07e-Proceso-Validación]]

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| Verificación (6.4.9) | [RNF-11] Cero doble venta y [RNF-16] Cero entradas duplicadas aceptadas en el ingreso |Comprueba que dos compras simultáneas no asignen el mismo asiento y que el sistema rechace los QR ya usados o invalidados por una reventa. |
| Integración (6.4.8) | [RNF-15] Transacciones de pago exitosas en el primer intento | Comprueba que la respuesta de la pasarela quede asociada con la reserva correcta y que los reintentos por *timeout* no generen cobros dobles ni transacciones huérfanas. |
| Validación (6.4.11) | [RNF-06] Accesibilidad de la app, [RNF-07] Usabilidad medida con SUS y [RNF-13] Selección de asiento sin ayuda | Prueba con usuarios representativos, incluido uno con lector de pantalla, que el mapa de asientos y la compra se completan sin ayuda y con SUS de 80 o más. |
| Definición de la arquitectura (6.4.4) | [RNF-03] Escalabilidad ante el crecimiento de usuarios y [RNF-04] Disponibilidad en horas pico | Decide el despliegue *stateless*, el autoescalado y el *connection pooling* de los que depende cumplir ambos umbrales. |
| Gestión de la infraestructura (6.2.2) | [RNF-03] y [RNF-04] | Provee y ajusta la capacidad de los entornos según los resultados de las pruebas de carga. |
| Medición (6.3.7) | [RNF-04] y [RNF-15] (trazabilidad de 03a), además de [RNF-01] y [RNF-02] | Define los datos, la fuente y el periodo para medir los umbrales de disponibilidad, pagos y tiempos. No corrige: informa. |
| Gestión de la calidad (6.2.5) | [RNF-04], [RNF-11] y [RNF-16] (trazabilidad de 03a) | Fija los objetivos de calidad y revisa sus resultados. Depende de la evidencia que producen Verificación y Medición. |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
|Verificación (6.4.9) | [RSG-01] Doble venta de asientos y [RSG-04] Fraude por duplicación o uso indebido de QR | Ejecuta pruebas de compras simultáneas, escaneos repetidos e intentos de ingreso con el QR anterior a una reventa para detectar fallos antes de liberar el incremento |
| Integración (6.4.8) | [RSG-02] Indisponibilidad o latencia de la pasarela de pagos y [RSG-07] Fallos o retrasos en correos y alertas | Prepara el *sandbox* y un *mock* del *webhook*, recorre los flujos de pago, reventa y alertas, y activa los disparadores de ambos riesgos (error > 2 % en pagos, correos > 2 min). |
| Validación (6.4.11) | [RSG-08] Incumplimiento de accesibilidad y usabilidad en el mapa de asientos y [RSG-10] Demoras en la validación y aceptación del cliente | Detecta con usuarios reales las barreras del mapa antes del cierre del incremento 2 y activa la contingencia del selector en lista si aparecen. Además, organiza las rondas con el cliente para que la aceptación de cada incremento no se acumule al final. |
| Definición de la arquitectura (6.4.4) | [RSG-05] Degradación de tiempos de respuesta y [RSG-06] Caída por saturación en horas pico | Las mitigaciones de ambos riesgos (caché, indexación, autoescalado) son decisiones de arquitectura. |
| Gestión de la infraestructura (6.2.2) | [RSG-06] | Configura el monitoreo y las alertas de CPU y memoria que sirven de disparador del riesgo. |
| Implementación (6.4.7) | [RSG-03] Compromiso de cuentas o exposición de datos personales | Implementa el cifrado, la 2FA y el enlace de recuperación de un solo uso en [ACT-10] y [ACT-11]. |
| Evaluación y control del proyecto (6.3.2) | [RSG-09] Desviación del cronograma entre incrementos | Compara el avance con el plan al cierre de cada incremento y acuerda acciones correctivas. |
| Gestión de riesgos (6.3.4) | Los 10 riesgos, [RSG-01] a [RSG-10] | Identifica, valora y hace seguimiento a todos los riesgos. Su tailoring ya se hizo en el Paso 5 ([[05a-Intro-Gestion-Riesgos]]). |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
|Verificación (6.4.9) | [ACT-19] Cierre del incremento 2 y [ACT-22] Pruebas de carga y aceptación del sistema completo | Aporta evidencia de cumplimiento para el cierre del incremento 2 y para las pruebas de carga del sistema completo. Ambas actividades están marcadas como parte de la ruta crítica |
| Integración (6.4.8) | [ACT-18] MOD-07 Generación y validación del QR y [ACT-21] MOD-09 Calificaciones y notificaciones | El QR solo se genera si la reserva y el pago quedaron integrados, y las notificaciones dependen del servicio externo. Una falla de integración detectada tarde retrasa ambas actividades críticas. |
| Validación (6.4.11) | [ACT-22] Pruebas de carga y aceptación del sistema completo y [ACT-24] Soporte inicial y acta de cierre | La aceptación del cliente se obtiene con la validación, y sin esa conformidad (o la aceptación tácita prevista en el contrato) no se firma el acta de cierre. |
| Definición de la arquitectura (6.4.4) | [ACT-08] Arquitectura y vistas del sistema | Es predecesora de todos los incrementos. Se ejecuta en la base común (H2). |
| Implementación (6.4.7) | [ACT-11] MOD-01, [ACT-16] MOD-05, [ACT-18] MOD-07 y [ACT-21] MOD-09 | Construye los módulos que están en la ruta crítica. |
| Definición de requisitos de sistema/software (6.4.3) | [ACT-07] Línea base de requisitos | Cierra la línea base de la que dependen la arquitectura y los incrementos. |
| Evaluación y control del proyecto (6.3.2) | [ACT-14] Cierre del incremento 1 y [ACT-19] Cierre del incremento 2 | Revisa el avance contra el cronograma en cada cierre. |
| Suministro (6.1.2) y Planificación del proyecto (6.3.1) | [ACT-01] Contrato y [ACT-02] PMP | Producen el acuerdo y el plan con los que arranca el proyecto. |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

### 2.1 Conteo de apariciones

Se contó, para cada proceso, en cuántas de las tres dimensiones aparece y cuántos elementos (RNF, RSG y ACT) toca. Se excluye Gestión de riesgos (6.3.4), porque gestiona los riesgos en general y su tailoring ya está en el Paso 5.

| Proceso | Calidad (RNF) | Riesgos (RSG) | Ruta crítica (ACT) | Dimensiones | Total de elementos |
|---|---|---|---|---|---|
| **Validación (6.4.11)** | 3 | 2 | 2 | 3 | 7 |
| **Verificación (6.4.9)** | 2 | 2 | 2 | 3 | 6 |
| **Integración (6.4.8)** | 1 | 2 | 2 | 3 | 5 |
| Definición de la arquitectura (6.4.4) | 2 | 2 | 1 | 3 | 5 |
| Implementación (6.4.7) | 0 | 1 | 4 | 2 | 5 |
| Medición (6.3.7) | 4 | 0 | 0 | 1 | 4 |
| Gestión de la infraestructura (6.2.2) | 2 | 1 | 0 | 2 | 3 |
| Evaluación y control del proyecto (6.3.2) | 0 | 1 | 2 | 2 | 3 |
| Gestión de la calidad (6.2.5) | 3 | 0 | 0 | 1 | 3 |
| Suministro (6.1.2) y Planificación (6.3.1) | 0 | 0 | 2 | 1 | 2 |
| Definición de requisitos (6.4.3) | 0 | 0 | 1 | 1 | 1 |

Solo cuatro procesos aparecen en las tres dimensiones. Esos cuatro (el 36 % de los once) concentran 23 de las 44 relaciones (52 %), y los tres seleccionados concentran 18 (41 %).

### 2.2 Procesos seleccionados

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| [[07c‐Proceso‐Verificación]] Verificación (6.4.9) | Calidad, riesgos y ruta crítica | Se prioriza porque una cobertura insuficiente puede dejar pasar defectos que permitan vender dos veces el mismo asiento o aceptar un QR inválido. Si esos defectos se descubren al cierre de un incremento, su corrección y la repetición de pruebas pueden retrasar una actividad crítica |
| [[07d-Proceso-Integración]] Integración (6.4.8) | Calidad, riesgos y ruta crítica | TicketGo depende de la pasarela de pago y de los servicios de correo y notificaciones. Si una respuesta de la pasarela no se asocia con la reserva correcta o una alerta no llega, el defecto aparece al juntar los módulos y retrasa [ACT-18] y [ACT-21]. |
| [[07e-Proceso-Validación]] Validación (6.4.11) | Calidad, riesgos y ruta crítica | Es el proceso con más relaciones. Los requisitos de usabilidad y accesibilidad solo se comprueban con usuarios, y la aceptación del cliente depende de él. Si el mapa de asientos excluye a quien usa teclado o lector de pantalla y se descubre en la aceptación, se retrasan [ACT-22] y [ACT-24], que cierran la ruta crítica. |

> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.
