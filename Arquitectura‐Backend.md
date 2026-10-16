# Arquitectura del Backend

API REST ubicada en `backend/`, construida con FastAPI y SQLAlchemy.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| FastAPI | Framework de la API y documentación Swagger |
| SQLAlchemy 2 | ORM |
| Alembic | Migraciones de la base de datos |
| Pydantic | Validación de datos (schemas) |
| python-jose + bcrypt | Tokens JWT y hash de contraseñas |
| fastapi-mail + Mailpit | Envío de correos y SMTP de pruebas |
| Redis | Caché de contenido público |

## Arquitectura por capas

```
routes → services → repositories → models / schemas
```

| Capa | Carpeta | Responsabilidad |
| --- | --- | --- |
| Rutas | `app/routes` | Endpoints HTTP, sin lógica de negocio |
| Servicios | `app/services` | Reglas de negocio (por ejemplo `payment_service.py`) |
| Repositorios | `app/repositories` | Acceso a la base de datos |
| Modelos | `app/models` | Tablas de SQLAlchemy |
| Schemas | `app/schemas` | Entrada y salida de la API |
| Core | `app/core` | `config.py`, `database.py`, `security.py`, `mail.py` |

Las rutas nunca llaman directamente a los repositorios: pasan por un servicio.

## Módulos principales

- Autenticación con JWT: login por correo, recuperación de contraseña y roles de administrador y cliente.
- Hoteles, habitaciones y paquetes.
- Reservas con validación de precio y disponibilidad en el servidor.
- Pagos simulados, métodos de pago guardados y facturas.
- Cancelaciones con trazabilidad e historial de reservas.
- Reseñas, favoritos y notificaciones.
- Dashboard administrativo con indicadores calculados en SQL.

## Reglas importantes

- Los precios y la disponibilidad se calculan solo en el backend; el frontend nunca los envía.
- La disponibilidad de una habitación para un rango de fechas es única: no está en mantenimiento y no se cruza con reservas pendientes o confirmadas.
- El esquema de la base de datos lo maneja solo Alembic; no se usa `create_all()`.
- Redis guarda en caché los endpoints públicos de la página de inicio (reseñas destacadas y promociones).

## Documentación interactiva

- Swagger: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc