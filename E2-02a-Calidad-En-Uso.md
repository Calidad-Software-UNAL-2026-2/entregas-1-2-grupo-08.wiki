# Entrega 2 · Paso 2a — Calidad en uso

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 2 se documenta en esta página. La calidad en uso siempre se define para **un usuario, una tarea y un contexto** determinados (ISO/IEC 25010:2011 y medidas de la ISO/IEC 25022:2016).

---

## 1. Escenarios de uso

Cada escenario indica el **actor** (de la Entrega 1, página [[02b-Actores]]), la **tarea** que realiza y las **condiciones** en que la realiza (dispositivo, entorno, restricciones del dominio). Cada medida de la sección 3 se asocia a uno de estos escenarios; un mismo escenario puede servir para varias medidas.

| Escenario | Actor | Tarea | Condiciones |
|---|---|---|---|
| ESC-01 | Usuario final | Elegir asientos en el mapa visual, reservarlos (10 minutos) y pagar por la pasarela hasta recibir el QR| Celular o computador, apertura de taquilla de un evento con mucha demanda, la reserva expira a los 10 minutos |
| ESC-02 | Usuario vendedor | Publicar una entrada en reventa, pasar la verificación antifraude y transferirla al comprador con un QR nuevo | Celular, días antes del evento, la entrada debe ser válida y el QR anterior queda invalidado |
| ESC-03 | Personal de control de acceso | Escanear el QR del asistente con la cámara del celular y validar el ingreso | Entrada del evento con fila de gente, poca luz, conexión a internet estable. |
| ESC-04 | Organizador | Crear un evento, definir zonas y precios, y publicarlo | Computador, antes de abrir la venta, debe cargar el mapa de asientos del recinto |
| ESC-05 | Usuario final | Recuperar la contraseña con el enlace de un solo uso | Celular o computador, el usuario no recuerda la clave, el enlace vence a los 15 min |
| ESC-06 | Administrador | Revisar y bloquear una publicación de reventa sospechosa de fraude | Computador, después de una alerta del antifraude, debe actuar antes de que se concrete la venta |

## 2. Selección de características de calidad en uso

Seleccione **como mínimo tres (3)** de las cinco características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes.

| Característica | ¿Se incluye? (Sí / No) | Justificación |
|---|---|---|
| Efectividad | Sí | En los escenarios el usuario tiene que lograr completar la tarea (comprar la entrada, revender, validar el QR, recuperar la clave). Si la tarea falla, el sistema no sirve para lo que se hizo. |
| Eficiencia | Sí | Los RNF piden tiempos de respuesta bajos y alta concurrencia. La reserva de asientos dura solo 10 minutos y en la entrada del evento hay fila, entonces el tiempo de la tarea importa. |
| Satisfacción | Sí | La compra y la reventa son voluntarias, y el usuario puede irse a otra plataforma si la experiencia es mala. El RNF de usabilidad pide una meta de satisfacción medible con SUS.|
| Ausencia de riesgo | Sí | La plataforma maneja pagos y reventa de entradas, entonces hay riesgo económico para el comprador (fraude, QR duplicado). Es un riesgo identificado en el modelo verbal y su extensión. |
| Cobertura del contexto | No | El sistema se usa solo en web y celular con internet, por parte de los actores ya definidos. No hay un requisito de operar en otros contextos (por ejemplo sin conexión) que haya que medir en esta entrega. |

## 3. Medidas de calidad en uso

Como mínimo **una medida de la ISO/IEC 25022:2016 por característica seleccionada** (mínimo 3 en total). El objetivo usa la plantilla de Basili, desde el punto de vista del actor del escenario: *"Analizar [el sistema o módulo] con el propósito de evaluarlo con respecto a [característica], desde el punto de vista de [actor], en el contexto de [escenario]"*.

| Característica | Objetivo (Basili) | Medida 25022 (código y nombre) | Escenario | Métrica y definición operativa | Escala | Umbral y justificación | Características de producto (Paso 1) que la influyen |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

> **Nota:** para *Satisfacción* puede usarse, por ejemplo, el cuestionario **SUS** visto en clase, con su tabla de interpretación como referencia para el umbral.
>
> **Recuerde:** la calidad de producto influye en la calidad en uso, pero no la garantiza. En la última columna enlace los issues `[CAR-XX]` del Paso 1 con su número precedido de `#`.
