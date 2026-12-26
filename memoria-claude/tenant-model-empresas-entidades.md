---
name: tenant-model-empresas-entidades
description: "Un tenant puede ser empresa, entidad/asociación o ambas; entidades son independientes (no cuelgan de empresa) y los módulos se activan a nivel de tenant en tenant_modules."
metadata: 
  node_type: memory
  type: project
  originSessionId: 7eed99fc-31f1-4d7d-9f4c-65e0c388372e
---

Modelo de datos clave (corregido el 2026-06): un tenant/cliente puede ser una **empresa** (RRHH/fichajes/empleados), una **entidad/asociación** (peña, AMPA, club…) o **ambas**.

- **`entities` es independiente a nivel de tenant** — NO tiene `company_id`, no cuelga de una empresa. Socios, pagos y gastos cuelgan de la entidad.
- **Módulos a nivel de tenant** en `entities`... no: en la tabla **`tenant_modules`** (`key` ∈ rrhh|socios|tesoreria|nominas|comunicaciones, `enabled`). NO hay flags de módulo en `companies` (se eliminaron). Catálogo y defaults en `App\Models\TenantModule::CATALOG` + `syncCatalog()`; se siembra en `TenantProvisioner::seedBase`.
- Endpoints: `GET /tenant-modules`, `PATCH /tenant-modules/{key}`. El dashboard admin (`app/admin/layout.tsx`) consulta los módulos y **filtra el menú lateral** por módulo activo (rrhh → empleados/fichajes/ausencias/informes; socios → entidades/socios; tesoreria → tesorería; Configuración siempre).
- Catálogo de módulos: rrhh, socios, tesoreria, nominas, comunicaciones, **white_label** (marca blanca), **multitenant** (futuro).
- `companies` puede pertenecer a un grupo (`company_groups`).

**Marca blanca (módulo white_label):** `tenants.custom_domain` (público) + tabla `tenant_branding` (público: logo_path, primary_color, app_name). `TenantMiddleware` resuelve por subdominio → custom_domain → cabecera X-Tenant-ID. Endpoint **`GET /api/v1/branding` público** (sin auth) que el frontend aplica vía `BrandingProvider` (sobrescribe `--color-primary`, nombre y logo); `PUT /branding` (admin) lo configura. Sección "Marca blanca" en Configuración, solo visible si white_label activo.

**Empresa activa (gratis, todos los tenants):** `CompanyProvider` (`lib/company.tsx`) en el layout admin; selector en el Header (solo si >1 empresa); persistida en localStorage (`gm_active_company`). Empleados y Fichajes filtran por la empresa activa.

**Why:** anidar entidades bajo empresas era incorrecto; un cliente solo-asociación no tiene empresa. **How to apply:** no reintroduzcas `entities.company_id` ni flags de módulo por empresa; gateá funcionalidad por `tenant_modules`. Relacionado: [[db-schema-authoritative]], [[frontend-new-route-restart]].
