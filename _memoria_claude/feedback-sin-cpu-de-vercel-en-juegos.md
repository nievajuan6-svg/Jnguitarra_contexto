---
name: feedback-sin-cpu-de-vercel-en-juegos
description: Todo lo que guarde un juego (progreso por mail) y las métricas del juego NO pueden gastar CPU de Vercel: navegador→Supabase directo (RLS) y navegador→Google Analytics
metadata:
  type: feedback
---

Juan (21/11/2026): lo que guarda el juego ligado al mail del usuario **no debe gastar CPU de Vercel («fundamental»)**, ni las métricas que la web recibe sobre lo que hace el usuario en los juegos.

**Why:** el plan gratis de Vercel tiene tope de CPU (`docs/reglas/servidores.md` §0); la regla ya existía para métricas (solo Google Analytics, nunca `/api/medir`) y ahora vale para el progreso de los juegos.

**How to apply:** nada de acciones de servidor ni rutas `/api` para progreso/medición de juegos. El guardado va del navegador directo a Supabase con la llave pública y la sesión (RLS por `auth.uid()` + validación de la forma en la base, migración 0119) y la medición sale del navegador a Google (`enviarEventoGoogle`, con consentimiento). El test `dominio/juegos/progresoSinVercel.test.ts` lo cuida. Relacionado: [[proyecto-triadfall-armar-acordes]], [[proyecto-foco-primera-venta]].
