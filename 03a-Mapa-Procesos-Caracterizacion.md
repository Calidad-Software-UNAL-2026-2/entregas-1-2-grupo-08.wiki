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


















### 3.3 Procesos clave / misionales

> Recuerde: estos procesos, además de caracterizarse aquí, deben quedar representados en `docs/mapa-procesos.md` mediante el workflow de GitHub Actions correspondiente (flujo único o paralelo, según el modelo de ciclo de vida) — ver el `README.md` del repositorio.

_(pegue aquí un bloque del molde por cada proceso clave seleccionado)_

## 4. Diagrama del mapa de procesos

Elabore un diagrama (herramienta libre) que muestre los tres tipos de procesos y su relación entre sí, y arrástrelo directamente a este editor — GitHub lo sube y genera el enlace automáticamente.

<!-- Arrastra aquí la imagen del mapa de procesos -->
