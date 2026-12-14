# Actualización de dependencias — 2026-12-14

| Campo | Valor |
| --- | --- |
| Fecha | 2026-12-14 |
| Commit de partida | `cac86fc` |
| Rama | `dependencias/parches-2026-12-14` |
| Alcance | Parches y menores de Python (producción y desarrollo) |
| Procedimiento | `specs/010-dependencies/spec.md` |
| Resultado | 4 actualizaciones aplicadas; `pip-audit` sin vulnerabilidades; verificación completa en verde |

## 1. Motivo

Dependabot agrupó las actualizaciones semanales de `pip` (`.github/dependabot.yml`) en el
grupo `python-parches`: `django`, `psycopg`, `coverage` y `pylint`. El responsable pidió
aplicarlas siguiendo el procedimiento de la spec `010`.

`Django` 5.2.20 es una **release de seguridad** que corrige seis CVE (ver sección 3).

## 2. Inventario y acciones

### 2.1 Producción

| Paquete | Antes | Después | Última | Tipo | Acción |
| --- | --- | --- | --- | --- | --- |
| `Django` | 5.2.19 | **5.2.20** | 6.1.4 | Parche (seguridad) | Aplicado |
| `psycopg[binary]` | 3.3.9 | **3.3.10** | 3.3.10 | Parche | Aplicado |
| `gunicorn` | 25.3.0 | 25.3.0 | 27.0.1 | Mayor | Pendiente de aprobación |
| `dj-database-url` | 3.1.2 | 3.1.2 | 3.1.2 | — | Sin cambio |
| `python-decouple` | 3.8 | 3.8 | 3.8 | — | Sin cambio |
| `whitenoise` | 6.12.0 | 6.12.0 | 6.12.0 | — | Sin cambio |

### 2.2 Desarrollo

| Paquete | Antes | Después | Última | Tipo | Acción |
| --- | --- | --- | --- | --- | --- |
| `coverage` | 7.17.3 | **7.18.0** | 7.18.0 | Menor | Aplicado |
| `pylint` | 4.1.4 | **4.2.0** | 4.2.0 | Menor | Aplicado |
| `isort` | 5.13.2 | 5.13.2 | 9.0.2 | Mayor | Pendiente de aprobación |
| `pip-audit` | 2.10.1 | 2.10.1 | 2.10.1 | — | Sin cambio |
| `pylint-django` | 2.8.0 | 2.8.0 | 2.8.0 | — | Sin cambio |

No se modificaron versiones del frontend (`tailwindcss`, `vitest`, `jsdom`) ni del
runtime (Python 3.12).

## 3. Seguridad

`Django` 5.2.20 corrige los siguientes avisos:

| CVE | Descripción |
| --- | --- |
| CVE-2026-132092 | Inyección SQL a través de los lookups `Range` e `In` |
| CVE-2026-132809 | Desbordamiento de buffer al procesar geometrías WKB de más de 4 GB (GIS) |
| CVE-2026-127929 | Relaciones inversas aceptadas en `ModelAdmin.lookup_allowed` |
| CVE-2026-119642 | Alias `pk` no controlado en `ModelAdmin.lookup_allowed` |
| CVE-2026-125673 | Envenenamiento de caché mediante segmentos `.` en rutas |
| CVE-2026-115868 | Texto que cabe exactamente en `Truncator` sin escapar |

```bash
pip-audit -r requirements.txt      # No known vulnerabilities found
pip-audit -r requirements-dev.txt  # No known vulnerabilities found
```

Sin avisos abiertos en la fecha del informe.

## 4. Verificación

Entorno: `venv` del repositorio (Python 3.12.1) con `requirements-dev.txt` reinstalado.

| Comprobación | Comando | Resultado |
| --- | --- | --- |
| Settings | `manage.py check` | 0 issues |
| Migraciones | `manage.py makemigrations --check --dry-run` | No changes detected |
| Pruebas | `manage.py test` | 90 encontradas: 89 OK + 1 omitida (POSIX en Windows) |
| Imports | `isort --check-only syntax_sprint/` | OK |
| Lint | `pylint backend` | 10.00/10 |
| Estáticos | `manage.py collectstatic --noinput` | 127 copiados, 133 post-procesados |
| Inventario | `specs/tools/check_dependencies.py --strict` | OK |
| Auditoría | `pip-audit -r requirements.txt` y `-dev` | Sin vulnerabilidades |

## 5. Reversiones

Ninguna. Las cuatro actualizaciones pasaron la verificación completa, incluidos los
cambios de versión menor de `coverage` y `pylint`.

## 6. Pendientes y riesgos

| Pendiente | Motivo | Acción |
| --- | --- | --- |
| Django 6.1.4 | Salto mayor; 5.2 sigue siendo LTS | Requiere plan y ventana de pruebas |
| gunicorn 27.0.1 | Salto mayor; afecta al arranque en Render | Requiere prueba de despliegue |
| isort 9.0.2 | Mayor; puede cambiar el formato de imports | Requiere rama propia |
| Vitest 5 | Exige Node ≥ 22.12 y el CI usa Node 20 | Backlog `010` |

Riesgo principal sin cambios: las dependencias transitivas se resuelven libres porque
solo se fijan las directas. La mitigación sigue siendo `requirements.in` +
`pip-compile` con hashes (backlog de la spec `010`).
