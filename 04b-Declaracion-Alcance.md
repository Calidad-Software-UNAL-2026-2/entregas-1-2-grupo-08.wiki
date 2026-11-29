# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| -------- | ----------- |
|      Desempeño    |   Entregar TicketGo con los 35 requisitos funcionales y los 17 no funcionales de la línea base del Paso 2, organizados en los módulos MOD-00 a MOD-09. |
|   Tiempo   |       Completar el desarrollo y la entrega dentro del plazo de 6 meses fijado por el cliente en la licitación.    |
|    Costo  |    Ejecutar el proyecto dentro del presupuesto que se estime en el Paso 6, con reservas de contingencia y de gestión.        |
|   Calidad   |    Cumplir los objetivos de calidad definidos en los RNF (desempeño, seguridad, disponibilidad, usabilidad, etc.).         |
|  Satisfacción del cliente    | Lograr que el cliente acepte TicketGo al cierre del proyecto, con las funcionalidades pedidas en el enunciado y sus extensiones.            |


## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
|   Tiempo   |     Plazo máximo de 6 meses desde el inicio hasta el cierre del proyecto, incluido el período de soporte inicial.    |
|    Recursos  |      El proyecto lo ejecuta un equipo de  4 integrantes, usando GitHub (wiki, Issues, Project y Actions)  como sistema habilitante; no hay personal ni presupuesto adicional más allá de lo que se estime en el Paso 6.|
|  Alcance    |    Solo se construye lo que está en la línea base de requisitos del Paso 2; todo cambio posterior queda registrado en el historial de la wiki y se justifica.        |
|   Tecnológica   |      Los pagos se procesan en una pasarela externa y los avisos, por un servicio de notificaciones.       |
|     De negocio |  Cada organizador define el cupo del evento y, opcionalmente, el máximo de entradas por cuenta; la verificación en dos pasos (2FA) es opcional.|

## 3. Qué entra en el alcance
El proyecto comprende el diseño, la construcción, la verificación y la entrega de la aplicación TicketGo, con los siguientes módulos de la línea base de requisitos (Paso 2), además de la documentación de gestión del proyecto (PMP y contrato) y un período de soporte inicial tras la entrega, dentro del plazo de 6 meses:
 
- **MOD-00 Transversal:** Requisitos no funcionales que aplican a todo el sistema: tiempos de carga y respuesta, escalabilidad, disponibilidad en horas pico, cifrado de comunicaciones, accesibilidad, usabilidad (SUS), satisfacción del cliente y mantenimiento de la plataforma.
- **MOD-01 Gestión de cuentas de usuarios y autenticación:** Registro, inicio de sesión, verificación de dos factores y recuperación de contraseña.
- **MOD-02 Gestión de eventos:** Publicación y edición de eventos, configuración del cupo y, opcionalmente, del máximo de entradas por cuenta, definición del mapa de asientos y consulta de las ventas propias del organizador.
- **MOD-03 Administración de la plataforma:** Panel de administración, supervisión de eventos publicados, verificación de ventas, atención de consultas y asignación de roles y permisos.
- **MOD-04 Búsqueda y consulta de eventos:** Búsqueda por categoría y ubicación, y consulta del detalle de un evento.
- **MOD-05 Reserva de entradas:** Mapa de asientos o cantidad de entradas, selección de asientos, reserva por 10 minutos y liberación al vencer, sin doble venta.
- **MOD-06 Compras y pagos:** Pago de la reserva con la pasarela, espera de su respuesta, comprobante de compra, cuenta de cobro del vendedor y pago al vendedor en una reventa.
- **MOD-07 Entrada y control de acceso:** Generación del QR de cada entrada, escaneo y validación en el ingreso y rechazo de escaneos repetidos.
- **MOD-08 Reventa y transferencia de entradas:** Publicar, comprar y retirar una oferta de reventa, y transferir la entrada regenerando el QR, con verificación de propiedad.
- **MOD-09 Calificaciones y notificaciones:** Preferencias y alertas de eventos próximos, calificación de eventos y de vendedores.

## 4. Qué NO entra en el alcance

- Comparación de precios entre plataformas: Se evaluó como extensión y se descartó, sin requisitos que la respalden.
- Cobro de comisión por parte de la plataforma.
- Operación y mantenimiento evolutivo de TicketGo después del período de soporte inicial.
- Reembolsos y cancelaciones de entradas: no hay requisitos que los cubran en la línea base.

> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los
> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

_Herramienta libre (diagrams.net, PowerPoint, Excel, a mano, etc.).
Arrastra la imagen/captura directamente a este editor — GitHub la sube
y genera el enlace automáticamente._

<img width="1401" height="1146" alt="EDT C" src="https://github.com/user-attachments/assets/e561fa05-6b34-45b1-ac89-d0b468cc5f88" />


## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto                                         | Ubicación                                                                                          | Contenido, según la rúbrica                                                                                                                                                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extensión del modelo verbal                       | Wiki: `01-Extension-Modelo-Verbal`                                                                 | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo.                                                                                     |
| Tailoring de requisitos (referencia)              | Wiki: `02a-Tailoring-Normativo-Requisitos`                                                         | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo.                                                  |
| Actores                                           | Wiki: `02b-Actores`                                                                                | Actores y roles mencionados o inferibles del modelo verbal y de su extensión.                                                                                                                                                              |
| Necesidades del negocio                           | Wiki: `02c-Necesidades-Negocio`                                                                    | El porqué de alto nivel del proyecto: qué problema de negocio resuelve.                                                                                                                                                                    |
| Necesidades de los interesados                    | Wiki: `02d-Necesidades-Interesados`                                                                | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga.                                                                                               |
| Requisitos de interfaz                            | Wiki: `02e-Requisitos-Interfaz`                                                                    | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.).                                                                                                                      |
| Requisitos funcionales/no funcionales             | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales.                                                                                                                                                   |
| Mapa de procesos (completo)                       | Wiki: `03a-Mapa-Procesos-Caracterizacion`                                                           | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante.                                     |
| Mapa de procesos (clave, generado)                | `docs/mapa-procesos.md`                                                                            | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados.                                                                              |
| Tailoring de planificación (referencia)           | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto`                                             | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo.                                                            |
| Alcance, EDT y entregables                        | Wiki: `04b-Declaracion-Alcance`                                                                    | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente.                                                                |
| Modelo de ciclo de vida                           | Wiki: `04c-Modelo-Ciclo-Vida`                                                                      | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica.                                                                                         |
| Introducción a gestión de riesgos                 | Wiki: `05a-Intro-Gestion-Riesgos`                                                                   | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará.                                                                  |
| Registro de riesgos                               | Issues (label `riesgo`) + Project, vista **Registro de Riesgos**                                   | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto.                                                  |
| Introducción a estimación + FPA/Planning Poker    | Wiki: `06a-Intro-Estimacion`                                                                        | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica                   | Issues (label `actividad`) + Project, vista **Roadmap**                                            | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt.                                                                                                |
| Presupuesto y curva S                             | Wiki: `06b-Presupuesto-Curva-S`                                                                     | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S.                                                                                                                                        |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa`                                                                   | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto.                                            |
| Caracterización de procesos (una por proceso)     | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...)                  | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados.                               |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
