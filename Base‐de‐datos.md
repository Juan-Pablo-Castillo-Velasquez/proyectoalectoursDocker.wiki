# Base de datos

Motor: **PostgreSQL 16**, base `alektours_db`. El esquema se versiona con Alembic y hay una referencia en `db_schema.sql`.

## Tablas principales

| Grupo | Tablas |
| --- | --- |
| Usuarios | `usuarios`, `clientes`, `empleados`, `preferencias_cliente` |
| Alojamiento | `hoteles`, `habitaciones`, `hotel_caracteristicas` |
| Paquetes | `paquetes`, `paquete_hotel`, `paquete_servicio`, `servicios` |
| Reservas | `reservas`, `reserva_habitacion`, `historial_reservas`, `solicitudes_cancelacion` |
| Pagos | `pagos`, `metodos_pago`, métodos de pago guardados, facturas |
| Contenido | `resenas`, `favoritos` |
| Operación | `notificaciones`, configuración, empresas y solicitudes corporativas |

## Relaciones clave

- Un cliente tiene muchas reservas.
- Una reserva incluye una o más habitaciones, mediante la tabla `reserva_habitacion`, que guarda el precio acordado y las fechas.
- Una reserva puede tener varios pagos (por ejemplo, un intento rechazado y uno nuevo).
- Un paquete se vincula con hoteles y servicios mediante tablas intermedias con borrado en cascada.
- Una reserva tiene un historial de cambios de estado y puede tener solicitudes de cancelación.

## Estados permitidos

| Entidad | Valores |
| --- | --- |
| Reserva | `pendiente`, `confirmada`, `cancelada`, `finalizada` |
| Pago | `pendiente`, `procesando`, `pagado`, `rechazado`, `cancelado` |
| Habitación | `disponible`, `ocupada`, `mantenimiento` |
| Solicitud de cancelación | `pendiente`, `aprobada`, `rechazada` |

## Notas de diseño

- El precio total de una reserva se calcula sumando el precio acordado de cada habitación; el precio por noches se multiplica una sola vez, al crear la reserva.
- Las notas internas del administrador se guardan en el historial de la reserva, con el mismo estado anterior y nuevo.
- No existe un estado de pago "reembolsado".
- Las notificaciones actuales son internas del administrador y no están ligadas a un cliente.

## Migraciones

Para aplicar el esquema:

```
docker compose exec backend alembic upgrade head
```

No crear tablas con `create_all()`: compite con Alembic y provoca errores de tablas duplicadas.