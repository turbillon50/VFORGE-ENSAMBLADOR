# Módulo Ensamblador — referencia visual

Este repo NO es una app corriendo — es un **extracto limpio** de los componentes
visuales reales del módulo ensamblador de VForge (vforge.site), sacados del
monorepo principal (`turbillon50/vforge`, que trae mucho ruido de archivos
sueltos) para que diseño trabaje sobre el look real sin distracciones.

## Qué mirar primero

1. **`VISION.md`** — la visión del producto: qué se busca sentir (dopamina,
   deslizable, streaming), qué ya existe, qué no tocar.
2. **`components/workspace/chat/VersionCard.tsx`** — la pieza más importante:
   la tarjeta que aparece dentro del chat cuando V genera una app. Tiene
   preview en iframe en vivo, strip de versiones (v1·v2·v3), y acciones
   (Me gusta / Cambia esto / Publicar). Publicar ya empuja código real a
   GitHub + Vercel del usuario — no es un mock.
3. **`components/forja/`** — "La Forja", el panel de comando (hoy solo para
   el owner): 4 tabs — Diagnóstico, Ensamblaje (cola de agentes en vivo),
   Tester, Preview (visor de dispositivo). Es más frío/técnico a propósito;
   el chat (`VersionCard`) es la cara cálida del mismo sistema.
4. **`globals.css`** + **`tailwind.config.ts`** — los tokens (`vf-*`, violeta
   `#7c3aed`→cian `#22d3ee`, fondo `#0a0a0f`, glass) ya en uso. No inventar
   paleta nueva — el problema a resolver es de movimiento e interacción,
   no de color.

## Contexto — de dónde sale esto

Repo real, rama con el trabajo en curso:
https://github.com/turbillon50/vforge/tree/claude/mindcontextia-vforge-chat-68jxcy

Estos archivos son una copia de referencia (no se editan aquí para producción —
los cambios de diseño se llevan de vuelta al repo real cuando estén listos).
