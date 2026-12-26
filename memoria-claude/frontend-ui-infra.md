---
name: frontend-ui-infra
description: "Infraestructura UI del frontend — toasts, confirm, sidebar móvil, helpers de ui.tsx, y patrones de PDFs/Excel/health."
metadata: 
  node_type: memory
  type: reference
  originSessionId: 7eed99fc-31f1-4d7d-9f4c-65e0c388372e
---

**Providers globales** (en `app/layout.tsx`, orden): `ToastProvider` → `ConfirmProvider` → `BrandingProvider` → `AuthProvider` + `<GlobalApiEvents/>`.
- `useToast()` (`lib/toast.tsx`): `success/error/warning/info`, auto-dismiss 4s.
- `useConfirm()` (`lib/confirm.tsx`): `await confirm({title,message,confirmLabel,danger})` → boolean.
- `GlobalApiEvents`: escucha `gm:unauthorized` (401→logout+toast+/login) y `gm:plan-limit` (402→toast). `api()` despacha esos eventos de `window`.

**ui.tsx** aporta: `Card, PageHeader, Button, StatCard, Badge, Spinner, Skeleton, Field, TextField, SelectField, Toggle, EmptyState, Modal, Avatar, Breadcrumb, FormSection`. Reúsalos siempre en vez de re-maquetar.

**Sidebar móvil**: `Sidebar` acepta `mobileOpen`/`onClose` (drawer `md:hidden`); `Header` acepta `onMenuClick` (hamburguesa). Los layouts (admin/superadmin/portal) llevan `const [navOpen,setNavOpen]` y los conectan. Tablas: envolver en `div.overflow-x-auto` + `min-w-[Npx]`.

**Backend reutilizable**: PDFs con DomPDF (`SocioPdfService` + vistas `resources/views/socios/*`; sin imágenes remotas, cabecera con color/inicial). Excel con PhpSpreadsheet (`SocioImportService`, `EmployeeImportService::export`). Backup JSON entidad (`EntityBackupService`). Email branded `emails/action.blade.php` vía `MailMessage->view(...)`. Health `GET /health` (web.php, fuera de tenant). Suscripción `GET /subscription` (plan+uso). Relacionado: [[saas-planes-superadmin]], [[dev-backend-opcache-y-timeouts]].
