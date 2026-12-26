---
name: dev-backend-opcache-y-timeouts
description: "En dev, opcache puede servir código antiguo de controllers/services tras editarlos; reinicia el backend. El cliente API del frontend tiene timeout de 15s."
metadata: 
  node_type: memory
  type: project
  originSessionId: 7eed99fc-31f1-4d7d-9f4c-65e0c388372e
---

**Opcache sirve código PHP antiguo en dev.** Tras editar la **lógica** de un controller/servicio, el contenedor `backend` (php-fpm) puede seguir ejecutando la versión anterior por opcache → comportamiento "fantasma" (p. ej. un endpoint que parecía tardar 4,8 s seguía con código no cacheado/no resiliente). Las **rutas nuevas** sí se recogen, pero los cambios de lógica no siempre. Solución: `docker compose restart backend` tras tocar controllers/servicios; luego revalidar tiempos/comportamiento. (Migraciones y `php artisan test` corren en procesos aparte, no afectados.)

**Latencia base del entorno:** cada request a la API tarda ~2 s en Docker-sobre-Windows (round-trips a Postgres lentos), no es un bug de código. Por eso conviene cachear lo costoso (dashboard super-admin cacheado 60 s; plan limits 5 min; branding 10 min) y, sobre todo, **timeouts en el frontend**.

**Timeouts/errores en el cliente API** (`lib/api.ts`): `timedFetch` con `AbortController` (15 s por defecto, 60 s en subidas/descargas) lanza `ApiError(0, …, "TIMEOUT")` o `"NETWORK"`. Toda página debe envolver sus cargas en try/catch y mostrar estado de error con reintento (patrón aplicado en todo `/superadmin/*`): nunca dejar un spinner indefinido. Relacionado: [[saas-planes-superadmin]], [[frontend-new-route-restart]].
