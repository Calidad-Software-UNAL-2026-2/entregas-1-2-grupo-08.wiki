# Entrega 2 · Paso 2a — Calidad en uso

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 2 se documenta en esta página. La calidad en uso siempre se define para **un usuario, una tarea y un contexto** determinados (ISO/IEC 25010:2011 y medidas de la ISO/IEC 25022:2016).

---

## 1. Escenarios de uso

Cada escenario indica el **actor** (de la Entrega 1, página [[02b-Actores]]), la **tarea** que realiza y las **condiciones** en que la realiza (dispositivo, entorno, restricciones del dominio). Cada medida de la sección 3 se asocia a uno de estos escenarios; un mismo escenario puede servir para varias medidas.

| Escenario | Actor | Tarea | Condiciones |
|---|---|---|---|
| ESC-01 | Usuario final | Elegir asientos en el mapa visual, reservarlos (10 minutos) y pagar por la pasarela hasta recibir el QR| Celular o computador, apertura de taquilla de un evento con mucha demanda, la reserva expira a los 10 minutos |
| ESC-02 | Usuario vendedor | Publicar una entrada en reventa, pasar la verificación antifraude y transferirla al comprador con un QR nuevo | Celular, días antes del evento, la entrada debe ser válida y el QR anterior queda invalidado |
| ESC-03 | Personal de control de acceso | Escanear el QR del asistente con la cámara del celular y validar el ingreso | Entrada del evento con fila de gente, poca luz, conexión a internet inestable |
| ESC-04 | Organizador | Crear un evento, definir zonas y precios, y publicarlo | Computador, antes de abrir la venta, debe cargar el mapa de asientos del recinto |
| ESC-05 | Usuario final | Recuperar la contraseña con el enlace de un solo uso | Celular o computador, el usuario no recuerda la clave, el enlace vence a los 15 min |
| ESC-06 | Administrador | Revisar y bloquear una publicación de reventa sospechosa de fraude | Computador, después de una alerta del antifraude, debe actuar antes de que se concrete la venta |

## 2. Selección de características de calidad en uso

Seleccione **como mínimo tres (3)** de las cinco características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes.

| Característica | ¿Se incluye? (Sí / No) | Justificación |
|---|---|---|
| Efectividad | Sí | En los escenarios el usuario tiene que lograr completar la tarea (comprar la entrada, revender, validar el QR, recuperar la clave). Si la tarea falla, el sistema no sirve para lo que se hizo. |
| Eficiencia | Sí | Los RNF piden tiempos de respuesta bajos y alta concurrencia. La reserva de asientos dura solo 10 minutos y en la entrada del evento hay fila, entonces el tiempo de la tarea importa. |
| Satisfacción | Sí | La compra y la reventa son voluntarias, y el usuario puede irse a otra plataforma si la experiencia es mala. Los RNF de usabilidad (accesibilidad WCAG #51 y selección de asiento sin ayuda #58) buscan una experiencia fácil, y la satisfacción permite comprobar si el usuario la percibe así.|
| Ausencia de riesgo | Sí | La plataforma maneja pagos y reventa de entradas, entonces hay riesgo económico para el comprador (fraude, QR duplicado). Es un riesgo identificado en el modelo verbal y su extensión. |
| Cobertura del contexto | No | El sistema se usa solo en web y celular con internet, por parte de los actores ya definidos. No hay un requisito de operar en otros contextos (por ejemplo sin conexión) que haya que medir en esta entrega. |

## 3. Medidas de calidad en uso

Como mínimo **una medida de la ISO/IEC 25022:2016 por característica seleccionada** (mínimo 3 en total). El objetivo usa la plantilla de Basili, desde el punto de vista del actor del escenario: *"Analizar [el sistema o módulo] con el propósito de evaluarlo con respecto a [característica], desde el punto de vista de [actor], en el contexto de [escenario]"*.

| Característica | Objetivo (Basili) | Medida 25022 (código y nombre) | Escenario | Métrica y definición operativa | Escala | Umbral y justificación | Características de producto (Paso 1) que la influyen |
|---|---|---|---|---|---|---|---|
|Efectividad | Analizar el flujo de compra con el propósito de evaluarlo con respecto a la efectividad, desde el punto de vista del usuario final, en el contexto de ESC-01 | Ef-1-G Tasks completed | ESC-01 | X = A/B. A = compras completadas correctamente sin ayuda. B = compras iniciadas (sin contar reservas vencidas por tiempo) | Razón | X ≥ 90 %. Coherente con los RNF #58 (90 % elige asiento sin ayuda) y #60 (95 % de pagos exitosos al primer intento); al incluir ambas etapas se toma el menor valor | #101, #99 |
|Efectividad| Analizar el escaneo del QR con el propósito de evaluarlo con respecto a la efectividad, desde el punto de vista del personal de control de acceso, en el contexto de ESC-03 | Ef-4-G Tasks with errors | ESC-03 | X = A/B. A = escaneos con error. B = escaneos totales | Razón | X ≤ 1 %. Un error deja pasar a alguien sin entrada válida o rechaza a uno válido | #101 |
|Efectividad| Analizar la publicación de eventos con el propósito de evaluarla con respecto a la efectividad, desde el punto de vista del organizador, en el contexto de ESC-04 |Ef-1-G Tasks completed | ESC-04 | X = A/B. A = eventos publicados correctamente sin ayuda. B = eventos intentados | Razón | X ≥ 90 %. Valor propuesto por el equipo | #101 |
|Efectividad| Analizar la recuperación de contraseña con el propósito de evaluarla con respecto a la efectividad, desde el punto de vista del usuario final, en el contexto de ESC-05 | Ef-1-G Tasks completed | ESC-05 | X = A/B. A = recuperaciones completadas con el enlace de un solo uso. B = recuperaciones iniciadas | Razón | X ≥ 95 %. Valor propuesto por el equipo | #101 |
|Eficiencia| Analizar el flujo de compra con el propósito de evaluarlo con respecto a la eficiencia, desde el punto de vista del usuario final, en el contexto de ESC-01 | Ey-1-G Task time | ESC-01 | X = T. T = tiempo desde elegir el asiento hasta recibir el QR en una compra exitosa | Razón (minutos) | T ≤ 5 min. La reserva dura 10 min, se deja margen. La selección del asiento tiene su propia meta en #58 (menos de 30 s)  | #98 |
|Eficiencia| Analizar la validación del QR con el propósito de evaluarla con respecto a la eficiencia, desde el punto de vista del personal de control de acceso, en el contexto de ESC-03 | Ey-1-G Task time | ESC-03 | X = T. T = tiempo por escaneo exitoso | Razón (segundos) | T ≤ 3 s. Para que la fila fluya | #98 |
|Satisfacción| Analizar la plataforma con el propósito de evaluarla con respecto a la satisfacción, desde el punto de vista del usuario final y del usuario vendedor, en el contexto de ESC-01 y ESC-02 | SUs-1-G Overall satisfaction | ESC-01, ESC-02 | X = ΣAi. Ai = respuesta a cada pregunta del cuestionario SUS, escalado de 0 a 100 | Razón | X ≥ 80. Valor propuesto por el equipo: en la escala SUS, 80 o más se considera una buena puntuación. Ningún RNF lo fija, pero complementa los de usabilidad #51 y #58. Se interpreta con la tabla de SUS vista en clase| #101 |
|Ausencia de riesgo| Analizar la reventa de entradas con el propósito de evaluarla con respecto a la ausencia de riesgo, desde el punto de vista del usuario final comprador, en el contexto de ESC-02 | REc-8-G Errors with economic consequences | ESC-02 | X = A/B. A = transacciones de reventa con error de consecuencia económica (entrada fraudulenta aceptada, cobro duplicado). B = transacciones de reventa totales | Razón | X = 0 % para fraude aceptado. Una entrada falsa significa pérdida de dinero para el comprador | #100 |
|Ausencia de riesgo| Analizar la moderación de reventas con el propósito de evaluarla con respecto a la ausencia de riesgo, desde el punto de vista del administrador, en el contexto de ESC-06 | REc-8-G Errors with economic consequences (adaptada) | ESC-06 | X = A/B. A = publicaciones fraudulentas que llegaron a venderse. B = publicaciones fraudulentas detectadas | Razón | X = 0 %. Una vez detectada, la publicación debe bloquearse antes de la venta | #100 |

Las medidas se tomaron de ISO/IEC 25022:2016, capítulo 8. Para la característica Ausencia de riesgo se eligió solo la subcaracterística de riesgo económico, porque el sistema no tiene riesgos de salud y seguridad ni ambientales relevantes. De ese grupo se usó REc-8-G, que mide errores con consecuencias económicas. Las medidas REc-1-G a REc-4-G (ROI, desempeño del negocio, etc.) se excluyen porque evalúan resultados del negocio y no la calidad del producto. En satisfacción se usó la medida general SUs-1-G, y las otras medidas generales (SUs-2-G a SUs-6-G, STr-1-G, SPl-1-G, SCo-1-G) se excluyen en esta entrega por el alcance del curso. La medida del ESC-06 es una adaptación de REc-8-G y se justifica porque el denominador son las publicaciones fraudulentas detectadas en vez de las transacciones totales.

> **Nota:** para *Satisfacción* puede usarse, por ejemplo, el cuestionario **SUS** visto en clase, con su tabla de interpretación como referencia para el umbral.
>
> **Recuerde:** la calidad de producto influye en la calidad en uso, pero no la garantiza. En la última columna enlace los issues `[CAR-XX]` del Paso 1 con su número precedido de `#`.
