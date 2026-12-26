---
name: saas-planes-superadmin
description: "Modelo SaaS — planes con límites/módulos, super-admin, registro público y resolución por dominio propio."
metadata: 
  node_type: memory
  type: project
  originSessionId: 7eed99fc-31f1-4d7d-9f4c-65e0c388372e
---

**Planes y límites** (schema public): `plans` (Free/Starter/Professional/Business) con `limits` y `modules_allowed` JSON (límite `null` = ilimitado); `plan_overrides` personaliza un tenant; `tenants.plan_id` + `trial_ends_at`. `PlanLimitService::resolve()` = plan base + override (caché 5 min, `flush()` al cambiar). Middleware **`plan.limit:{recurso}`** (alias en bootstrap/app.php) verifica antes de crear y responde **402 `PLAN_LIMIT_REACHED`**; aplicado en POST de companies/employees/entities/members. `PlanSeeder` siembra los 4 planes (idempotente, en `DatabaseSeeder`).

**Super-admin**: rol Spatie `super-admin`. API bajo `/api/v1/superadmin/*` (dentro del grupo tenant, rol super-admin) operando sobre tablas public: `DashboardController` (MRR, KPIs globales recorriendo schemas), `PlanController` (CRUD), `TenantController` (index/show/store-provisión/update/override). Frontend `/superadmin/*` (layout con guard). Demo: `superadmin@demo.gestioname.app` / `password`. Enrutado raíz: super-admin → `/superadmin`.

**Registro público**: `RegisterController` con rutas `POST /register` y `GET /register/check-subdomain` **fuera** del middleware tenant (crean el tenant). `TenantRegistrationService::register()` provisiona (schema+migraciones+roles+módulos por tipo empresa/entidad/ambas) en plan Free 30 días trial + magic link. Landing en `components/Landing.tsx` (la home `/` la muestra si no hay sesión).

**Gestión de tenants/usuarios (super-admin)**: `TenantController` (impersonate/destroy/modules/toggleModule/override + counts por schema) y `TenantUserController` (users/reset-password/role/active) operan **dentro del schema del tenant** vía `inTenant()` (TenantSchema::use→usePublic). Usuarios tienen `active` (bloquea login en AuthService) y `last_login_at` (se fija en `AuthService::issueToken`). **Impersonar** = `AuthService::issueMagicLink(email, subdomain, 5)` para el primer admin → URL `{frontend}/auth/magic-link?token=&tenant=` (página de verificación que usa `api(..., {tenant})` para forzar la cabecera X-Tenant-ID).

**Audit log**: tabla `superadmin_audit_log` (public) + `Services\SuperAdmin\AuditLogger::record()`. Guarda `details` JSON con `actor_email`/contexto legible (evita joins entre schemas). Página `/superadmin/auditoria` paginada.

**Marca blanca**: ver [[tenant-model-empresas-entidades]]. `TenantMiddleware` resuelve subdominio → custom_domain → cabecera X-Tenant-ID. Relacionado: [[tests-sqlite-vs-postgres]] (índices/migraciones), [[frontend-new-route-restart]] (reiniciar al añadir rutas).
