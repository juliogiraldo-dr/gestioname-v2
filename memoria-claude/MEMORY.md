# Memoria del proyecto — Gestioname v2

- [db-schema autoritativo](db-schema-authoritative.md) — si db-schema.md y roadmap.md discrepan en el modelo de datos, manda db-schema.md (ej.: hito pertenece a una empresa).
- [UI Fluent Design](ui-fluent-design.md) — frontend estilo Microsoft 365/Azure: limpio, sutil; acentos #0F2756 / #5EB8D0 / #68DFB9; sin neón ni estética "IA".
- [Tests SQLite vs Postgres](tests-sqlite-vs-postgres.md) — tests en SQLite, prod en Postgres: nada de SQL Postgres-only; floats enteros salen como int en JSON (usa assertEquals, no assertSame).
- [ESLint setState en effect](frontend-eslint-setstate-effect.md) — Next 16 falla el lint con setState síncrono en useEffect; sigue el patrón de fichajes / IIFE async.
- [Tenant en dev por localhost](dev-tenant-localhost.md) — sin subdominio en local el tenant se fija por cabecera X-Tenant-ID (NEXT_PUBLIC_TENANT=demo); login demo admin@demo.gestioname.app / password.
- [Reiniciar frontend al añadir ruta](frontend-new-route-restart.md) — una página/ruta NUEVA da 404 hasta reiniciar el contenedor frontend; el hot-reload solo cubre archivos existentes.
- [Modelo tenant: empresas/entidades/módulos](tenant-model-empresas-entidades.md) — entidades independientes (sin company_id); módulos a nivel de tenant en tenant_modules; el menú admin se filtra por módulo activo.
- [SaaS: planes/super-admin/registro](saas-planes-superadmin.md) — plans+plan_overrides, middleware plan.limit (402), panel /superadmin, registro público y resolución por custom_domain.
- [Dev: opcache backend + timeouts API](dev-backend-opcache-y-timeouts.md) — reinicia backend tras editar controllers (opcache); latencia base ~2s en Docker/Windows; cliente API con timeout 15s y manejo de error obligatorio.
- [Infra UI frontend](frontend-ui-infra.md) — providers globales (toast/confirm/branding/auth), helpers de ui.tsx, sidebar móvil, y patrones de PDFs/Excel/backup/health/suscripción.
- [Deploy producción](deploy-produccion.md) — desplegado en Datarecover (test-julio-gestioname-app.deploy.datarecover.cloud) con imágenes públicas GHCR; la plataforma ejecuta imágenes, no construye; tenant por X-Tenant-ID; pendiente wildcard gestioname.app.
