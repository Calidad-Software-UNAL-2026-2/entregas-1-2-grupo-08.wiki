# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

## Extensión 1 — Reserva temporal de asientos

### Funcionalidad adicional propuesta por el equipo
Cuando un usuario selecciona uno o varios asientos e inicia el proceso de compra, el sistema los reserva a su nombre durante 10 minutos. Mientras dure la reserva, ningún otro usuario puede seleccionar/comprar los asientos. Si la compra no se completa dentro de ese tiempo, la reserva expira (sesión de compra) y los asientos vuelven a estar disponibles.
Si la reserva vence mientras la pasarela de pago está procesando una transacción, el sistema espera la respuesta de la pasarela antes de liberar los asientos. Si el pago se confirma, la compra es válida, si es rechazado o no se confirma, los asientos se liberan y no se realiza ningún cobro.
### Requisito de calidad asociado
*Fiabilidad:* el sistema debe registrar 0 casos de doble venta, es decir ningún  asiento puede venderse a más de un usuario.
### Justificación de la decisión
Evita que dos usuarios intenten comprar la misma boleta al mismo tiempo. La reserva crea un margen de tiempo exclusivo para que cada comprador finalice su compra.



## Extensión 2 — Mapa visual de asientos

### Funcionalidad adicional propuesta por el equipo
El sistema muestra un mapa visual del lugar del evento en el que se distinguen los asientos disponibles de los no disponibles, diferenciados por color y por una etiqueta. El usuario puede seleccionar directamente sobre el mapa el asiento que desea comprar. Cuando el evento no cuenta con asientos numerados, el sistema no muestra el mapa y presenta únicamente la cantidad de boletas disponibles.

### Requisito de calidad asociado
*Usabilidad:* Al menos el 90% de los usuarios de prueba debe poder seleccionar un asiento en el mapa sin ayuda en menos de 30 segundos y el 100 % de los asientos no disponibles debe mostrar la etiqueta además del color.


### Justificación de la decisión
El enunciado señala la falta de transparencia en la disponibilidad de asientos como una de las principales problemáticas, La etiqueta, además del color, responde a las pautas de accesibilidad WCAG 2.1 exigidas. El mapa permite al usuario ver de inmediato la disponibilidad y elegir con confianza y tranquilidad durante este margen de tiempo (ver extensión 1).
