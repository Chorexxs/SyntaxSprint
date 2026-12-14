# Auditoría de seguridad — 2026-12-14

| Campo | Valor |
| --- | --- |
| Tipo | Ciberseguridad y filtraciones (spec 009) |
| Fecha | 2026-12-14 |
| Auditor | Agente (OpenCode) |
| Alcance | Árbol actual, historial completo (158 commits), configuración, dependencias, endpoints y exposición en GitHub |
| Commit auditado | `3ea02cc` (`main`) |
| Herramientas | `scan_secrets.py` (contenido e historial), `git`, `pip-audit`, `npm audit`, `manage.py check --deploy`, `gh api`, `curl` |
| Resultado global | **MEDIO** · 0 CRÍTICAS, 0 ALTAS, 1 MEDIA, 4 BAJAS y 4 INFO |

## 1. Alcance y exclusiones

- Incluido: archivos rastreados, historial de todas las ramas, `.gitignore`,
  `settings.py`, `render.yaml`, `gunicorn.conf.py`, workflows, endpoints de auth,
  perfil, resultados, fragmentos y admin; dependencias Python y npm; metadatos de
  GitHub; cabeceras y cookies de producción.
- Excluido: pentesting activo, infraestructura de Render/Neon/Vercel, contenido de la
  base de datos, issues/PRs/wiki y valores reales de secretos (nunca se leen ni
  imprimen).

## 2. Resumen ejecutivo

**No hay secretos reales en el árbol ni en el historial.** Los tres avisos ALTOS del
escáner histórico son los mismos falsos positivos ya documentados en 2026-11-12:
`DEBUG=True` en `.env.example` y `settings.py` antiguos y dos muestras de contraseña
dentro del catálogo de fragmentos (`views.py @244996ca`). No hay `.env`, bases SQLite,
claves PEM ni backups en ningún commit.

La configuración de producción está bien endurecida: `check --deploy` da 0 avisos, las
cabeceras CSP/HSTS/X-Frame-Options/nosniff están presentes, las cookies son `Secure`,
HTTP redirige a HTTPS y `/admin/` exige autenticación. No hay SQL crudo, `|safe`,
`innerHTML`, `eval`, `subprocess` ni SSRF; los resultados se aíslan por `request.user`.

Quedan **1 MEDIA y 4 BAJAS** de abuso y defense-in-depth: el login limita por
`usuario+IP` pero no por IP global (permite *password spraying*), `/signup` y el guardado
de resultados no tienen límite, `ws` arrastra un aviso HIGH solo de desarrollo y el admin
de producción no exige 2FA (`ADMIN_TOTP_REQUIRED=False`). Ninguna compromete datos por sí
sola. La actualización a Django 5.2.20 cerró las 7 alertas de Dependabot que quedaban
abiertas sobre la rama por defecto.

## 3. Hallazgos

| ID | Severidad | Categoría | Ubicación | Evidencia | Impacto | Recomendación | Esfuerzo | Estado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SEC-031 | MEDIA | S11 Abuso | `syntax_sprint/backend/auth_views.py:82-106` | La clave es `login-attempts:<usuario>:<ip>`; no existe un contador global por IP. Con 5 intentos por usuario, un atacante puede probar 5 contraseñas contra cada cuenta distinta desde la misma IP sin bloquearse | *Password spraying*/credential stuffing contra cuentas de usuario; el alcance se limita a datos de typing (baja sensibilidad) | Añadir un segundo contador por IP (p. ej. 30 intentos/300 s) además del de usuario, y probarlo | S | Abierto |
| SEC-032 | BAJA | S11 Abuso | `syntax_sprint/backend/auth_views.py:48-79` | `/signup` no aplica rate limiting ni verificación de email; cada POST válido crea una fila en `auth_user` | Creación masiva de cuentas y crecimiento de la BD; no hay toma de control directa | Reutilizar el limitador por IP en `/signup` (p. ej. 10/h) y valorar verificación por email | S | Abierto |
| SEC-033 | BAJA | S11 Abuso | `syntax_sprint/backend/result_views.py:16-26` | `save_typing_test_result` no limita peticiones por usuario y `TypingTestResult` no tiene retención | Un usuario registrado puede llenar la cuota de Neon con resultados; combinado con SEC-032, un atacante crea cuentas y escribe sin freno | Límite por usuario (p. ej. 60/h) y política de retención de resultados | S | Abierto |
| SEC-034 | BAJA | S8 Dependencias | `package-lock.json` (`ws@8.22.2` vía `jsdom@25.0.1`) | `npm audit` → `GHSA-37g9-w4hg-h9qr`, severidad HIGH, CVSS 7.5, rango afectado `<8.23.0`, parche disponible; `jsdom` es `devDependency` y no se despliega | DoS por memoria en el runner de tests, no en producción | `npm audit fix` (sube `ws` a ≥8.23.0) y `npm run test:js` | S | Abierto |
| SEC-035 | BAJA | S3 Autenticación | `render.yaml:36-38`, `.env.example` | `ADMIN_TOTP_REQUIRED=False`; la 2FA existe (spec 012) pero el admin de producción no la exige | Si se filtra la contraseña de un staff, no hay segunda barrera; el admin ve datos de usuarios | Enrolar con `enroll_admin_totp --username <staff>` y poner `True` en Render; verificar login | S | Abierto |
| SEC-036 | INFO | S1 Secretos | `syntax_sprint/backend/models.py:39` | El secreto TOTP se guarda en claro en `AdminTOTP.secret` | Quien lea la BD puede generar códigos; exige compromiso previo de la BD | Aceptado: Neon cifra el almacenamiento; valorar cifrado de aplicación/KMS | M | Aceptado |
| SEC-037 | INFO | S11 Abuso | `snippet_views.py:20-27`, `analytics.py:25-36`, `settings.py:176-189` | Cada petición no autenticada a `/get_python_function` escribe una fila; el límite de fragmentos usa `LocMemCache` por worker | Amplificación de escritura en ataque distribuido; acotada por la purga de 90 días | Aceptado; migrar el límite de fragmentos a caché compartida si crece el tráfico | M | Aceptado |
| SEC-038 | INFO | S7 Configuración | `gunicorn.conf.py:18` | `forwarded_allow_ips = "*"` confía en `X-Forwarded-For`; el rate limit por IP depende de que el proxy de Render sobrescriba la cabecera | Si el proxy solo añadiera la IP, un cliente podría falsificar la primera entrada y eludir el límite | Aceptado (residual de SEC-016); verificar el comportamiento del proxy o acotar sus rangos | M | Aceptado |
| SEC-039 | INFO | Control positivo | Todo el proyecto | 0 secretos reales, 0 CVEs Python, 7 alertas Django de Dependabot cerradas, `check --deploy` 0, CSP/HSTS/cookies correctas, CSRF y aislamiento por usuario | — | Mantener y repetir tras cada cambio de auth o dependencias | — | Cerrado |

### Falsos positivos declarados

| Señal | Motivo |
| --- | --- |
| 3 avisos ALTOS de `scan_secrets.py --history` | `.env.example @5fd70189` y `settings.py @1aef412f` son `DEBUG=True` históricos; `views.py @244996ca` son dos contraseñas de ejemplo dentro de `"code"` del catálogo (ya documentado como SEC-027/028) |
| `SECRET_KEY` en CI y `.env.example` | Valores de ejemplo/placeholder; nunca de producción |
| `postgres://`, `npg_`, `ghp_`, `sk-` en el historial | Sin coincidencias reales: `npg_`/`ghp_` no aparecen; `sk-` solo en subcadenas de 5–8 caracteres (`task-`, `risk-`), no claves |

## 4. Métricas

| Control | Resultado | Estado |
| --- | --- | --- |
| Archivos sensibles rastreados (`.env`, BD, claves, `.pyc`, logs) | 0 | ✅ |
| Archivos sensibles en el historial | 0 (solo `.env.example`) | ✅ |
| Secretos en contenido actual | 0 | ✅ |
| Secretos en historial | 3 ALTOS → falsos positivos | ✅ |
| Objetos históricos con nombres sensibles | 0 | ✅ |
| `pip-audit` (producción y desarrollo) | 0 vulnerabilidades | ✅ |
| `npm audit` | 1 HIGH en `ws` (solo desarrollo) | ⚠️ |
| `manage.py check --deploy` (`DEBUG=False`) | 0 issues | ✅ |
| SQL crudo / XSS / `eval` / `subprocess` / SSRF | Solo `SELECT 1` estático en `healthz` | ✅ |
| CSRF en formularios y `fetch` | Todos los POST con token | ✅ |
| Aislamiento por usuario | `filter(user=request.user)` y `user=request.user` | ✅ |
| Rate limiting de login | Por `usuario+IP`; falta el global por IP | ⚠️ |
| 2FA del admin | Disponible, desactivada en producción | ⚠️ |
| Cabeceras de producción | CSP, HSTS 1 año, `DENY`, `nosniff`, `same-origin` | ✅ |
| Cookies | `Secure`, `SameSite=Lax`; sesión rotada al login | ✅ |
| Secret scanning / push protection / Dependabot | Activados | ✅ |
| Permisos de Actions | `contents: read` en workflows; por defecto `read` | ✅ |
| Acciones fijadas por SHA | Sí (`checkout`, `setup-python`, `setup-node`) | ✅ |

### Alertas de Dependabot

`gh api repos/.../dependabot/alerts` → 24 históricas: **23 `fixed`** y **1
`auto_dismissed`**.

| Alertas | Paquete | Severidad | Estado |
| --- | --- | --- | --- |
| #18–#24 | Django | 1 crítica, 1 alta, 5 medias | `fixed` tras 5.2.20 (6 CVE) |
| #17 | `ws` | alta | `auto_dismissed`; `npm audit` sigue detectando 8.22.2 → SEC-034 |
| #1–#16 | vite, vitest, tinypool, esbuild, @vitest/mocker | 3 críticas, 3 altas, 10 medias | `fixed` |

## 5. Comparación con la auditoría anterior

| Métrica | 2026-11-12 | 2026-12-14 | Tendencia |
| --- | --- | --- | --- |
| Commits | 138 | 158 | ▲ |
| Secretos reales | 0 | 0 | = |
| Archivos sensibles en historial | 0 | 0 | = |
| CVEs Python | 0 | 0 | = |
| CVEs npm | 0 | 1 HIGH (dev) | ▲ |
| `check --deploy` | 0 | 0 | = |
| Alertas Dependabot | 0 abiertas (16 históricas) | 0 abiertas (24 históricas; 23 fixed, 1 auto-dismissed) | = |
| Hallazgos nuevos | 4 BAJAS | 1 MEDIA + 4 BAJAS | ▲ (nuevo código de auth/analítica) |

## 6. Acciones inmediatas (≤ 24 h)

No hay CRÍTICAS ni ALTAS. Orden recomendado:

1. **SEC-034** — `npm audit fix` y `npm run test:js` (5 minutos).
2. **SEC-031** — añadir contador global por IP al login (SLA 30 días).
3. **SEC-035** — enrolar TOTP y activar `ADMIN_TOTP_REQUIRED=True` (SLA 90 días).
4. **SEC-032/033** — limitar registro y guardado por usuario (SLA 90 días).

## 7. Comprobaciones manuales

| Control | Resultado |
| --- | --- |
| `GET http://syntaxsprint.onrender.com/` | `301` → `https://syntaxsprint.onrender.com/` |
| `GET /.env`, `/db.sqlite3`, `/backup.json` | `404` |
| `GET /admin/` sin sesión | Redirige al login de admin |
| Login no revela si el usuario existe | Mensaje genérico (`auth_views.py:107`) |
| Logout solo POST | `@require_POST` (`auth_views.py:116`) |
| Perfil y resultados filtrados por usuario | `result_views.py:25,32` |
| CSRF en `index`, `login`, `signup`, `logout` y `admin_2fa` | `{% csrf_token %}` en las 5 plantillas |
| `X-CSRFToken` en `fetch` | `static/js/script.js:118,516` |
| Sin `|safe`, `innerHTML`, `eval`, `exec`, `subprocess` | Solo falsos positivos en tests y en el propio escáner |
| 2FA con `hmac.compare_digest` y anti-replay | `backend/totp.py:59`, `two_factor.py:53-63` |
| CSP sin `unsafe-inline` | `backend/middleware.py:20-33` |

## 8. Tareas y specs creadas

| Hallazgo | Tarea | Spec |
| --- | --- | --- |
| SEC-031 | `T009-40` | `specs/009-cybersecurity` |
| SEC-032 | `T009-41` | `specs/009-cybersecurity` |
| SEC-033 | `T009-42` | `specs/009-cybersecurity` |
| SEC-034 | `T009-43` | `specs/009-cybersecurity` |
| SEC-035 | `T009-44` | `specs/009-cybersecurity` |
| SEC-036–038 | Aceptados (INFO) | — |

## 9. Comandos ejecutados

```bash
git status --short && git rev-parse --short HEAD
# limpio; 3ea02cc; 158 commits en total

python specs/tools/scan_secrets.py
# Sin hallazgos de secretos ni archivos sensibles.

python specs/tools/scan_secrets.py --history --max-commits 10000
# 3 ALTA históricas: .env.example, views.py @244996ca y settings.py @1aef412f (FP)

git log --all --full-history --oneline -- .env "*.sqlite3" "*.pem" "*.key" "*.pyc"
git rev-list --objects --all | Select-String "\.env$|\.sqlite|\.pem$|\.key$|backup\.json"
# vacío

pip-audit -r requirements.txt && pip-audit -r requirements-dev.txt
# No known vulnerabilities found

npm audit
# 1 high: ws <8.23.0 (GHSA-37g9-w4hg-h9qr), dev-only, fix available

cd syntax_sprint && DEBUG=False python manage.py check --deploy
# System check identified no issues (0 silenced).

gh api repos/Chorexxs/SyntaxSprint
# public; secret scanning, push protection y Dependabot activos

gh api "repos/Chorexxs/SyntaxSprint/dependabot/alerts?per_page=100"
# 24 históricas: 23 fixed, 1 auto_dismissed

curl -sI https://syntaxsprint.onrender.com/
# CSP, HSTS 1 año, X-Frame-Options DENY, nosniff, Referrer-Policy same-origin

curl -sI https://syntaxsprint.onrender.com/login
# Set-Cookie: csrftoken=...; Secure; SameSite=Lax

curl -s -o NUL -w "%{http_code}" http://syntaxsprint.onrender.com/
# 301
```

Versiones: Python 3.12.1, Django 5.2.20, `pip-audit` 2.10.1, Node 26.13.0,
npm 12.2.2.

## 10. Limitaciones

- No se ejecutaron ataques de fuerza bruta ni *spraying* contra producción para no
  alterar contadores ni afectar al servicio; SEC-031 se deduce del código.
- No se inspecciona el contenido de la BD de producción (solo metadatos de alertas).
- No se audita la infraestructura de Render, Neon o Vercel ni su WAF.
- El comportamiento exacto de `X-Forwarded-For` en el proxy de Render no se puede
  confirmar sin instrumentación (SEC-038).
- Una auditoría reduce el riesgo; no demuestra la ausencia total de vulnerabilidades.
