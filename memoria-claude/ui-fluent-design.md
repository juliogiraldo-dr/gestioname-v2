---
name: ui-fluent-design
description: Guía de estilo de la UI del frontend — Fluent Design (Microsoft 365 / Azure Portal)
metadata: 
  node_type: memory
  type: project
  originSessionId: de80472b-685a-45d0-817f-e260010147d6
---

La UI del frontend (Next.js) debe seguir **Fluent Design**, estilo Microsoft 365 / Azure Portal:

- Tipografía limpia, espaciado generoso.
- Iconografía de línea fina.
- Sombras sutiles. Sin gradientes agresivos ni colores neón.
- Fondo blanco / gris muy claro.
- **Nada de estética "IA generativa".**

Colores base (acentos):
- `#0F2756` — azul oscuro
- `#5EB8D0` — azul medio
- `#68DFB9` — verde menta

**Why:** producto SaaS B2B de RRHH/asociaciones; debe transmitir sobriedad y profesionalidad tipo herramienta corporativa, no demo llamativa.
**How to apply:** al crear componentes/páginas del frontend o configurar Tailwind, usar estos colores como acentos sobre fondo claro, sombras y radios suaves, iconos de trazo fino. Evitar degradados vivos y neón.
