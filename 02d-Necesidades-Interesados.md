# Paso 2.3 — Necesidades de los Interesados

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._


Interesado | Necesidad | Relacionada con (necesidad de negocio)
-- | -- | --
Usuario final | Encontrar eventos fácilmente por categoría y ubicación, y comprar de forma rápida | N-1
Usuario final | Registrarse e iniciar sesión de forma sencilla | N-1, N-5, N-7
Usuario final | Ver de inmediato qué asientos están disponibles y elegir uno con confianza | N-2
Usuario final | Tener el asiento asegurado mientras completa el pago, también en reventa | N-2, N-4
Usuario final | Pagar de forma segura y que no se les cobre si la compra falla | N-1, N-7
Usuario final | Recuperar el acceso a su cuenta si olvidan su contraseña, sin poner en riesgo sus entradas | N-7
Usuario final | Recibir notificaciones de eventos próximos según sus preferencias | N-6
Usuario final | Evaluar eventos y vendedores, y consultar las calificaciones de los vendedores antes de comprar | N-4, N-6
Usuario final | Usar la app con una interfaz accesible (WCAG 2.1), también con alguna discapacidad y sin depender solo del color | N-2, N-6
Usuario final | Que la app cargue y responda rápido y esté disponible, incluso en eventos de alta demanda | N-6, N-8
Usuario vendedor (revendedor) | Revender entradas que no va a usar de forma rápida y segura | N-1, N-4
Usuario vendedor (revendedor) | Publicar su entrada tras una verificación de propiedad y transferirla de forma protegida | N-4
Usuario vendedor (revendedor) | Recibir de forma segura el dinero de la entrada vendida | N- 4, N-7
Organizador de eventos | Publicar y gestionar sus eventos y ver cómo van sus ventas | N-3
Organizador de eventos | Definir el mapa de asientos de su evento para que los usuarios elijan en él | N-2, N-3
Organizador de eventos | Definir el número máximo de entradas que una cuenta puede comprar por evento | N-3, N-4
Administrador de la plataforma | Gestionar eventos, verificar ventas y atender las consultas de los usuarios | N-3, N-6
Personal de control de acceso | Validar de forma eficiente las entradas en el ingreso y detectar códigos ya usados o duplicados mediante el lector QR de la aplicación | N-4
Empresas de tecnología | Contar con requisitos claros para construir una plataforma escalable, con bases de datos SQL y servicios en la nube | N-5, N-8
Pasarela de pago | Recibir solicitudes de cobro y devolver la confirmación o el rechazo de cada transacción | N-1, N-7
Servicio de notificaciones | Recibir las preferencias del usuario para enviar las alertas de eventos próximos | N-6
Servicio de correo electrónico | Recibir la solicitud de envío del enlace de recuperación de contraseña | N-7



> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
