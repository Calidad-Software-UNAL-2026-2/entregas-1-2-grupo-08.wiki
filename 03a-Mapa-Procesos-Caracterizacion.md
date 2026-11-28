# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-*.yml`), que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales** — es decir, los procesos técnicos del ciclo de vida del software (p. ej. Requisitos, Diseño, Implementación, Testing). Los procesos estratégicos y de apoyo **no se representan ahí**: se caracterizan únicamente en esta página.

En resumen:

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos
 La selección respende a tres necesidades del proyecto:
- Coordinar el desarrollo según el plazo previsto
- Controlar los riesgos de la venta y reventa de entradas
- Comprobar que la aplicación funcione en condiciones de alto trafico/demanda

Según los procesos del ciclo de vida de la **ISO/IEC/IEEE 12207:2017**, se seleccionaron los siguientes para el alcance de TicketGo.

| Tipo de proceso | Cantidad | ¿Por qué se seleccionan para nuestro proyecto TicketGo? |
|---|---|---|
| Estratégico | 4 | Planifica el trabajo y da seguimiento al avance del proyecto |
| De apoyo | 4 | Gestiona los riesgos y cambios, mide los resultados y asegura la calidad | 
| Clave / misional | 11 | Cubre el ciclo de vida de la aplicación, desde la identificación de las necesidades de los interesados hasta la operación y el mantenimiento |



## 3. Caracterización de los procesos

### 3.1 Procesos estratégicos



#### **Proceso: Suministro (6.1.2)**
- **Tipo:** Estratégico.
- **Justificación:**  El equipo es el proveedor de la plataforma TicketGo. Si se gana el proyecto, este proceso permite acordar qué se entregará al cliente y cómo se comprobará su aceptación.
- **Entradas:** Enunciado (modelo verbal), sus extensiones, alcance propuesto, requisitos documentados y restricciones de plazo y recursos.
- **Actividades (6.1.2.3)**
  1. Evaluar la viabilidad de TicketGo y preparar la propuesta con alcance, entregables, metas y riesgos.
  2. Si se gana el proyecto, acordar con el cliente las responsabilidades y las evidencias de aceptación, como la invalidación del QR anterior tras una reventa
  3. Dar seguimiento al acuerdo, evaluar los cambios solicitados y entregar la versión con las evidencias y el soporte pactados.
- **Salidas:** Propuesta de suministro y, si se gana el proyecto, acuerdo, cambios aprobados y registro de entrega y aceptación.
- **Recursos:** Equipo del proyecto, registro de requisitos, plan de gestión y contrato previsto en el Paso 8.




#### Proceso: **Gestión de la calidad (6.2.5)**
- **Tipo** — Estratégico.
- **Justificación:**  TicketGo tiene objetivos de calidad que deben orientar las decisiones de desarrollo y entrega. Entre ellos están la disponibilidad durante picos de demanda, la prevención de la doble venta y el rechazo de entradas duplicadas en el ingreso
- **Entradas** — Necesidades del negocio, requisitos no funcionales, riesgos prioritarios y resultados de medición y revisión.
- **Actividades (6.2.5.3)**
  1. Definir los objetivos de calidad y cómo evaluarlos, por ejemplo, para la disponibilidad en horas pico y la prevención de la doble venta
  2. Asignar responsables para revisar los resultados y decidir cómo corregir las desviaciones
  3. Revisar los resultados de medición y aseguramiento de la calidad, y ajustar los procedimientos cuando se requiera
- **Salidas:** Objetivos y criterios de calidad documentados, responsabilidades definidas y acciones de mejora acordadas.
- **Recursos:**  Requisitos no funcionales, registro de riesgos, resultados de pruebas e informes de revisión.
- **Trazabilidad:**  Enunciado y requisitos [RNF-04], [RNF-11] y [RNF-16].




#### **Proceso: Planificación del proyecto (6.3.1)**
- **Tipo:** Estratégico.
- **Justificación:**  Se prevé seis meses de desarrollo. El trabajo debe organizarse de acuerdo con la disponibilidad del equipo y las dependencias entre módulos.
- **Entradas:** Alcance, requisitos por módulo, plazo previsto, riesgos y disponibilidad del equipo del proyecto.
- **Actividades (6.3.1.3)**
  1. Identificar dependencias entre reservas, pagos y reventa
  2. Estimar esfuerzo, duración y recursos, y asignar responsables
  3. Definir los  y sus evidencias, como las pruebas de pago confirmado y rechazado.
- **Salidas:** EDT, cronograma, asignación de responsables y estimaciones de esfuerzo y costo.
- **Recursos:** Equipo del proyecto y GitHub.



#### **Proceso: Evaluación y control del proyecto (6.3.2)**
- **Tipo:**  Estratégico.
- **Justificación:**  Un retraso en reservas o pagos puede afectar la integración, la verificación y la entrega de la reventa.
- **Entradas:**  Plan, metas, estado de las actividades, resultados de revisión y bloqueos.
- **Actividades (6.3.2.3)**
  1. Comparar el avance real con el previsto del proyecto y revisar qué entregables tienen la evidencia necesaria para completar cada meta.
  2. Identificar las causas de las desviaciones y las actividades afectadas. Si se retrasa el acceso a la pasarela de pruebas, distinguir qué comprobaciones pueden adelantarse con respuestas simuladas y cuáles dependen de la conexión con el servicio.
  3. Acordar las acciones correctivas, asignar responsables y revisar su efecto en el siguiente seguimiento.
- **Salidas:** Informes de avance, acciones correctivas y ajustes al plan.
- **Recursos:**  GitHub Issues, GitHub y reuniones de seguimiento.














### 3.2 Procesos de apoyo

#### **Proceso: Gestión de la infraestructura (6.2.2)**
- **Tipo:** De apoyo.
- **Justificación:** El enunciado contempla bases de datos SQL y servicios en la nube. Las pruebas de carga y de ingreso con QR también requieren entornos y dispositivos adecuados.
- **Entradas:** Requisitos de escalabilidad y disponibilidad, especificaciones de interfaces y necesidades de desarrollo, pruebas y operación.
- **Actividades (6.2.2.3)**
  1. Identificar los entornos, la base de datos, los servicios externos y los dispositivos necesarios
  2. Preparar un entorno aislado para probar reservas simultáneas
  3. Revisar la disponibilidad y ajustar la capacidad según los resultados de las pruebas de carga
- **Salidas:** Entornos disponibles, recursos identificados y configuración.
- **Recursos:**  Infraestructura en la nube, base de datos SQL, dispositivos móviles y herramientas de monitoreo y pruebas.



#### **Proceso: Gestión de riesgos (6.3.4)**
- **Tipo:** De apoyo.
- **Justificación:**La doble venta, el uso de un QR ya invalido y las fallas de la pasarela pueden afectar al comprador, al revendedor y al organizador de eventos.
- **Entradas:** Requisitos, reglas de reserva y reventa, interfaces externas y alta demanda/trafico.
- **Actividades (6.3.4.3)**
  1. Identificar causas y consecuencias de riesgos como liberar una entrada mientras se procesa su pago
  2. Valorar probabilidad e impacto, priorizar los riesgos y asignar responsables de su tratamiento
  3. Comprobar con pruebas si las medidas funcionan y actualizar el registro de riesgos
- **Salidas:** Registro de riesgos, valoración, responsables, acciones y evidencias de seguimiento.
- **Recursos:** GitHub Issues, escenarios de prueba.



#### **Proceso: Gestión de la configuración (6.3.5) **
- **Tipo:** De apoyo.
- **Justificación:**: Una regla puede aparecer en la wiki, los requisitos, el diseño y las pruebas. Controlar sus versiones permite identificar qué comportamiento corresponde a cada entrega del proyecto.
- **Entradas:** Documentos, requisitos, diseño, código, pruebas y solicitudes de cambio.
- **Actividades (6.3.5.3)**
  1. Identificar los documentos, el código y las pruebas que corresponden a cada versión
  2. Evaluar y registrar el impacto de los cambios. Un cambio en el vencimiento de la reserva afecta a reservas, pagos y sus pruebas
  3. Comprobar que la entrega corresponda a las versiones revisadas y registrar los cambios
- **Salidas:** Versiones identificadas, historial de cambios y trazabilidad entre requisitos, código y pruebas.
- **Recursos** — Github, wiki y issues de GitHub.


#### **Proceso: Medición (6.3.7)**
- **Tipo:** De apoyo.
- **Justificación:** Los requisitos de disponibilidad, rendimiento y suceso exitoso de los pagos fijan objetivos que deben comprobarse con datos
- **Entradas:** Requisitos no funcionales, sus umbrales, resultados de prueba y registros de operación.
- **Actividades (6.3.7.3)**
  1. Definir los datos, la fuente y el periodo de observación para cada medida
  2. Recopilar y revisar los datos, para pagos distinguir el primer intento de cada compra de sus reintentos
  3. Comparar los resultados con los umbrales y registrar las desviaciones y sus condiciones de medición.
- **Salidas:** Resultados de medición, comparación con umbrales y desviaciones registradas
- **Recursos:** Registros de la aplicación, herramientas de pruebas de carga y hojas de resultados
- **Trazabilidad:** [RNF-04] Disponibilidad en horas pico y [RNF-15] Transacciones de pago exitosas en el primer intento


#### **Proceso: Aseguramiento de la calidad (6.3.8)**
- **Tipo:** De apoyo.
- **Justificación:**  La revisión de los entregables y de la forma en que se elaboran ayuda a detectar inconsistencias antes de que afecten el diseño, el código o enlas pruebas
- **Entradas:** Requisitos, criterios de aceptación, procedimientos, entregables y evidencia de revisión
- **Actividades (6.3.8.3)**
  1. Definir los entregables, los responsables y las evidencias de revisión
  2. Comprobar que se aplicaron los procedimientos acordados, por ejemplo, rastrear la invalidación del QR anterior desde el requisito hasta su caso de prueba
  3. Registrar los hallazgos y comprobar las correcciones antes de cerrar la revisión
- **Salidas:** Registros/informes de revisión, hallazgos y evidencias de corrección
- **Recursos:** Revisión entre integrantes del equipo, listas de verificación, criterios de aceptación, wiki e issues











### 3.3 Procesos clave / misionales

#### **Proceso: Análisis del negocio (6.4.1)**
- **Tipo:** Clave o misional.
- **Justificación:**  La propuesta debe explicar qué problema resuelve TicketGo y por qué su alcance responde a las necesidades del negocio
- **Entradas:** Enunciado (Modelo verbal), extensión del modelo verbal y necesidades registradas en el paso 2(necesidades del negocio)
- **Actividades (6.4.1.3)**
  1. Precisar los problemas de las filas, la falta de visibilidad del inventario y el fraude en la reventa
  2. Relacionar esos problemas con la compra móvil, el mapa de asientos, la reserva y la transferencia segura
  3. Justificar el alcance a partir de las necesidades documentadas, incluida la exclusión de la comparación de precios.
- **Salidas:** Problema de negocio definido, capacidades esperadas y justificación del alcance propuesto.
- **Recursos:**  Enunciado, modelo verbal (extensiones) y necesidades del negocio del Paso 2.






#### **Proceso: Definición de necesidades y requisitos de los interesados (6.4.2)**
- **Tipo:**Clave o misional.
- **Justificación:** Cada actor usa TicketGo para un fin distinto. La propuesta debe identificar qué necesita lograr y en qué condiciones.
- **Entradas:** Necesidades del negocio, actores identificados y extensiones del modelo verbal.
- **Actividades (6.4.2.3)**
  1. Identificar a los interesados y describir en qué condiciones usan TicketGo
  2. Revisar qué necesita cada actor en escenarios compartidos, como publicar, adquirir y validar una entrada revendida
  3. Aclarar las necesidades y vincularlas con los objetivos del negocio
- **Salidas:**Actores, escenarios de uso y necesidades de los interesados con trazabilidad.
- **Recursos:** Paso 2: Actores, necesidades del negocio y necesidades de los interessdos.



#### **Proceso: Definición de requisitos de sistema/software (6.4.3)**
- **Tipo:** Clave o misional.
- **Justificación:** Los módulos necesitan reglas observables y condiciones de calidad que permitan diseñar el sistema y comprobar su cumplimiento
- **Entradas:**  Necesidades de los interesados, modelo verbal extendido, restricciones y objetivos de calidad.
- **Actividades (§6.4.3.3)**
  1. Obtener los requisitos funcionales, no funcionales y de interfaz, y vincularlos con su origen
  2. Precisar las reglas observables. Al vencer los diez minutos, liberar la reserva si no hay un pago en curso. Si la pasarela sigue procesándolo, esperar el resultado definitivo.
  3. Revisar la coherencia entre módulos y comprobar que los criterios y umbrales se puedan evaluar.
- **Salidas:** Especificación por módulos, con criterios de aceptación, requisitos de interfaz y trazabilidad.
- **Recursos:** GitHub Issues, registro de requisitos y paso 2 wiki requisitos de interfaz
- **Trazabilidad:** Extensión 1, [MOD-05], [RF-19] y [RF-21].



#### **Proceso: Definición de la arquitectura (6.4.4)**

- **Tipo:** Clave o misional.
- **Justificación:**  La aplicación, los servicios, la base de datos y la pasarela deben mantener información coherente sobre la disponibilidad, las compras y la propiedad de cada entrada
- **Entradas:** Requisitos funcionales, requisitos de rendimiento, disponibilidad y seguridad, e interfaces externas
- **Actividades (6.4.4.3)**
  1. Identificar qué componentes controlan el inventario, reciben el resultado del pago y gestionan la reventa
  2. Comparar alternativas con escenarios como dos solicitudes simultáneas sobre el último asiento
  3. Documentar la alternativa elegida, sus interfaces y cómo responde a los requisitos de seguridad, disponibilidad y prevención de la doble venta
- **Salidas:** Vistas de arquitectura, responsabilidades de los componentes, interfaces y decisiones justificadas.
- **Recursos:** Diagramas de arquitectura, requisitos y documentación de interfaces.



#### **Proceso: Definición del diseño (6.4.5)**
- **Tipo:**  Clave o misional.
- **Justificación:** Los desarrolladores necesitan conocer los datos, estados y reglas de cada componente antes de implementar los flujos
- **Entradas:**  Arquitectura seleccionada, requisitos, criterios de aceptación y especificaciones de interfaz.
- **Actividades (6.4.5.3)**
  1. Diseñar las pantallas y los datos para eventos con asientos numerados y eventos de cupo general
  2. Detallar los estados de reserva, pago y reventa, incluida la invalidación del QR viejo al transferir la entrada
  3. Revisar el diseño frente a los criterios de aceptación de pagos tardíos y enlaces vencidos
- **Salidas:**  Diseños de interfaz, modelos de datos, estados y reglas
- **Recursos:** Prototipos, diagramas de estados, documentación y guía WCAG 2.1.





#### **Proceso: Implementación (6.4.7)**
- **Tipo:** Clave o misional.
- **Justificación:**  Permite construir los componentes necesarios para publicar eventos, reservar, comprar, revender y controlar el ingreso.
- **Entradas:** Diseños, requisitos priorizados y criterios de aceptación.
- **Actividades (6.4.7.3)**
  1. Preparar el entorno y los datos de prueba de cada componente.
  2. Programar las reglas y comprobar por separado operaciones como descontar y restituir cupos al reservar y liberar entradas.
  3. Corregir los defectos y registrar la versión y los resultados de prueba para integración.
- **Salidas:** Componentes implementados, código con su versión y resultados de pruebas individuales
- **Recursos:** Equipo del proyecto, entorno de desarrollo, repositorio Git y base de datos de pruebas
















> Recuerde: estos procesos, además de caracterizarse aquí, deben quedar representados en `docs/mapa-procesos.md` mediante el workflow de GitHub Actions correspondiente (flujo único o paralelo, según el modelo de ciclo de vida) — ver el `README.md` del repositorio.


## 4. Diagrama del mapa de procesos

Elabore un diagrama (herramienta libre) que muestre los tres tipos de procesos y su relación entre sí, y arrástrelo directamente a este editor — GitHub lo sube y genera el enlace automáticamente.

<!-- Arrastra aquí la imagen del mapa de procesos -->
