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
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#1-pruebas-de-autorizaci%C3%B3n-backend">1. Pruebas de autorización</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#2-pruebas-obligatorias-en-el-ci">2. Pruebas obligatorias en el CI</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#3-postgresql-real-en-el-ci">3. PostgreSQL real en el CI</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#4-pruebas-del-frontend">4. Pruebas del frontend</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#5-cobertura">5. Cobertura</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#6-concurrencia-y-doble-reserva">6. Concurrencia y doble reserva</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#7-pruebas-de-seguridad-automatizadas">7. Pruebas de seguridad automatizadas</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#c%C3%B3mo-ejecutar-las-pruebas">Cómo ejecutar las pruebas</a></li>
<li><a href="https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#prioridad-sugerida">Prioridad sugerida</a></li>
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
</html># Testing - AlekTours

Documento de seguimiento con lo pendiente en pruebas del proyecto. Cada punto tiene una casilla para marcarla cuando se complete (`- [x]`).

## Estado actual

- Pruebas de backend sobre borrados y sobre reservas y pagos (SQLite en memoria).
- Sin pruebas de frontend.
- Sin pruebas E2E.
- Sin medición de cobertura.

## Tabla de contenido

- [[1. Pruebas de autorización](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#1-pruebas-de-autorizaci%C3%B3n-backend)](#1-pruebas-de-autorización-backend)
- [[2. Pruebas obligatorias en el CI](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#2-pruebas-obligatorias-en-el-ci)](#2-pruebas-obligatorias-en-el-ci)
- [[3. PostgreSQL real en el CI](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#3-postgresql-real-en-el-ci)](#3-postgresql-real-en-el-ci)
- [[4. Pruebas del frontend](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#4-pruebas-del-frontend)](#4-pruebas-del-frontend)
- [[5. Cobertura](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#5-cobertura)](#5-cobertura)
- [[6. Concurrencia y doble reserva](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#6-concurrencia-y-doble-reserva)](#6-concurrencia-y-doble-reserva)
- [[7. Pruebas de seguridad automatizadas](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#7-pruebas-de-seguridad-automatizadas)](#7-pruebas-de-seguridad-automatizadas)
- [[Cómo ejecutar las pruebas](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#c%C3%B3mo-ejecutar-las-pruebas)](#cómo-ejecutar-las-pruebas)
- [[Prioridad sugerida](https://claude.ai/chat/af8b32d2-b8c7-4b0b-b3db-f4e58dc6b3f3#prioridad-sugerida)](#prioridad-sugerida)

---

## 1. Pruebas de autorización (backend)

- [ ] Sin token, cada endpoint protegido responde `401`
- [ ] Un cliente que pide datos de otro cliente recibe `403`
- [ ] Un cliente no puede ejecutar operaciones de administrador
- [ ] Probar `vincular-cliente`, preferencias, reservas, pagos y favoritos

**Cómo:** una prueba parametrizada con `pytest` que recorra la lista de endpoints.

## 2. Pruebas obligatorias en el CI

- [ ] Ejecutar todos los tests en cada Pull Request a `develop`, `STG` y `main`
- [ ] Marcar el job como requerido en la protección de ramas
- [ ] Publicar el resultado en el README (badge de estado)

## 3. PostgreSQL real en el CI

- [ ] Agregar un servicio de PostgreSQL al workflow
- [ ] Ejecutar `alembic upgrade head` sobre una base vacía
- [ ] Correr las pruebas de reservas y pagos contra PostgreSQL

**Por qué:** SQLite no aplica los `CHECK` ni la concurrencia de PostgreSQL, y no detecta errores de migraciones.

## 4. Pruebas del frontend

- [ ] Configurar Vitest y Testing Library
- [ ] Probar el buscador, el checkout y los formularios de login y registro
- [ ] Configurar Playwright para el flujo completo: buscar, reservar, pagar y ver la reserva en el perfil
- [ ] Probar el flujo del panel administrativo: ver reserva y resolver cancelación

## 5. Cobertura

- [ ] Medir con `pytest-cov`
- [ ] Fijar un mínimo (por ejemplo, 60%) y hacerlo fallar en el CI si baja

## 6. Concurrencia y doble reserva

- [ ] Prueba de dos reservas simultáneas de la misma habitación y fechas: solo una debe confirmarse
- [ ] Prueba de doble clic en pago: no debe crear dos pagos en proceso

## 7. Pruebas de seguridad automatizadas

- [ ] Ejecutar OWASP ZAP (baseline) contra el entorno local en el CI
- [ ] Revisar los hallazgos y registrar los falsos positivos

---

## Cómo ejecutar las pruebas

Backend:

```
cd backend
pytest
```

## Prioridad sugerida

| Orden | Tarea | Esfuerzo |
| --- | --- | --- |
| 1 | Pruebas de autorización | Medio |
| 2 | Tests obligatorios en el CI | Bajo |
| 3 | PostgreSQL real en el CI | Medio |
| 4 | Cobertura mínima con `pytest-cov` | Bajo |
| 5 | Prueba de doble reserva | Medio |
| 6 | Pruebas de frontend y E2E | Alto |
| 7 | OWASP ZAP | Medio |

## Cómo contribuir a este documento

Al completar un punto, marca la casilla (`- [x]`) en el mismo Pull Request que lo implementa.