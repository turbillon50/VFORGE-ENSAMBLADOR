# Visión de producto — Módulo Ensamblador (chat de VForge)

## Qué ya existe (no lo reinventes, evolúcionalo)

VForge ya tiene un sistema de "builds" funcionando por debajo: V genera código real
(multi-archivo) dentro del chat, cada versión se previsualiza instantáneo en un iframe
propio (cero gasto de builds de Vercel) y se muestra como una tarjeta dentro de la
conversación (`VersionCard`) con:
- preview en vivo
- strip horizontal de versiones (v1 · v2 · v3…) para saltar entre iteraciones
- acciones: Me gusta / Cambia esto / Publicar

Lo que falta no es "inventar" el concepto — es hacerlo sentir **inevitable, vivo y
adictivo**. Ahora mismo funciona pero se siente utilitario. Necesito que se sienta
como abrir Instagram Stories mientras alguien te construye software en tiempo real.

## El sentimiento que busco: mucha dopamina

No quiero un chat que "también genera código". Quiero un chat donde escribir código
SE VE como el evento principal — cada mensaje de V que produce una versión nueva debe
sentirse como un logro, no como un log de terminal.

- El texto de V no aparece de golpe: se escribe (streaming/typewriter real, no
  fake-delay), con pausas naturales en signos de puntuación.
- Cuando termina de escribir código y aparece la tarjeta de versión, hay un momento de
  "reveal": el iframe no aparece de golpe, se revela con un fade/scale sutil, tal vez
  un glow que recorre el borde de la tarjeta un instante (como cuando algo "termina de
  cocinarse").
- El strip de versiones (v1·v2·v3) debe ser **deslizable de verdad**: swipe horizontal
  fluido en mobile (gesto físico, no solo tap), con snap-to-card, momentum, y el
  preview cambiando con un crossfade/slide al deslizar — no un salto seco.
- Publicar no es un botón que cambia de texto — es un momento: confirmación breve →
  progreso con pasos visibles (Empujando a tu GitHub → Desplegando en tu Vercel →
  Listo) → cuando termina, la tarjeta "respira" (glow de éxito, no un simple ✓ verde
  plano) y aparece el link real al sitio en vivo con una micro-animación de entrada.
- Micro-feedback en cada acción táctil: like, swipe, publish — algo se mueve, se
  escala levemente, o pulsa. Nunca un cambio de estado instantáneo y seco.

## Estructura de interacción (mobile-first, esto se usa desde el celular)

1. **Chat como línea de tiempo única** — no separar "chat" de "log de build" en
   pantallas distintas. Todo vive en el mismo hilo: el usuario pide, V conversa
   normal, y cuando genera una app la tarjeta de versión aparece inline, como una
   burbuja más — pero con más peso visual que un mensaje de texto (más aire, borde
   propio, elevación).
2. **Deslizable en varios niveles**, no solo el strip de versiones:
   - Deslizar la tarjeta de preview entre "vista móvil" y "vista escritorio" (como
     tabs pero gestuales, swipe lateral con indicador de puntos tipo carrusel).
   - Deslizar hacia arriba en la tarjeta para expandir a pantalla completa (en vez de
     solo un botón de maximizar).
3. **Un solo lugar para "encender el motor"**: cuando V está construyendo, no hay
   pantalla de carga separada — el mensaje de V muestra un estado vivo inline
   ("Escribiendo index.tsx…", "Armando el layout…") con una animación mínima
   (typing dots con gradiente violeta, ya existe el patrón — extiéndelo) antes de
   que aparezca la tarjeta.

## Lo que NO quiero

- No quiero una pantalla de "dashboard de builds" separada del chat — eso ya existe
  en otra parte del producto (La Forja, para el owner) y es intencionalmente más
  fría/técnica. Este módulo es el opuesto: cálido, conversacional, para cualquier
  usuario.
- No inventes paleta nueva — ya tienes los tokens (`vf-*`, violeta `#7c3aed`→cian
  `#22d3ee`, fondo `#0a0a0f`, glass) y el patrón de card de `VersionCard`. Este
  prompt es sobre movimiento, ritmo y gesto — no sobre color.
- No agregues pasos de fricción nuevos (confirmaciones extra, formularios) — cada
  paso nuevo en el flujo de "pedir → ver → publicar" le resta dopamina.

## Referencia de tono

Piensa en la sensación de: v0.dev cuando revela un componente, Arc Browser cuando
abre una pestaña, Linear cuando completas un issue. Rápido, con peso, nunca gratuito.
