---
name: frontend-eslint-setstate-effect
description: El ESLint del frontend (Next 16) falla con setState síncrono dentro de un useEffect (react-hooks/set-state-in-effect).
metadata: 
  node_type: memory
  type: project
  originSessionId: 7eed99fc-31f1-4d7d-9f4c-65e0c388372e
---

El frontend es Next.js 16 + React 19. Su ESLint aplica `react-hooks/set-state-in-effect` como **error**: llamar a `setState` de forma síncrona dentro del cuerpo de un `useEffect` (antes del primer `await`) rompe `npm run lint`.

**Why:** el patrón natural `useEffect(() => { setLoading(true); fetch()... }, [dep])` y `useEffect(() => { void loadCallback() }, [loadCallback])` (cuando el callback hace setState sin un guard que corte en el primer render) disparan el error. El gate real del proyecto es `npm run build` + `tsc --noEmit` + `npm run lint`, todos deben quedar verdes.

**How to apply:** en páginas de datos sigue el patrón de `app/portal/fichajes/page.tsx`: no hagas `setState` antes del primer `await`; deja `setLoading(false)` en el `finally`. Si un effect llama a un callback que hace setState, envuélvelo en un IIFE async (`void (async () => { await load() })()`) para romper la cadena síncrona. Para leer localStorage al montar, usa inicializador perezoso de `useState` en vez de un effect.
