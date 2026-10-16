<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testing - AlekTours</h1>
<p>Documento de seguimiento con lo pendiente en pruebas del proyecto. Cada punto tiene una casilla para marcarla cuando se complete (<code>- [x]</code>).</p>
<h2>Estado actual</h2>
<ul>
<li>Pruebas de backend sobre borrados y sobre reservas y pagos (SQLite en memoria).</li>
<li>Sin pruebas de frontend.</li>
<li>Sin pruebas E2E.</li>
<li>Sin medición de cobertura.</li>
</ul>
<h2>Tabla de contenido</h2>
<ul>
<li>
<ol>
<li>Pruebas de autorización</li>
</ol>
</li>
<li>
<ol start="2">
<li>Pruebas obligatorias en el CI</li>
</ol>
</li>
<li>
<ol start="3">
<li>PostgreSQL real en el CI</li>
</ol>
</li>
<li>
<ol start="4">
<li>Pruebas del frontend</li>
</ol>
</li>
<li>
<ol start="5">
<li>Cobertura</li>
</ol>
</li>
<li>
<ol start="6">
<li>Concurrencia y doble reserva</li>
</ol>
</li>
<li>
<ol start="7">
<li>Pruebas de seguridad automatizadas</li>
</ol>
</li>
<li>Cómo ejecutar las pruebas</li>
<li>Prioridad sugerida</li>
</ul>
<hr>
<h2>1. Pruebas de autorización (backend)</h2>
<ul>
<li>[ ] Sin token, cada endpoint protegido responde <code>401</code></li>
<li>[ ] Un cliente que pide datos de otro cliente recibe <code>403</code></li>
<li>[ ] Un cliente no puede ejecutar operaciones de administrador</li>
<li>[ ] Probar <code>vincular-cliente</code>, preferencias, reservas, pagos y favoritos</li>
</ul>
<p><strong>Cómo:</strong> una prueba parametrizada con <code>pytest</code> que recorra la lista de endpoints.</p>
<h2>2. Pruebas obligatorias en el CI</h2>
<ul>
<li>[ ] Ejecutar todos los tests en cada Pull Request a <code>develop</code>, <code>STG</code> y <code>main</code></li>
<li>[ ] Marcar el job como requerido en la protección de ramas</li>
<li>[ ] Publicar el resultado en el README (badge de estado)</li>
</ul>
<h2>3. PostgreSQL real en el CI</h2>
<ul>
<li>[ ] Agregar un servicio de PostgreSQL al workflow</li>
<li>[ ] Ejecutar <code>alembic upgrade head</code> sobre una base vacía</li>
<li>[ ] Correr las pruebas de reservas y pagos contra PostgreSQL</li>
</ul>
<p><strong>Por qué:</strong> SQLite no aplica los <code>CHECK</code> ni la concurrencia de PostgreSQL, y no detecta errores de migraciones.</p>
<h2>4. Pruebas del frontend</h2>
<ul>
<li>[ ] Configurar Vitest y Testing Library</li>
<li>[ ] Probar el buscador, el checkout y los formularios de login y registro</li>
<li>[ ] Configurar Playwright para el flujo completo: buscar, reservar, pagar y ver la reserva en el perfil</li>
<li>[ ] Probar el flujo del panel administrativo: ver reserva y resolver cancelación</li>
</ul>
<h2>5. Cobertura</h2>
<ul>
<li>[ ] Medir con <code>pytest-cov</code></li>
<li>[ ] Fijar un mínimo (por ejemplo, 60%) y hacerlo fallar en el CI si baja</li>
</ul>
<h2>6. Concurrencia y doble reserva</h2>
<ul>
<li>[ ] Prueba de dos reservas simultáneas de la misma habitación y fechas: solo una debe confirmarse</li>
<li>[ ] Prueba de doble clic en pago: no debe crear dos pagos en proceso</li>
</ul>
<h2>7. Pruebas de seguridad automatizadas</h2>
<ul>
<li>[ ] Ejecutar OWASP ZAP (baseline) contra el entorno local en el CI</li>
<li>[ ] Revisar los hallazgos y registrar los falsos positivos</li>
</ul>
<hr>
<h2>Cómo ejecutar las pruebas</h2>
<p>Backend:</p>
<pre><code>cd backend
pytest
</code></pre>
<h2>Prioridad sugerida</h2>

Orden | Tarea | Esfuerzo
-- | -- | --
1 | Pruebas de autorización | Medio
2 | Tests obligatorios en el CI | Bajo
3 | PostgreSQL real en el CI | Medio
4 | Cobertura mínima con pytest-cov | Bajo
5 | Prueba de doble reserva | Medio
6 | Pruebas de frontend y E2E | Alto
7 | OWASP ZAP | Medio


<h2>Cómo contribuir a este documento</h2>
<p>Al completar un punto, marca la casilla (<code>- [x]</code>) en el mismo Pull Request que lo implementa.</p></body></html><!--EndFragment-->
</body>
</html>