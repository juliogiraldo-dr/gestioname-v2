---
name: db-schema-authoritative
description: "Cuando docs/db-schema.md y docs/roadmap.md discrepan en el modelado de datos, manda db-schema.md"
metadata: 
  node_type: memory
  type: project
  originSessionId: de80472b-685a-45d0-817f-e260010147d6
---

En Gestioname v2, cuando `docs/db-schema.md` y `docs/roadmap.md` discrepan sobre el modelo de datos, **`db-schema.md` es la fuente de verdad**.

Caso confirmado por el usuario (2026-06-11): un hito de fichaje (`attendance_milestones`) pertenece a **una sola** empresa vía `company_id` (FK), con m2m solo hacia `work_centers`. El roadmap sugería "empresas[]" (m2m a varias empresas), pero el modelo correcto es el de db-schema. No re-litigar.

**Why:** los dos documentos a veces se contradicen; el roadmap describe intención a alto nivel y db-schema define el esquema real.
**How to apply:** ante una discrepancia de columnas/relaciones, seguir db-schema.md y seguir adelante sin preguntar.
