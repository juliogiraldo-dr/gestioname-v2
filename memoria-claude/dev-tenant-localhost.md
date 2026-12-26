---
name: dev-tenant-localhost
description: En desarrollo local el tenant se fija por cabecera X-Tenant-ID (no hay subdominio en localhost); login demo admin@demo.gestioname.app / password.
metadata: 
  node_type: memory
  type: project
  originSessionId: 7eed99fc-31f1-4d7d-9f4c-65e0c388372e
---

En desarrollo el frontend corre en `localhost:3000` y la API en `localhost:8000` (sin subdominio real). El `TenantMiddleware` resuelve el tenant por subdominio y, si no hay, por la cabecera **`X-Tenant-ID`** (el subdominio real siempre tiene prioridad, así que en producción no puede suplantar a otro tenant). Sin cabecera ni subdominio → 404 "Tenant no encontrado".

**Why:** `localhost` no tiene subdominio y `demo.localhost` no resuelve en Windows sin tocar el archivo hosts; por eso el acceso local depende de la cabecera.

**How to apply:** el frontend la envía cuando `NEXT_PUBLIC_TENANT` está definido (`=demo` en docker-compose y `frontend/.env.example`). Lo implementan `lib/api.ts` (`api()` y `downloadFile()`). Login del tenant demo: `admin@demo.gestioname.app` / `password`. Si reapareciera el 404 tras editar env, recrear el contenedor frontend (`docker compose up -d --force-recreate frontend`) y hard-refresh del navegador. Relacionado: [[tests-sqlite-vs-postgres]].
