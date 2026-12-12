> **PARA MÁS ADELANTE el 18/10/2026:** idea sin diseño ni código, para más adelante. Pendientes vigentes: `docs/pendientes.md`.

# Plan: skill de teoría / importación de temas

> **Estado: 🔵 idea — solo el principio, sin diseño ni código (30/09/2026).** Se arma en una
> iteración aparte. Este documento fija la idea y lo que `plan_machetemodal.md` tiene que
> dejar listo para que el skill funcione bien.

## La idea

Un skill que corra desde el **motor de teoría** (la app aparte de Juan, separada de la web
por ahora) y permita:

1. **Importar temas en masa** (por ejemplo 5.000 de una vez) a la tabla `temas` de
   Supabase, sin tocar la web.
2. **Actualizar la teoría** que comparten las herramientas (`teoria.js`), para que una
   mejora del motor llegue a todas las apps de una vez.

## Qué se hace ahora para que eso funcione (en `plan_machetemodal.md`, F0)

- Los temas viven en Supabase (`temas`), con `formato_version`, `estado` (`ok`/`revision`) y
  `origen`; escritura solo con `service_role`, desde fuera de la web.
- El **cifrado real** es la fuente de verdad; los grados se derivan con el motor, así una
  mejora del motor no obliga a reimportar.
- La teoría vive en un módulo puro (`public/herramientas/comun/teoria.js`) que el motor
  puede sobrescribir, con un golden set de tests que dice si algo se rompió.
- La regla para cuando se trabaje en el motor está en `src/herramientas/REGLAS_MOTOR.md`.

## Lo que el skill tendrá que resolver (a diseñar después)

- Parsear con el mismo parser de la app, validar (`zod`), detectar duplicados
  (título + compositor).
- **Dry-run** con informe: importable / rechazado / acordes no reconocidos.
  Lo no reconocido se marca `REVISION`, nunca se guarda como correcto.
- Aplicar en lotes e **idempotente** (reimportar no duplica).
- Cómo guarda la clave `service_role` (nunca en el repo ni en el cliente).
- El formato de entrada: **lo define el motor** (todavía no está decidido).
