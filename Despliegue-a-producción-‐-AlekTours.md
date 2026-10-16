<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Despliegue a producción - AlekTours</h1>
<p>Documento con el estado del despliegue, dónde está publicado cada componente y cómo desplegar.</p>
<h2>Tabla de contenido</h2>
<ul>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#1-d%C3%B3nde-est%C3%A1-desplegado">1. Dónde está desplegado</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#2-arquitectura-de-producci%C3%B3n">2. Arquitectura de producción</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#3-variables-de-entorno">3. Variables de entorno</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#4-despliegue-del-frontend">4. Despliegue del frontend</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#5-despliegue-del-backend">5. Despliegue del backend</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#6-base-de-datos-y-migraciones">6. Base de datos y migraciones</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#7-checklist-antes-de-publicar">7. Checklist antes de publicar</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#8-flujo-de-ramas-y-ambientes">8. Flujo de ramas y ambientes</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#9-verificaci%C3%B3n-posterior-al-despliegue">9. Verificación posterior al despliegue</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#10-reversi%C3%B3n-rollback">10. Reversión (rollback)</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#11-historial-de-despliegues">11. Historial de despliegues</a></li>
</ul>
<hr>
<h2>1. Dónde está desplegado</h2>

Componente | Plataforma | URL | Estado
-- | -- | -- | --
Frontend (React + Vite) | Vercel | https://proyectoalectours-docker.vercel.app | Publicado
Backend (FastAPI) | Por definir | Por definir | Por confirmar
Base de datos (PostgreSQL 16) | Por definir | No expuesta | Por confirmar
Caché (Redis) | Por definir | No expuesta | Por confirmar
Correo (SMTP real) | Por definir | - | Por definir (en local se usa Mailpit)


<p>Agregar una fila por cada despliegue a producción.</p></body></html><!--EndFragment-->
</body>
</html># Despliegue a producción - AlekTours

Documento con el estado del despliegue, dónde está publicado cada componente y cómo desplegar.

## Tabla de contenido

- [[1. Dónde está desplegado](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#1-d%C3%B3nde-est%C3%A1-desplegado)](#1-dónde-está-desplegado)
- [[2. Arquitectura de producción](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#2-arquitectura-de-producci%C3%B3n)](#2-arquitectura-de-producción)
- [[3. Variables de entorno](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#3-variables-de-entorno)](#3-variables-de-entorno)
- [[4. Despliegue del frontend](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#4-despliegue-del-frontend)](#4-despliegue-del-frontend)
- [[5. Despliegue del backend](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#5-despliegue-del-backend)](#5-despliegue-del-backend)
- [[6. Base de datos y migraciones](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#6-base-de-datos-y-migraciones)](#6-base-de-datos-y-migraciones)
- [[7. Checklist antes de publicar](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#7-checklist-antes-de-publicar)](#7-checklist-antes-de-publicar)
- [[8. Flujo de ramas y ambientes](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#8-flujo-de-ramas-y-ambientes)](#8-flujo-de-ramas-y-ambientes)
- [[9. Verificación posterior al despliegue](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#9-verificaci%C3%B3n-posterior-al-despliegue)](#9-verificación-posterior-al-despliegue)
- [[10. Reversión (rollback)](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#10-reversi%C3%B3n-rollback)](#10-reversión-rollback)
- [[11. Historial de despliegues](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#11-historial-de-despliegues)](#11-historial-de-despliegues)

---

## 1. Dónde está desplegado

| Componente | Plataforma | URL | Estado |
| --- | --- | --- | --- |
| Frontend (React + Vite) | Vercel | https://proyectoalectours-docker.vercel.app | Publicado |
| Backend (FastAPI) | Por definir | Por definir | Por confirmar |
| Base de datos (PostgreSQL 16) | Por definir | No expuesta | Por confirmar |
| Caché (Redis) | Por definir | No expuesta | Por confirmar |
| Correo (SMTP real) | Por definir | - | Por definir (en local se usa Mailpit) |

**Notas**

- El frontend ya está publicado en Vercel y aparece indexado en Google.
- Completar las filas de backend, base de datos, Redis y correo cuando se definan.
- El dominio propio (`alecktours.com`) no está confirmado como real; no usarlo hasta registrarlo.

## 2. Arquitectura de producción

```
Usuario
   |
   v
Frontend (Vercel) ---HTTPS---> Backend FastAPI ---> PostgreSQL
                                     |
                                     +-----------> Redis
                                     |
                                     +-----------> Servicio de correo (SMTP)
```

Reglas:

- Solo el frontend y el backend son públicos.
- PostgreSQL y Redis no deben exponer puertos a internet.
- Todo el tráfico va por HTTPS.

## 3. Variables de entorno

### Backend

| Variable | Descripción |
| --- | --- |
| `DATABASE_URL` | Cadena de conexión a PostgreSQL |
| `SECRET_KEY` | Clave para firmar JWT; mínimo 32 caracteres y distinta por entorno |
| `ALGORITHM` | Algoritmo JWT (`HS256`) |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Expiración del token de acceso |
| `CORS_ORIGINS` | Dominios permitidos, separados por coma (el dominio del frontend) |
| `FRONTEND_URL` | URL pública del frontend, usada en los enlaces de los correos |
| `MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM`, `MAIL_FROM_NAME`, `MAIL_STARTTLS`, `MAIL_SSL_TLS` | Configuración del SMTP real |

### Frontend (Vercel)

| Variable | Descripción |
| --- | --- |
| `VITE_API_BASE_URL` | URL pública del backend |

Nunca subir archivos `.env` al repositorio. Los valores reales se configuran en el panel de cada plataforma.

## 4. Despliegue del frontend

Plataforma: Vercel.

Configuración del proyecto:

| Campo | Valor |
| --- | --- |
| Root Directory | `alecktourfrondend` |
| Framework Preset | Vite |
| Gestor de paquetes | `pnpm` |
| Build Command | `pnpm build` |
| Output Directory | `dist` |

Pasos:

1. Importar el repositorio en Vercel.
2. Configurar el Root Directory y las variables de entorno.
3. Elegir la rama de producción (`main`).
4. Cada push a esa rama genera un despliegue nuevo.

## 5. Despliegue del backend

Estado: pendiente de definir la plataforma.

Archivos disponibles en el repositorio:

- `backend/Dockerfile` (usar la etapa `prod`)
- `docker-compose.prod.yml`

Pasos generales:

1. Construir la imagen con la etapa `prod` del Dockerfile.
2. Configurar las variables de entorno de la sección 3.
3. Ejecutar las migraciones (sección 6).
4. Exponer solo el puerto del backend, detrás de HTTPS.
5. Verificar `https://<dominio-backend>/docs`.

## 6. Base de datos y migraciones

Las tablas las maneja solo Alembic. No usar `create_all()`.

Aplicar migraciones:

```
docker compose exec backend alembic upgrade head
```

Antes de cada despliegue con cambios de esquema:

- [ ] Hacer un respaldo con `backend/scripts/backup_db.sh`
- [ ] Revisar las migraciones nuevas
- [ ] Probar la migración en un ambiente de pruebas (STG)

## 7. Checklist antes de publicar

- [ ] Todos los tests pasan en el CI
- [ ] `SECRET_KEY` de producción generada y distinta a la de desarrollo
- [ ] `CORS_ORIGINS` con el dominio real del frontend
- [ ] `FRONTEND_URL` y `VITE_API_BASE_URL` configuradas
- [ ] HTTPS activo en frontend y backend
- [ ] Puertos de PostgreSQL, Redis y pgAdmin cerrados al exterior
- [ ] pgAdmin y Mailpit fuera del despliegue de producción
- [ ] Credenciales de desarrollo cambiadas o eliminadas
- [ ] SMTP real configurado y probado
- [ ] Respaldo de la base de datos hecho
- [ ] Migraciones aplicadas

## 8. Flujo de ramas y ambientes

| Rama | Ambiente | Uso |
| --- | --- | --- |
| `develop` | Desarrollo | Integración del trabajo en curso |
| `STG` | Staging | Pruebas antes de producción |
| `main` | Producción | Código estable y publicado |

Flujo:

1. Cada historia se desarrolla en `feature/HU-XX-descripcion`.
2. Se fusiona a `develop` mediante Pull Request.
3. De `develop` se promueve a `STG` para pruebas.
4. De `STG` se promueve a `main` para publicar.

## 9. Verificación posterior al despliegue

- [ ] El frontend carga sin errores en la consola
- [ ] La documentación del backend abre en `/docs`
- [ ] Login y registro funcionan
- [ ] La búsqueda de hoteles devuelve resultados reales
- [ ] Una reserva de prueba se crea y aparece en el perfil
- [ ] El correo de recuperación de contraseña llega y su enlace apunta al dominio real
- [ ] El panel `/admin` carga y muestra datos

## 10. Reversión (rollback)

Frontend (Vercel): en el panel del proyecto, abrir Deployments, elegir el despliegue anterior estable y usar Promote to Production.

Backend: volver a desplegar la imagen o el commit anterior.

Base de datos: si el despliegue incluyó una migración, revertir con:

```
docker compose exec backend alembic downgrade -1
```

Si la migración no se puede revertir, restaurar el respaldo con `backend/scripts/restore_db.sh`.

## 11. Historial de despliegues

| Fecha | Componente | Plataforma | Versión o commit | Responsable | Notas |
| --- | --- | --- | --- | --- | --- |
| | Frontend | Vercel | | | Primer despliegue |
| | | | | | |

Agregar una fila por cada despliegue a producción.