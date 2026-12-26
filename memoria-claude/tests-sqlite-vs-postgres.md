---
name: tests-sqlite-vs-postgres
description: Los tests corren en SQLite pero producción es PostgreSQL; cuidado con SQL específico de Postgres y con la serialización de floats en JSON.
metadata: 
  node_type: memory
  type: project
  originSessionId: 7eed99fc-31f1-4d7d-9f4c-65e0c388372e
---

La suite PHPUnit usa SQLite en memoria (RefreshDatabase) mientras que producción es PostgreSQL 16. Las migraciones de tenant se autocargan en testing vía `AppServiceProvider::boot()` (solo entorno `testing`).

**Why:** dos diferencias muerden al escribir código y tests:
- SQL específico de Postgres rompe en SQLite. Ej.: el operador regex `~` (`whereRaw("col ~ '^[0-9]+$'")`) — calcular en PHP en su lugar.
- Un float entero (p. ej. `1000.0`) se serializa en JSON como `1000` y `json_decode` lo devuelve como `int`, así que `assertSame(1000.0, ...)` FALLA.

**How to apply:** usa Eloquent/Query Builder portable, nunca SQL crudo Postgres-only. En asserts de campos numéricos (cast `float`/`decimal`) usa `assertEquals`/`assertEqualsWithDelta`, no `assertSame`. Para `assertJsonPath` numérico pasa el tipo que realmente sale del JSON.
