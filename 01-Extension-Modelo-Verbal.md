# Paso 1 — Extensión del Modelo Verbal

>Las siguientes son extensiones del modelo verbal propuestas por el equipo, estas no hacen parte de forma explicita en el enunciado original.

---

## Extensión 1 - Reserva temporal de asientos

### Funcionalidad adicional propuesta por el equipo
Cuando un usuario selecciona uno o varios asientos e inicia el proceso de compra, el sistema los reserva a su nombre durante 10 minutos. Mientras dure la reserva, ningún otro usuario puede seleccionar ni comprar esos asientos. Si la compra no se completa dentro de ese tiempo, la reserva expira  y los asientos vuelven a estar disponibles. En los eventos sin asientos numerados, el sistema reserva una cantidad de boletas en lugar de asientos específicos. La reserva aplica también a la compra de entradas ofrecidas en reventa.
Si la reserva vence mientras la pasarela de pago está procesando una transacción, el sistema espera la respuesta de la pasarela antes de liberar los asientos. Si el pago se confirma, la compra es válida,si es rechazado o no se confirma, los asientos se liberan y no se realiza ningún cobro.
Quien publique el evento define el número máximo de asientos o entradas que una misma cuenta puede comprar para ese evento.

### Requisito de calidad asociado
**Fiabilidad:** el sistema debe registrar cero casos de doble venta, es decir, ningún asiento ni entrada puede venderse a más de un único usuario para su uso, incluso en momentos de alta demanda.

### Justificación de la decisión
Evita que dos usuarios intenten comprar el mismo asiento al mismo tiempo, pues la reserva crea un margen exclusivo para que cada comprador finalice su compra. Esta es necesaria en eventos demandantes y/o populares ya que muchos usuarios pueden competir por las mismas entrada al mismo tiempo. 

---

## Extensión 2 - Mapa visual de asientos

### Funcionalidad adicional propuesta por el equipo
El sistema muestra un mapa visual del lugar del evento en el que se distinguen los asientos disponibles de los no disponibles, diferenciados por color y por una etiqueta. Los asientos reservados por otro usuario se muestran como no disponibles (de otro color y la etiqueta no disponible). El usuario puede seleccionar directamente sobre el mapa el asiento que desea comprar. Cuando el evento no cuenta con asientos numerados, el sistema no muestra el mapa y presenta únicamente la cantidad de boletas disponibles a ese evento

### Requisito de calidad asociado
**Usabilidad:** Al menos el 90 % de los usuarios debe poder seleccionar un asiento en el mapa sin ayuda en menos de 30 segundos, y el 100 % de los asientos no disponibles debe mostrar la etiqueta además del color

**Eficiencia en el desempeño:** El mapa debe reflejar los cambios de disponibilidad (se debe actualizar constantemente) en un máximo de 10 segundos, si el asiento ya fue reservado por otro usuario, el sistema rechaza la selección e informa al usuario.

### Justificación de la decisión
El modelo verbal señala la falta de transparencia en la disponibilidad de asientos como una de las principales problemáticas del proceso de compra. El mapa permite al usuario ver la disponibilidad y elegir con tranquilidad durante el tiempo de reserva (ver Extensión 1). La etiqueta, además del color, responde a las pautas de accesibilidad WCAG 2.1 exigidas en el enunciado, y la actualización rápida evita que el usuario vea libres asientos que otro ya reservó.

---

## Extensión 3 - Verificación antifraude en la reventa

### Funcionalidad adicional propuesta por el equipo
Cuando un usuario publica una entrada para reventa, el sistema verifica que la boleta le pertenezca y que no esté publicada en otra oferta activa. Cada entrada tiene un código QR único. Cuando la entrada se transfiere a un nuevo comprador, el sistema invalida el QR anterior y genera uno nuevo, para que el vendedor original no pueda ingresar al evento con esa entrada.Al ingresar al evento, el personal de acceso escanea el código QR, el sistema valida que sea vigente y no se haya usado, lo marca como usado  y rechaza cualquier escaneo posterior de ese código.

### Requisito de calidad asociado
**Seguridad:** el sistema debe registrar 0 casos de boletas duplicadas aceptadas en el ingreso al evento  y el 100% de las publicaciones de reventa debe pasar la verificación de propiedad antes de quedar visible para otros usuarios.

### Justificación de la decisión
El enunciado permite que los usuarios vendan sus entradas no utilizadas, pero no define cómo evitar estafas, como vender una misma boleta varias veces o seguir usándola después de venderla. Esta extensión protege a los compradores y refuerza la confianza en la comunidad que busca el enunciado con el sistema de calificaciones y la meta de satisfacción superior al 90%.

---

## Extensión 4 - Recuperación de contraseña

### Funcionalidad adicional propuesta por el equipo
El usuario puede recuperar el acceso a su cuenta cuando olvida su contraseña, mediante un proceso de verificación de identidad desde un enlace enviado al correo registrado de la cuenta que redirecciona a una página que le permitirá establecer una nueva contraseña. Si la cuenta tiene activada la autenticación de dos factores, la recuperación no la omite.

### Requisito de calidad asociado
**Seguridad:** el proceso de recuperación debe verificar la identidad del usuario antes de permitir el cambio de contraseña, usar un enlace de un solo uso que vence a los 15 minutos, transmitirse con cifrado SSL y mantener la autenticación de dos factores exigida en el enunciado.

### Justificación de la decisión
El enunciado incluye registro, inicio de sesión y autenticación de dos factores, pero no recuperación de acceso. Sin esa recuperación, los usuarios que pierden su contraseña quedan sin acceso a su cuenta y a sus boletas. El proceso debe ser seguro para que no sirva para suplantar cuentas y poner en riesgo entradas ya compradas que residen en la cuenta

---

## Aclaraciones al enunciado (Ambigüedades encontradas)  
- Se entiende que la venta de entradas no utilizadas ocurre entre usuarios registrados dentro de la plataforma, y que cada venta es la compra de una oferta publicada.  
- Se entiende que el pago de una entrada en reventa lo cobra la plataforma al comprador mediante la pasarela de pago, y que la misma pasarela transfiere el dinero al vendedor según sus datos de vendedor.  
- Se entiende que los organizadores de eventos son usuarios de la plataforma que publican sus propios eventos, definen el mapa de asientos y el número máximo de entradas por cuenta, y que el administrador los gestiona y verifica desde el panel de control.  
- Se identifica al personal de control de acceso del evento como un actor adicional que valida las entradas al ingreso escaneando el código QR con la cámara de la misma aplicación móvil.

