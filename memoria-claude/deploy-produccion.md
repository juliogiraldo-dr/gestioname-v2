---
name: deploy-produccion
description: Estado del despliegue en producción (plataforma Datarecover) y cómo está montado
metadata: 
  node_type: memory
  type: project
  originSessionId: 7eed99fc-31f1-4d7d-9f4c-65e0c388372e
---

El MVP está desplegado en la plataforma Datarecover (proyecto `gestioname`), URL pública **https://test-julio-gestioname-app.deploy.datarecover.cloud**.

Arquitectura: un único `create_app` (compose) con postgres:16 + redis:7 + backend (Laravel, `php artisan serve`) + worker + scheduler + frontend (Next standalone). Las imágenes son **públicas** en GHCR: `ghcr.io/juliogiraldo-dr/gestioname-{backend,frontend}:latest`, construidas por GitHub Actions (`.github/workflows/deploy.yml`) al hacer merge a `main`.

Claves del montaje:
- El frontend Next reescribe `/api/*` y `/health` a `http://backend:8000` (`BACKEND_ORIGIN`), así un solo host sirve web + API. Ver [[frontend-ui-infra]].
- El backend migra y siembra (planes + superadmin + demo) en el arranque vía `docker/php/entrypoint.prod.sh` (`RUN_MIGRATIONS=true` solo en el servicio backend).
- Dominio propio: producción servida en **https://app.gestioname.es** (custom domain en la app frontend del proyecto gestioname, HTTPS Let's Encrypt). Limitación de la plataforma: `create_app.public_hostname` admite **un solo hostname** y emite cert **HTTP-01** (ni wildcard ni lista separada por comas — probado: la lista rompe el routing). Por eso los subdominios de tenant (`demo.app.gestioname.es`, `datarecover.app.gestioname.es`) resuelven por DNS pero **no tienen TLS**. Para multi-tenant por subdominio hace falta un **cert wildcard `*.app.gestioname.es` (DNS-01)** habilitado por el equipo de plataforma; entonces: recrear con `public_hostname=*.app.gestioname.es`, quitar `DEFAULT_TENANT`, y el frontend ya va sin `NEXT_PUBLIC_TENANT`. Config relacionada: `app.tenant_domain` (env `TENANT_DOMAIN`) → enlaces por tenant en `{sub}.app.gestioname.es` (helper `App\Support\TenantUrl`). Tenants en prod: `demo` (seed) y `datarecover` (Datarecover S.L., Professional, sin trial, creado vía /superadmin).

Resolución de tenant sin wildcard DNS: el backend lleva `DEFAULT_TENANT=demo` (config `app.default_tenant`); `TenantMiddleware` resuelve `demo` cuando no hay subdominio/dominio/cabecera (el subdominio real siempre tiene prioridad). Además el frontend manda `X-Tenant-ID: demo` (`NEXT_PUBLIC_TENANT=demo`). Sin esto, las peticiones sin cabecera daban "Tenant no encontrado" (el subdominio automático `test-julio-...` no es un tenant). Al tener `*.gestioname.app`, quitar `DEFAULT_TENANT` y reconstruir el frontend con `NEXT_PUBLIC_TENANT` vacío. Ver [[dev-tenant-localhost]].
- La plataforma (MCP `mcp.deploy.datarecover.cloud`) **ejecuta imágenes/compose, NO construye Dockerfiles desde el repo**: por eso se usan imágenes pre-construidas en GHCR (no clonado+build).

**Actualizar producción** (aprendido a la fuerza): `redeploy_app` sobre imágenes `:latest` NO recicla los contenedores ni vuelve a descargar la imagen (Docker ve el mismo tag) → el código no se actualiza y puede dejar el tenant demo sin sembrar ("Tenant no encontrado"). El método fiable: `delete_app` + `create_app` con las imágenes **fijadas al SHA del commit** (`ghcr.io/juliogiraldo-dr/gestioname-backend:<sha>`), que fuerza descarga + arranque limpio (migración + seed del tenant demo). Verificar después: `GET /health` = ok y que `/api/v1/branding` (X-Tenant-ID: demo) devuelve el campo nuevo `font`.

Pendiente para producción real: dominio propio `gestioname.app` con wildcard `*.gestioname.app` (A record → `90.161.49.46` + reto DNS-01); al tenerlo, reconstruir el frontend con `NEXT_PUBLIC_TENANT` vacío para multi-tenant por subdominio. Hay además un postgres+redis gestionados (con backups diarios) creados aparte (`gestioname-db`, `gestioname-redis`) sin usar todavía; migrar a ellos cuando haya datos reales.

Ramas `main` y `develop` alineadas (mismo commit). Cuidado: en una sesión anterior los commits acabaron en `main` en vez de `develop` por estar en la rama equivocada al commitear; comprueba `git branch --show-current` antes de commitear cada bloque.
