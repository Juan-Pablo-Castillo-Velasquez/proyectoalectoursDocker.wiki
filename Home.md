# AlekTours

Sistema de gestión de reservas de viajes y hoteles para una agencia de turismo. Incluye sitio público para clientes y un panel administrativo.

## Tecnologías

- **Backend:** FastAPI, SQLAlchemy, Alembic
- **Frontend:** React, TypeScript, Vite
- **Base de datos:** PostgreSQL 16
- **Caché:** Redis
- **Correo de pruebas:** Mailpit
- **Contenedores:** Docker Compose

## Cómo ejecutar el proyecto

1. Clonar el repositorio:

```
git clone git@github.com:Juan-Pablo-Castillo-Velasquez/proyectoalectoursDocker.git
```

2. Levantar todo el entorno:

```
docker compose up --build
```

3. Aplicar las migraciones:

```
docker compose exec backend alembic upgrade head
```

## Servicios locales

| Servicio | URL |
| --- | --- |
| Frontend | http://localhost:5173 |
| API (Swagger) | http://localhost:8000/docs |
| Mailpit | http://localhost:8025 |
| pgAdmin | http://localhost:5050 |

## Flujo de ramas

| Rama | Uso |
| --- | --- |
| `main` | Código estable y listo para producción |
| `STG` | Ambiente de pruebas (staging) |
| `develop` | Integración del trabajo en curso |
| `feature/HU-XX-descripcion` | Una rama por historia de usuario |

Los cambios de cada historia se hacen en su rama `feature/HU-XX`, se fusionan a `develop` mediante Pull Request y luego se promueven a `STG` y `main`.

## Convención de commits

Se usa Conventional Commits:

```
feat(auth): agregar login por correo
fix(reservas): corregir cálculo de noches
docs(readme): actualizar instrucciones
```

## Historias de usuario

Pendiente de completar.