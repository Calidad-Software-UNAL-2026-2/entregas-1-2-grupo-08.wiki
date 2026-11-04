# Paso 2.3 — Necesidades de los Interesados

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

| Interesado | Necesidad | Relacionada con (necesidad de negocio) |
|---|---|---|
| Usuario comprador | Encontrar eventos fácilmente por categoría y ubicación, y comprar de forma rápida | N-1 |
| Usuario comprador | Ver de inmediato que asientos están disponibles y elegir uno con confianza | N-2 |
| Usuario comprador | Tener el asiento asegurado mientras completa el pago, también en reventa | N-2, N-4 |
| Usuario comprador | Pagar de forma segura y que su dinero no se cobre si la compra falla | N-1, N-6|
| Usuario comprador | Recuperar el acceso a su cuenta si olvida su contraseña, sin tener en riesgo sus entradas | N-1, N-6 |
| Usuario comprador | Recibir notificaciones de eventos próximos según sus preferencias | N-6 |
| Usuario comprador | Evaluar eventos y vendedores, y al consultar sus calificaciones antes de comprar | N-4, N-6 |
| Usuario vendedor | Revender entradas que no va a usar de forma rápida y segura | N-1, N-4 |
| Usuario vendedor | Que su entrada se verifique antes de publicarla y quede protegida al transferirse | N-4 |
| Organizador de eventos | Publicar y gestionar sus eventos y ver cómo van sus ventas | N-3 |
| Organizador de eventos | Definir el mapa de asientos de su evento para que los usuarios elijan en él | N-2, N-3 |
| Organizador de eventos | Definir el número máximo de entradas que una cuenta puede comprar por evento | N-3, N-4 |
| Administrador de la plataforma | Gestionar eventos, verificar ventas y atender consultas de los usuarios | N-3, N-6 |
| Administrador de la plataforma | Revisar casos de fraude en la reventa | N-4 |
| Soporte / Servicio al cliente | Atender reclamos de compradores y vendedores, y mediar en disputas en reventa | N-4, N-6 |
| personal de control de acceso | Validar rápido las entradas en el ingreso y detectar códigos ya usados o duplicados | N-4 |
| Usuario con discapacidad | Usar la app con una interfaz accesible (WCAG 2.1), sin depender solo del color | N-2, N-6 |
| Empresas de tecnología | Construir una plataforma escalable, con bases de datos SQL y servicios en la nube | N-5 |
| Pasarela de pago | Recibir solicitudes de cobro y devolver la confirmación o el rechazo de cada transacción | N-1, N-4 |
| Servicio de notificaciones | Recibir las preferencias del usuario para enviar las alertas de eventos próximos | N-6 |
| Servicio de correo electrónico | Recibir la solicitud de envío del enlace de recuperación de contraseña | N-1, N-6 |


> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
