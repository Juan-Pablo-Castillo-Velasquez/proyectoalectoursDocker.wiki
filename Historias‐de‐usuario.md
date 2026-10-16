# Historias de usuario

Historias de usuario de AlekTours. Cada una tiene su rama `feature/HU-XX-descripcion`, creada desde `develop`.

## Cliente y sitio público

| ID | Historia | Rama | Estado |
| --- | --- | --- | --- |
| HU-01 | Como cliente, quiero iniciar sesión con mi correo y contraseña, para acceder a mi cuenta de forma segura. | `feature/HU-01-login-por-correo` | Implementada |
| HU-02 | Como cliente, quiero recuperar mi contraseña por correo, para volver a entrar si la olvido. | `feature/HU-02-recuperar-contrasena` | Implementada |
| HU-03 | Como visitante, quiero iniciar sesión o registrarme desde ventanas emergentes, para no salir de la página que estoy viendo. | `feature/HU-03-modales-login-registro` | Implementada |
| HU-04 | Como visitante, quiero ver una página de inicio con ofertas y beneficios, para conocer la agencia y sus destinos. | `feature/HU-04-rediseno-home` | Implementada |
| HU-05 | Como visitante, quiero leer y enviar reseñas de viajeros, para decidir con confianza. | `feature/HU-05-resenas-testimonios` | Implementada |
| HU-06 | Como cliente, quiero buscar hoteles por destino, fechas y huéspedes con disponibilidad real, para encontrar alojamiento libre. | `feature/HU-06-busqueda-hoteles` | Implementada |
| HU-07 | Como cliente, quiero ver el detalle de un hotel con sus habitaciones, características y fechas ocupadas, para elegir mi habitación. | `feature/HU-07-detalle-hotel` | Implementada |
| HU-08 | Como cliente, quiero ver el detalle de un paquete turístico, para conocer qué incluye. | `feature/HU-08-detalle-paquete` | Implementada |
| HU-09 | Como cliente, quiero guardar hoteles en favoritos, para encontrarlos después. | `feature/HU-09-favoritos` | Implementada |

## Reservas y pagos

| ID | Historia | Rama | Estado |
| --- | --- | --- | --- |
| HU-10 | Como cliente, quiero reservar una habitación con el precio real y validación de disponibilidad, para asegurar mi estadía. | `feature/HU-10-flujo-reserva-hotel` | Implementada |
| HU-11 | Como cliente, quiero pagar mi reserva con distintos métodos de pago (pago simulado), para confirmar mi viaje. | `feature/HU-11-pagos-simulados` | Implementada |
| HU-12 | Como cliente, quiero guardar métodos de pago protegidos con un PIN, para pagar más rápido. | `feature/HU-12-metodos-pago-guardados` | Implementada |
| HU-13 | Como cliente, quiero ver mis reservas en un calendario y en un historial con filtros, para dar seguimiento a mis viajes. | `feature/HU-13-mis-reservas-calendario` | Implementada |
| HU-14 | Como cliente, quiero compartir los datos de mi reserva, para enviarlos a mis acompañantes. | `feature/HU-14-compartir-reserva` | Implementada |
| HU-15 | Como cliente, quiero recibir notificaciones sobre cambios en mis reservas y resoluciones de cancelación, para estar informado. | `feature/HU-15-notificaciones-cliente` | Implementada |

## Panel administrativo

| ID | Historia | Rama | Estado |
| --- | --- | --- | --- |
| HU-16 | Como administrador, quiero un panel con menú lateral y encabezado, para navegar entre los módulos. | `feature/HU-16-admin-layout-sidebar` | Implementada |
| HU-17 | Como administrador, quiero un dashboard con indicadores reales, para ver el estado del negocio. | `feature/HU-17-admin-dashboard-kpis` | Implementada |
| HU-18 | Como administrador, quiero gestionar hoteles, clientes, reservas, paquetes y pagos, para operar la agencia. | `feature/HU-18-admin-crud-modulos` | Implementada |
| HU-19 | Como administrador, quiero ver el detalle completo de una reserva con historial de pagos y notas internas, para atender al cliente. | `feature/HU-19-admin-reservas-detalle` | Implementada |
| HU-20 | Como administrador, quiero crear reservas a nombre de un cliente, para atender ventas por otros canales. | `feature/HU-20-admin-crear-reserva` | Implementada |
| HU-21 | Como administrador, quiero revisar y resolver solicitudes de cancelación, para controlar las reservas canceladas. | `feature/HU-21-admin-cancelaciones` | Implementada |
| HU-22 | Como administrador, quiero gestionar clientes y solicitudes de empresas, para dar seguimiento comercial. | `feature/HU-22-admin-clientes-empresas` | Implementada |
| HU-23 | Como administrador, quiero gestionar hoteles y paquetes, vinculando hoteles a cada paquete, para mantener la oferta al día. | `feature/HU-23-admin-hoteles-paquetes` | Implementada |
| HU-24 | Como administrador, quiero consultar pagos y descargar facturas, para llevar el control financiero. | `feature/HU-24-admin-pagos-facturas` | Implementada |
| HU-25 | Como administrador, quiero recibir notificaciones internas de cancelaciones, contactos y pagos, para reaccionar a tiempo. | `feature/HU-25-admin-notificaciones` | Implementada |