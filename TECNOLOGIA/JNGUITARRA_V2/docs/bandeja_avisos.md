# Bandeja de avisos (la campanita) — 19/10/2026

> **30/10/2026 (pedido de Juan):** ya no hay popups, carteles fijos ni niveles. **Un aviso es un aviso: vive en la campanita.** Lo que dice más abajo de los niveles «destacado» e «importante», del popup, del cartel y del estado `cerrado` quedó atrás (ver la bitácora del 30/10). Las columnas `nivel` y `cerrado_en` siguen en la base sin usarse.

Reemplaza a los dos mecanismos anteriores (avisos emergentes de la `0070` y campanitas con cuentas distintas). Pedido de Juan: «los popups, avisos de cositas nuevas que pasan por ahí; la campanita, algo más general, tipo Facebook». Migración: `supabase/migrations/0071_bandeja_avisos.sql` (absorbe a la 0070).

## Cómo funciona

**Una bandeja por persona** (`comunidad_avisos`, una fila por cuenta y aviso). La alimentan:
- **Respuestas** a sus mensajes (agrupadas: «Ana y 2 más te respondieron…»), devoluciones y moderación — como antes, ahora con estado.
- **Avisos de Juan** (`avisos_campanas`): al publicar un mensaje con adjuntos, el recuadro «Avisar también fuera de la comunidad» reparte una fila a cada cuenta de la audiencia.

**Estados por aviso y persona** (como Facebook):
| Estado | Cuándo | Efecto |
|---|---|---|
| `visto_en` | abre la campanita, la página `/avisos`, o toca/cierra el aviso | baja el número rojo |
| `leido` / `leido_en` | toca el aviso | deja de estar resaltado |
| `clic_en` | toca el botón del aviso | métrica |

**Sin niveles:** todo aviso va a la campanita. Además de los de la comunidad, cuando Juan le escribe a alguien en el panel (Marketing → Redactar → Panel) cada destinatario recibe un aviso «Juan te envió un mensaje» que lleva a `/dashboard/mensajes` (`datos/mensajesPanelAviso.ts`), y el número naranja de «Mensajes» en el menú del panel (`useMensajesNuevos.ts`) hasta que entra a leerlos.

**Audiencias:** todas las cuentas, alumnos de cohortes, con suscripción o ruta, cuentas gratis (`dominio/comunidad/bandeja.ts`, mismos segmentos que Marketing; nunca la gente sin cuenta). Un admin no recibe avisos.

**Mail** (opcional, tres opciones): sin mail · **ahora** a toda la audiencia (el motor de tandas de Redactar; respeta bajas y preferencias) · **de rescate**: a las 24 h, solo a quien todavía no vio el aviso. El rescate lo manda el cron diario (`/api/cron/envios`, `enviarRescates`) a quien puede recibir novedades; se «toma» antes de mandar para no duplicar y se descarta pasada una semana.

**Duración:** los avisos **no vencen ni se borran** (como Facebook). La campanita muestra los últimos 5, que van bajando a medida que llegan nuevos; todo el historial está en `/avisos`. «Ver todos los anuncios» lleva al canal de anuncios de la comunidad.

**Preferencias** (`avisos_preferencias`, página `/avisos`): la cuenta puede apagar «respuestas y devoluciones». Los avisos de Juan y de moderación llegan siempre.

## Dónde está cada cosa
| Pieza | Archivo |
|---|---|
| Reglas puras (niveles, audiencias, textos agrupados, rescate) | `src/dominio/comunidad/bandeja.ts` |
| Número de la campanita (una sola regla) | `totalCampana` en `src/dominio/comunidad/novedades.ts` |
| Bandeja (leer, ver, leer, cerrar, agrupar) | `src/datos/comunidadAvisos.ts` |
| Publicar, estadísticas, rescate | `src/datos/avisosCampanas.ts` |
| Preferencias | `src/datos/avisosPreferencias.ts` |
| Acciones de la cuenta | `src/acciones/avisos.ts` |
| Publicar desde la comunidad | `enviarMensaje` en `src/acciones/comunidad.ts`, `Compositor.tsx` |
| Campanita del header / de la comunidad | `src/ui/CampanaAnuncios.tsx`, `comunidad/CampanaAvisos.tsx` (comparten el cajón lateral `CajonAvisos` y la tarjeta `ItemAviso`) |
| Historial y preferencias | `/avisos` (`HistorialAvisos.tsx`) |
| Métricas de la comunidad y de cada aviso | `/comunidad/admin/metricas`, `src/datos/comunidadMetricas.ts` |

## Reglas que se respetan
- La campanita **no depende** de que la comunidad esté abierta; los canales con novedades (anuncios) sí.
- El header **no** muestra la charla de la cohorte (decisión del 14/10); la campanita de la comunidad sí.
- Sin la `0071` nada se rompe: la bandeja cae al comportamiento anterior (`leido`) y publicar avisa que falta la migración.
- Cualquier cambio acá toca **mail** (rescate): documentarlo en la bitácora.

## Ideas que quedaron para después
- Programar un aviso para una fecha y hora; retirar un aviso desde la pantalla.
- Audiencias más finas (una cohorte puntual, gente inactiva); preferencias por tipo.
- **Novedades de la web en la campanita** (cursos nuevos, material, cambios): idea de Juan, pendiente de diseñar.
- Notificaciones push (el siguiente escalón del «mail de rescate»).
