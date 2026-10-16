<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Seguridad - AlekTours</h1>
<p>Documento de seguimiento con lo pendiente en seguridad del proyecto. Cada punto tiene una casilla para marcarla cuando se complete (<code>- [x]</code>).</p>
<h2>Tabla de contenido</h2>
<ul>
<li>
<ol>
<li>Límite de intentos en login y recuperación</li>
</ol>
</li>
<li>
<ol start="2">
<li>Credenciales y variables sensibles</li>
</ol>
</li>
<li>
<ol start="3">
<li>Protección de ramas en GitHub</li>
</ol>
</li>
<li>
<ol start="4">
<li>Escaneo de dependencias y secretos</li>
</ol>
</li>
<li>
<ol start="5">
<li>Autorización entre usuarios</li>
</ol>
</li>
<li>
<ol start="6">
<li>Sesiones y tokens</li>
</ol>
</li>
<li>
<ol start="7">
<li>Pagos</li>
</ol>
</li>
<li>
<ol start="8">
<li>Despliegue a producción</li>
</ol>
</li>
<li>
<ol start="9">
<li>Auditoría de acciones</li>
</ol>
</li>
<li>
<ol start="10">
<li>Validación de entradas y archivos</li>
</ol>
</li>
<li>Prioridad sugerida</li>
</ul>
<hr>
<h2>1. Límite de intentos en login y recuperación de contraseña</h2>
<ul>
<li>[ ] Limitar intentos de <code>POST /auth/login</code></li>
<li>[ ] Limitar solicitudes de recuperación de contraseña por correo e IP</li>
<li>[ ] Bloqueo temporal tras varios intentos fallidos</li>
</ul>
<p><strong>Por qué:</strong> sin límite, se pueden probar contraseñas sin freno o saturar el envío de correos.</p>
<p><strong>Cómo:</strong> <code>slowapi</code> o contadores en Redis (ya forma parte del stack).</p>
<h2>2. Credenciales y variables sensibles</h2>
<ul>
<li>[ ] Quitar credenciales de desarrollo del <code>README.md</code> principal</li>
<li>[ ] Dejar valores de ejemplo solo en <code>backend/.env.example</code></li>
<li>[ ] Verificar que ninguna credencial de desarrollo se use fuera del entorno local</li>
<li>[ ] Confirmar que <code>.env</code> sigue en <code>.gitignore</code></li>
</ul>
<p><strong>Por qué:</strong> el repositorio es público.</p>
<h2>3. Protección de ramas en GitHub</h2>
<p>Ruta: <code>Settings</code> &gt; <code>Branches</code> &gt; <code>Add branch protection rule</code>.</p>
<ul>
<li>[ ] Proteger <code>main</code></li>
<li>[ ] Proteger <code>STG</code></li>
<li>[ ] Proteger <code>develop</code></li>
<li>[ ] Exigir Pull Request antes de fusionar</li>
<li>[ ] Exigir que pasen los tests del CI</li>
<li>[ ] Bloquear el push directo</li>
</ul>
<h2>4. Escaneo de dependencias y secretos</h2>
<ul>
<li>[ ] Activar Dependabot (<code>Settings</code> &gt; <code>Code security</code>)</li>
<li>[ ] Activar Secret scanning</li>
<li>[ ] Agregar <code>pip-audit</code> al CI del backend</li>
<li>[ ] Agregar <code>pnpm audit</code> al CI del frontend</li>
</ul>
<h2>5. Autorización entre usuarios</h2>
<ul>
<li>[ ] Verificar que cada endpoint de escritura exija sesión o rol de administrador</li>
<li>[ ] Verificar que un cliente solo acceda a sus propios datos (perfil, reservas, pagos, preferencias, favoritos)</li>
<li>[ ] Cubrir lo anterior con pruebas automáticas (ver <code>TESTING.md</code>)</li>
</ul>
<h2>6. Sesiones y tokens</h2>
<ul>
<li>[ ] Revisar dónde guarda el frontend el JWT (<code>localStorage</code> expone el token ante XSS)</li>
<li>[ ] Evaluar cookies <code>HttpOnly</code> para el token</li>
<li>[ ] Definir cómo invalidar sesiones o revocar tokens</li>
<li>[ ] Revisar la expiración de access y refresh token</li>
</ul>
<h2>7. Pagos</h2>
<ul>
<li>[ ] Reemplazar el PIN de demostración por un mecanismo real antes de salir a producción</li>
<li>[ ] No almacenar nunca número completo de tarjeta ni CVV (hoy solo se guardan los últimos 4 dígitos)</li>
<li>[ ] Al integrar una pasarela real, delegar la captura de datos de tarjeta a la pasarela</li>
</ul>
<h2>8. Despliegue a producción</h2>
<ul>
<li>[ ] Servir todo por HTTPS</li>
<li>[ ] Configurar <code>CORS_ORIGINS</code> con el dominio real</li>
<li>[ ] Configurar <code>FRONTEND_URL</code> y <code>VITE_API_BASE_URL</code></li>
<li>[ ] Agregar cabeceras de seguridad (HSTS, <code>X-Content-Type-Options</code>, <code>X-Frame-Options</code>, CSP)</li>
<li>[ ] No exponer los puertos de PostgreSQL, Redis ni pgAdmin</li>
<li>[ ] Usar la etapa <code>prod</code> del Dockerfile y <code>docker-compose.prod.yml</code></li>
<li>[ ] Usar una <code>SECRET_KEY</code> distinta por entorno (mínimo 32 caracteres)</li>
</ul>
<h2>9. Auditoría de acciones</h2>
<ul>
<li>[ ] Registrar cambios de contraseña (fecha y usuario)</li>
<li>[ ] Registrar acciones sensibles del administrador sobre reservas y pagos</li>
<li>[ ] Definir qué acciones se consideran sensibles</li>
</ul>
<h2>10. Validación de entradas y archivos</h2>
<ul>
<li>[ ] Validar tipo y tamaño de archivos subidos (por ejemplo, comprobantes)</li>
<li>[ ] No devolver mensajes de error internos al cliente</li>
<li>[ ] Revisar que todas las entradas pasen por schemas de Pydantic</li>
</ul>
<hr>
<h2>Prioridad sugerida</h2>

Orden | Tarea | Esfuerzo
-- | -- | --
1 | Protección de ramas en GitHub | Bajo, sin código
2 | Límite de intentos en login | Medio
3 | Dependabot, Secret scanning y pip-audit | Bajo
4 | Retirar credenciales del README | Bajo
5 | Revisar almacenamiento del JWT | Medio
6 | Auditoría de acciones | Medio
7 | Checklist de despliegue (HTTPS, CORS, cabeceras) | Medio


<h2>Cómo contribuir a este documento</h2>
<p>Al completar un punto, marca la casilla (<code>- [x]</code>) en el mismo Pull Request que lo implementa.</p></body></html><!--EndFragment-->
</body>
</html>