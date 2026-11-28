# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._


Sistema/Servicio externo | Tipo de interacción | Justificación/Origen
-- | -- | --
Pasarela de pago | Consumo de API externa: el sistema envía la solicitud de cobro al comprador y recibe la confirmación o el rechazo de la transacción. En las reventas, una vez completada la transferencia de la entrada, ordena a la misma pasarela el pago al vendedor. Si la reserva vence durante un pago, espera la respuesta de la pasarela antes de liberar los asientos. La comunicación va cifrada con SSL. | Explícito: el modelo verbal exige integración con pasarelas de pago y un sistema de pago seguro; Extensión 1 (vencimiento durante el pago) y el pago al vendedor (aclaraciones).
Servicio de notificaciones | Consumo de servicio externo: el sistema envía las alertas de eventos próximos según las preferencias del usuario final | Inferido: el modelo verbal pide notificaciones de eventos próximos, pero no nombra un servicio.
Servicio de correo electrónico | Consumo de servicio externo: envía al correo registrado del usuario el enlace de un solo uso (vence a los 15 minutos) para restablecer la contraseña. | Inferido de la Extensión 4.
Cámara del dispositivo móvil | Acceso a hardware mediante el sistema operativo: la app solicita permiso de cámara, lee el código QR de la entrada y consulta al sistema si es vigente y no está usado, si lo está, el sistema lo marca como usado. | Inferido de la Extensión 3. (ver en aclaraciones).


