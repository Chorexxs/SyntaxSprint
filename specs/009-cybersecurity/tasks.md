# Tareas 009 — Auditoría de ciberseguridad y filtraciones

Leyenda: `[ ]` pendiente · `[x]` completada · `[!]` bloqueada
Referencia: `specs/009-cybersecurity/spec.md`

## Fase 1 — Procedimiento y herramienta

- [x] **T009-01** Definir disparadores, alcance, categorías, severidades y reglas de oro.
  - Requisitos: `RF-009-01`, `RF-009-02`, `RF-009-13`
  - Archivos: `specs/009-cybersecurity/spec.md`

- [x] **T009-02** Crear `specs/tools/scan_secrets.py` sin dependencias y sin imprimir valores.
  - Requisitos: `RF-009-03`, `RF-009-12`
  - DoD: detecta `db.sqlite3` sin mostrar su contenido.

- [x] **T009-03** Ejecutar la línea base y documentarla (contenido, historial y `check --deploy`).
  - Requisitos: `RF-009-04`, `RF-009-05`, `RF-009-06`
  - Evidencia: 1 CRÍTICA (`db.sqlite3`), 13 BAJAS (`.pyc`), 6 warnings de Django.
  - DoD: sección 13 del spec y `audits/security/2026-11-10-linea-base.md`.

- [x] **T009-04** Añadir `*.sqlite3`, `__pycache__/` y `*.py[cod]` al `.gitignore`.
  - Requisito: `RF-009-04`
  - Archivos: `.gitignore`
  - DoD: un archivo nuevo de esos tipos no aparece como `??` en `git status`.

## Fase 2 — Remediación CRÍTICA (requiere autorización)

- [x] **T009-05** Dejar de rastrear `syntax_sprint/db.sqlite3` con `git rm --cached`.
  - Requisito: `RF-009-11`
  - Evidencia: `git status` muestra la baja; el archivo sigue en disco.
  - DoD: `git ls-files | grep db.sqlite3` vacío.

- [x] **T009-06** Rotar `SECRET_KEY` y forzar el reset de contraseñas de los 6 usuarios.
  - Requisito: `RF-009-14`
  - Evidencia: `SECRET_KEY` rotada en Render (86 chars). La BD local filtrada se eliminó y
    producción tiene 0 cuentas, por lo que no quedan contraseñas que resetear.

- [x] **T009-07** Purgar `db.sqlite3` del historial con `git filter-repo` y force-push coordinado.
  - Requisito: `RF-009-14`
  - Bloqueada por: autorización explícita y backup previo.
  - DoD: `git log --all --full-history -- syntax_sprint/db.sqlite3` vacío.

- [x] **T009-08** Decidir si el repositorio debe ser privado mientras se remedia.
  - Requisito: `RF-009-10`
  - Bloqueada por: decisión del usuario.
  - DoD: visibilidad documentada en el informe.

- [x] **T009-09** Dejar de rastrear los 13 `__pycache__/*.pyc`.
  - Requisito: `RF-009-04`
  - Evidencia: `scan_secrets.py` ya no reporta archivos `.pyc`.
  - DoD: `scan_secrets.py` reporta 0 archivos `.pyc`.

## Fase 3 — Configuración y aplicación

- [x] **T009-10** Añadir el bloque `if not DEBUG` con HTTPS, HSTS y cookies seguras
  (coordina con `T007-08`).
  - Requisito: `RF-009-06`
  - Evidencia: `check --deploy` con `DEBUG=False` → 0 issues.
  - DoD: `check --deploy` sin warnings W004/W008/W012/W016.

- [x] **T009-11** Sustituir `SECRET_KEY` débil por una clave aleatoria de ≥ 50 caracteres.
  - Requisito: `RF-009-06`
  - Evidencia: rotada en Render con 86 caracteres (auditoría 2026-11-10) y
    `check --deploy` con `DEBUG=False` → 0 issues (2026-11-11).

- [x] **T009-12** Asegurar `DEBUG=False` en producción.
  - Requisito: `RF-009-06`
  - Evidencia: la auditoría del 2026-11-10 verificó `DEBUG=False` en Render y
    `check --deploy` con `DEBUG=False` no reporta issues (2026-11-11). El `.env` local
    sigue en `True` a propósito para desarrollo.

- [x] **T009-13** Añadir `{% csrf_token %}` a la portada (coordina con `T004-08`).
  - Requisito: `RF-009-08`
  - Evidencia: test `test_index_sets_csrf_cookie`.

- [x] **T009-14** Cambiar el logout a POST con CSRF (coordina con `T002-09`).
  - Requisito: `RF-009-08`
  - Evidencia: tests `test_logout_requires_post` y `test_logout_post_clears_session`.

- [x] **T009-15** Reemplazar `innerHTML` en `script.js:201` por nodos seguros.
  - Requisito: `RF-009-08`
  - Evidencia: `code_metrics.py` ya no reporta `innerHTML`.

- [x] **T009-16** Añadir rate limiting al login.
  - Requisito: `RF-009-07`
  - Evidencia: test `test_login_rate_limit`.
  - Nota: `LocMemCache` es por proceso; para varios workers usar Redis/BD.

- [x] **T009-17** Verificar aislamiento por usuario en `/profile` y guardado.
  - Requisito: `RF-009-07`
  - Evidencia: test `test_user_cannot_see_other_results`.

## Fase 4 — Dependencias y GitHub

- [x] **T009-18** Ejecutar `pip-audit -r requirements.txt` en un entorno aislado.
  - Requisito: `RF-009-09`
  - Evidencia: 49 avisos antes; 0 después de actualizar.

- [x] **T009-19** Activar Secret Scanning, Push Protection y Dependabot en GitHub.
  - Requisito: `RF-009-10`
  - Evidencia: Dependabot configurado en `.github/dependabot.yml` (pip y GitHub Actions);
    Secret Scanning, Push Protection y alertas/actualizaciones activados por el
    responsable el 2026-11-11. No verificable sin acceso autenticado a GitHub.

- [x] **T009-20** Completar el checklist de 10 puntos de exposición en GitHub.
  - Requisito: `RF-009-10`
  - Estado: checklist documentado; Pages y visibilidad pendientes.
  - DoD: checklist firmado en `audits/security/`.

- [x] **T009-21** Verificar que logs y errores no exponen PII ni rutas internas.
  - Requisitos: `RF-009-11`, `RF-009-08`
  - Evidencia: con `DEBUG=False`, una vista que lanza `ValueError` devuelve 500 con el
    cuerpo genérico "Server Error (500)", sin traza ni rutas internas. No hay `print()`
    ni `logging` propios en `backend/` ni en `syntax_sprint/`.

## Fase 5 — Reauditoría

- [x] **T009-22** Reejecutar el escáner de contenido e historial y comparar con la línea base.
  - Requisitos: `RF-009-05`, `RF-009-14`
  - Estado: contenido e historial limpios; las 3 ALTAS restantes son falsos positivos
    documentados. Evidencia en `audits/security/2026-11-11-verificacion.md`.
  - DoD: nuevo informe en `audits/security/` sin hallazgos CRÍTICA.

## Fase 6 — Hallazgos de la auditoría completa (2026-11-10)

- [x] **T009-23** Despublicar GitHub Pages o cambiar el build para que no sirva
  `syntax_sprint/` (la BD y el código están accesibles por HTTP 200).
  - Requisito: `RF-009-10`
  - Evidencia: `curl -sI .../syntax_sprint/db.sqlite3` → 200, 139.264 bytes.
  - Bloqueada por: configuración del repositorio en GitHub.
  - DoD: la ruta devuelve 404 y se invalida la caché del sitio.

- [x] **T009-24** Actualizar dependencias vulnerables: Django 5.2.17+, certifi
  2026.10.18, idna 3.15, urllib3 2.8.0, sqlparse 0.6.0 y pylint 4.0.9 (dev).
  - Requisito: `RF-009-09`
  - Evidencia: `pip-audit` → 0 avisos.
  - DoD: `pip-audit` sin avisos en producción y tests en verde.

- [x] **T009-25** Corregir `ALLOWED_HOSTS` para descartar entradas vacías.
  - Requisito: `RF-009-06`
  - Evidencia: `_csv_env` descarta `''`; `check` OK.

- [x] **T009-26** Mitigar la enumeración de usuarios en el registro con un mensaje
  genérico y, opcionalmente, verificación por email.
  - Requisito: `RF-009-07`
  - Evidencia: test `test_signup_duplicate_email_is_generic`.

- [x] **T009-27** Invalidar las 8 sesiones de la base de datos y forzar el reset de las
  6 cuentas afectadas.
  - Requisito: `RF-009-14`
  - Evidencia: producción con 0 usuarios y 0 resultados; 1 sesión huérfana eliminada
    (`django_session` vacío). La BD local se recreó vacía.
  - DoD: `django_session` vacío y usuarios obligados a cambiar contraseña.

- [x] **T009-28** Añadir una política CSP y revisar cabeceras de seguridad.
  - Requisito: `RF-009-06`
  - Evidencia: `backend/middleware.py` añade `Content-Security-Policy` a todas las
    respuestas (incluidos 404), sin `'unsafe-inline'` ni CDN. Verificado en local con
    tema, Tailwind compilado y admin, sin violaciones en consola. Tests
    `SecurityHeadersTests`.

## Fase 7 — Hallazgos de la reauditoría (2026-11-11)

- [x] **T009-29** Resolver la IP real del cliente y compartir el contador de intentos.
  - Requisitos: `RF-009-07`, `RNF-009-02`
  - Archivos: `backend/auth_views.py`, `backend/ratelimit.py`, `gunicorn.conf.py`
  - Evidencia: `gunicorn.conf.py` usa `forwarded_allow_ips = "*"` (el servicio solo es
    accesible por el proxy de Render) y `client_ip()` lee `REMOTE_ADDR` ya reescrito.
    La clave del login es `login-attempts:<usuario>:<ip>`, así que un atacante ya no
    bloquea a todos los usuarios. Tests `test_login_rate_limit` y
    `test_login_rate_limit_is_per_username`.
  - DoD: IP real verificada en producción y bucket por usuario e IP. ✅
  - Residual: la caché por defecto es `LocMemCache`, así que con más de un worker
    gunicorn el contador se multiplica por proceso. Migrar a Redis o caché de BD queda
    en el backlog.

- [x] **T009-30** Proteger el admin contra fuerza bruta.
  - Requisito: `RF-009-07`
  - Archivos: `backend/middleware.py`, `syntax_sprint/settings.py`
  - Evidencia: `AdminLoginRateLimitMiddleware` limita `/admin/login/` a 5 POST por IP
    cada 5 minutos, responde 429 y reinicia el contador tras un login correcto. Tests
    `test_admin_login_returns_429_after_limit` y
    `test_admin_successful_login_resets_counter`. La 2FA ya está disponible en la spec
    012 (`ADMIN_TOTP_REQUIRED`).
  - DoD: rate limiting en `/admin/login/` y 2FA disponible. ✅

- [x] **T009-31** Programar la purga de analítica y limitar el endpoint de fragmentos.
  - Requisitos: `RF-009-11`, `RF-009-06`, `RF-003-09`
  - Archivos: `backend/analytics.py`, `backend/ratelimit.py`, `backend/snippet_views.py`
  - Evidencia: purga oportunista diaria (`maybe_purge_snippet_requests`) sin cron
    externo y límite de 120 peticiones/min por IP con 429 (`T003-11`). Sin cron ni
    coste extra en Render.
  - DoD: purga automática y endpoint acotado. ✅

- [x] **T009-32** Rechazar ventanas no positivas en `purge_analytics`.
  - Requisito: `RF-009-06`
  - Archivos: `backend/analytics.py`, `backend/management/commands/`
  - Evidencia: `purge_analytics --days 0` y `analytics_report --days -1` lanzan
    `CommandError`; `purge_snippet_requests` también valida `days >= 1`.
  - DoD: validación y prueba. ✅

- [x] **T009-33** Subir HSTS a un año tras verificar HTTPS estable.
  - Requisito: `RF-009-06`
  - Archivos: `syntax_sprint/settings.py`
  - Evidencia: `SECURE_HSTS_SECONDS = 31536000`; `check --deploy` con `DEBUG=False`
    sigue en 0 issues y producción ya servía todo por HTTPS.
  - DoD: HSTS de un año. ✅

- [x] **T009-34** Fijar las GitHub Actions por SHA.
  - Requisito: `RF-009-10`
  - Archivos: `.github/workflows/ci.yml`
  - Evidencia: `checkout@v4.4.0`, `setup-python@v5.6.0` y `setup-node@v4.4.0`
    referenciadas por SHA completo con la versión en comentario. CI en verde tras el
    cambio.
  - DoD: cada `uses:` apunta a un SHA completo. ✅

- [x] **T009-35** Compartir el contador de rate limiting entre workers.
  - Requisitos: `RF-009-07`, `RNF-009-02`
  - Archivos: `syntax_sprint/settings.py`, `backend/ratelimit.py`, `render.yaml`,
    `DEPLOY.md`
  - Evidencia: alias `shared` con `DatabaseCache` y `RATE_LIMIT_CACHE_ALIAS=shared` en
    Render; `createcachetable` en el arranque. Local y tests siguen con `LocMemCache`.
    Sonda con BD temporal: primera petición permitida, segunda bloqueada, reset y fila
    en `syntax_sprint_cache`.
  - DoD: con varios workers el contador se comparte. ✅

## Fase 8 — Reauditoría de código (2026-11-12)

- [x] **T009-36** Limpiar del backlog la CSP y la 2FA ya implementadas.
  - Requisito: `RF-009-06`
  - Archivos: `specs/009-cybersecurity/tasks.md`
  - Evidencia: los ítems «2FA para el admin» y «Cabecera CSP» quedan marcados como
    cubiertos por `specs/012-admin-2fa`, `T009-30` y `T009-28` (AUD-029, INFO).
  - DoD: el backlog solo contiene trabajo pendiente real. ✅

## Fase 9 — Prepublicación (2026-11-12)

- [x] **T009-37** Decidir y sanear la PII antes de hacer público el repositorio.
  - Requisitos: `RF-009-10`, `RF-009-11`
  - Archivos: `README.md`, `381shots_so.png`, historial de autores
  - Evidencia: decisión del responsable (2026-11-12): el email de contacto y el del
    autor se mantienen porque ya son públicos en su perfil de GitHub. La captura
    `381shots_so.png` se elimina del árbol y de la portada del README (SEC-023…025).
  - DoD: decisión documentada y captura fuera del árbol. ✅
  - Nota: la captura sigue en commits antiguos; eliminarla del historial exigiría una
    reescritura que no se ha realizado.

- [x] **T009-38** Ampliar `.gitignore` con patrones de secretos y backups.
  - Requisitos: `RF-009-04`, `RF-009-10`
  - Archivos: `.gitignore`
  - Evidencia: añadidos `.env.*` (con `!.env.example`), `*.log`, `*.pem`, `*.key`,
    `*.p12`, `*.pfx`, `*.jks`, `*.dump`, `backup.json`, `.npmrc`, `.pypirc`, `.netrc`
    y variantes `-wal`/`-shm` de SQLite (SEC-026). Verificado con `git check-ignore`.
  - DoD: los nombres de prueba quedan ignorados y `.env.example` sigue rastreado. ✅

- [x] **T009-39** Verificar los ajustes de GitHub antes de publicar.
  - Requisitos: `RF-009-10`
  - Archivos: `.github/workflows/ci.yml`, configuración del repositorio
  - Evidencia (2026-11-17, `gh api`): visibilidad `public`; secret scanning y push
    protection activos; Dependabot con 0 alertas abiertas (0 de 16 históricas) y
    `secret-scanning/alerts` vacío; Pages responde 404; 0 releases; permisos por
    defecto de Actions en `read`. Rotaciones confirmadas el 2026-11-11
    (`audits/security/2026-11-11-verificacion.md`). Quedan `sha_pinning_required=false`
    y `allowed_actions=all`: mitigado porque `ci.yml` fija las acciones por SHA y
    `keepalive.yml` no usa acciones.
  - DoD: checklist firmado con secret scanning, push protection, Dependabot, permisos
    de Actions, Pages deshabilitado, sin releases con datos y rotaciones confirmadas. ✅

## Fase 10 — Auditoría 2026-12-14

- [ ] **T009-40** Añadir un contador global por IP al login, además del de
  `usuario+IP`, para frenar el *password spraying*.
  - Requisito: `RF-009-07`
  - Archivos: `backend/auth_views.py`, `backend/ratelimit.py`, `backend/tests.py`
  - Hallazgo: `SEC-031`
  - DoD: 5 fallos contra un usuario no bloquean a otro, pero 30 fallos desde la misma
    IP en 5 minutos sí; tests de ambos contadores.

- [ ] **T009-41** Limitar la creación de cuentas en `/signup` por IP.
  - Requisito: `RF-009-07`
  - Archivos: `backend/auth_views.py`, `backend/ratelimit.py`, `backend/tests.py`
  - Hallazgo: `SEC-032`
  - DoD: el límite devuelve 429 o mensaje genérico y no afecta al login existente.

- [ ] **T009-42** Limitar el guardado de resultados por usuario y definir retención.
  - Requisito: `RF-009-07`, `RF-009-11`
  - Archivos: `backend/result_views.py`, `backend/ratelimit.py`, `backend/tests.py`
  - Hallazgo: `SEC-033`
  - DoD: un usuario no puede escribir sin límite y existe una política de retención
    documentada.

- [ ] **T009-43** Actualizar `ws` a ≥8.23.0 y verificar las pruebas JS.
  - Requisito: `RF-009-09`
  - Archivos: `package-lock.json`
  - Hallazgo: `SEC-034`
  - DoD: `npm audit` sin avisos y `npm run test:js` en verde.

- [ ] **T009-44** Enrolar TOTP del staff y activar `ADMIN_TOTP_REQUIRED` en producción.
  - Requisito: `RF-009-06`, `RF-009-07`
  - Archivos: `render.yaml` (variable de Render), `backend/totp.py`
  - Hallazgo: `SEC-035`
  - DoD: login del admin exige código TOTP y se documenta el procedimiento de rescate.

- [x] **T009-45** Ejecutar la auditoría de seguridad del 2026-12-14 y publicar el informe.
  - Requisitos: `RF-009-01`…`RF-009-13`
  - Archivos: `audits/security/2026-12-14-auditoria.md`
  - Evidencia: 158 commits escaneados; 0 secretos reales; 0 CVEs Python; 1 MEDIA
    (SEC-031) y 4 BAJAS (SEC-032…035); `check --deploy` 0; 7 alertas Django de
    Dependabot cerradas por 5.2.20.
  - DoD: informe con evidencia reproducible, sin valores de secretos. ✅

## Deuda técnica / Backlog

- [ ] Pre-commit hook con `scan_secrets.py` y `gitleaks`.
- [ ] Cifrado de backups y política de retención.
- [ ] Política de borrado de cuenta y datos.
- [x] 2FA para el admin — cubierta por `specs/012-admin-2fa` y `T009-30`.
- [x] Cabecera CSP — cubierta por `T009-28` (`backend/middleware.py`).
- [ ] Notificación a usuarios ante brecha (procedimiento legal).
- [ ] Auditoría de dependencias en CI.

## Historial

| Fecha | Cambio |
| --- | --- |
| 2026-11-10 | Creación del procedimiento, escáner y línea base crítica |
| 2026-11-10 | Auditoría completa: fuga activa confirmada en GitHub y GitHub Pages |
| 2026-11-10 | Historial purgado, force-push, repo privado y Pages despublicado |
| 2026-11-11 | Verificación local: PII fuera del repo, historial sin CRÍTICAS, `check --deploy` OK, 500 sin trazas y BD local saneada |
| 2026-11-11 | Producción sin cuentas ni sesiones; backup previo al despliegue y acciones de GitHub confirmadas |
| 2026-11-11 | CSP estricta y Tailwind compilado localmente (sin CDN ni `unsafe-inline`) |
| 2026-11-11 | Reauditoría post-analítica: 0 CRÍTICAS/ALTAS; 3 MEDIAS y 3 BAJAS nuevas |
| 2026-11-11 | Remediación completa: SEC-016…SEC-021 cerradas (rate limits, purga, HSTS, pinning) |
| 2026-11-11 | Caché compartida del rate limit (T009-35) y 2FA del admin (spec 012) |
| 2026-11-12 | Reauditoría de código: backlog de CSP y 2FA alineado (AUD-029, T009-36) |
| 2026-11-12 | Auditoría prepublicación: BAJO; 0 críticas/altas y 4 bajas de PII/prevención |
| 2026-11-12 | T009-37/38: PII decidida, captura fuera del árbol y `.gitignore` ampliado |
| 2026-11-17 | T009-39 cerrada: ajustes de GitHub verificados y repositorio público |
| 2026-12-14 | Auditoría: MEDIO; 0 críticas/altas, 1 media (SEC-031) y 4 bajas; T009-40…T009-44 abiertas |
