---
name: frontend-new-route-restart
description: "Al añadir una página/ruta NUEVA en Next, hay que reiniciar el contenedor frontend; el dev server no la recoge en caliente y devuelve 404."
metadata: 
  node_type: memory
  type: project
  originSessionId: 7eed99fc-31f1-4d7d-9f4c-65e0c388372e
---

El frontend corre en Docker con `npm run dev` (Next 16 + Turbopack, código volume-montado). Los cambios en archivos **existentes** se recargan en caliente, pero al crear una **ruta nueva** (`app/admin/<algo>/page.tsx`) el dev server NO la registra y devuelve **404** hasta reiniciar el contenedor.

**Why:** ya pasó dos veces (`/admin/empresas`, `/admin/entidades`): el build pasa y el archivo existe, pero la ruta da 404 en `localhost:3000` porque el server en ejecución tiene el árbol de rutas viejo. Confunde con caché de navegador, pero es del servidor.

**How to apply:** tras añadir una página nueva, `docker compose restart frontend`, esperar a que `npm run dev` arranque (~10-20 s; sondea `/login` hasta 200) y verificar la ruta nueva con curl (`-o /dev/null -w "%{http_code}"`). Luego hard-refresh en el navegador. No hace falta reiniciar para editar archivos ya existentes. Relacionado: [[dev-tenant-localhost]], [[frontend-eslint-setstate-effect]].
