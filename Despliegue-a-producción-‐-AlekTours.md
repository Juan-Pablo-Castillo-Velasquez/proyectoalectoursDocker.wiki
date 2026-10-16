<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Despliegue a producción - AlekTours</h1>
<p>Documento con el estado del despliegue, dónde está publicado cada componente y cómo desplegar.</p>
<h2>Tabla de contenido</h2>
<ul>
<li>
<ol>
<li>Dónde está desplegado</li>
</ol>
</li>
<li>
<ol start="2">
<li>Arquitectura de producción</li>
</ol>
</li>
<li>
<ol start="3">
<li>Variables de entorno</li>
</ol>
</li>
<li>
<ol start="4">
<li>Despliegue del frontend</li>
</ol>
</li>
<li>
<ol start="5">
<li>Despliegue del backend</li>
</ol>
</li>
<li>
<ol start="6">
<li>Base de datos y migraciones</li>
</ol>
</li>
<li>
<ol start="7">
<li>Checklist antes de publicar</li>
</ol>
</li>
<li>
<ol start="8">
<li>Flujo de ramas y ambientes</li>
</ol>
</li>
<li>
<ol start="9">
<li>Verificación posterior al despliegue</li>
</ol>
</li>
<li>
<ol start="10">
<li>Reversión (rollback)</li>
</ol>
</li>
<li>
<ol start="11">
<li>Historial de despliegues</li>
</ol>
</li>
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
</html>