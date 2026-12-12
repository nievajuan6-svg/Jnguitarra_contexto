# Evaluación de hosting para vender (13/11/2026)

Pedido de Juan: tiene Vercel **Hobby** (gratis) y quiere saber qué otro servicio permite **cobrar** con la web en plan gratuito; no le importa cambiar de hosting ni migrar variables de entorno. Búsqueda del 13/11/2026. Marco **[verificado oficial]**, **[de terceros]** (artículos y comparadores, a confirmar en la página oficial) y **[opinión mía]**.

## El hecho que dispara esto
- **[verificado oficial]** Las guías de uso justo de Vercel dicen que el plan Hobby es **solo para uso personal no comercial** y que todo uso comercial requiere Pro o Enterprise ([fair use guidelines](https://vercel.com/docs/limits/fair-use-guidelines), [plan Hobby](https://vercel.com/docs/plans/hobby)). Comercial = cualquier despliegue usado para el beneficio económico de alguien involucrado en el proyecto. Una web que promociona y cobra tus servicios cae ahí, aunque todavía no haya ventas.
- Consecuencia: aparte del tope de CPU, **estar cobrando desde Hobby es un riesgo de suspensión por términos**.

## Opciones
| Opción | Uso comercial | Límite en gratis | Next.js 15 | Costo de migrar | Veredicto |
|---|---|---|---|---|---|
| **Vercel Pro** (quedarse) | Sí [oficial] | USD 20 por usuario/mes con USD 20 de crédito de uso [de terceros]; el CPU de más se paga por uso en lugar de suspender [a verificar en tu cuenta] | Nativo | Ninguno | Lo más barato en tiempo; cuesta USD 20/mes |
| **Netlify Free** | Sí [de terceros; confirmar en sus términos] | 300 créditos/mes con **tope duro: al llegar, el sitio se pausa** [de terceros] | Por adaptador (menos integrado que Vercel) | Medio: variables, DNS, los 3 crons de `vercel.json` hay que rehacerlos, webhooks, URLs de retorno | Posible, pero la pausa dura es peor que lo actual |
| **Cloudflare Workers** (Next.js 15 con OpenNext o vinext) | Sin texto oficial que lo prohíba ni lo autorice [no verificado]; en Free no se soportan videos ni archivos grandes (los tuyos están en Bunny) | Free: 100.000 pedidos/día y **10 ms de CPU por pedido** [oficial]; los **archivos estáticos son gratis e ilimitados** [oficial]; lo dinámico corre en el Worker y cuenta. **Paid: USD 5/mes**, 10 M de pedidos y 30 M de ms de CPU incluidos, hasta 30 s de CPU por pedido [oficial] | Next 15 por adaptador (OpenNext) o vinext, que Cloudflare marca como beta; Server Actions, middleware e ISR figuran como soportados [oficial] | Alto | **[opinión]** Free no sostiene panel, login, pagos ni webhooks: un render de servidor ronda 80 ms de CPU en un caso real publicado, contra 10 ms permitidos. Paid a USD 5 sí es candidato (más barato que Vercel Pro) |
| Render, Railway, Fly | No investigados | No encontré un plan gratuito permanente comparable | — | Alto | Sin datos |

## Recomendación [opinión mía, decide Juan]
1. **Mientras el foco es vender «algo», Vercel Pro (USD 20/mes) es la opción de menor riesgo y menor trabajo**: cumple los términos, no cambia nada del código y saca la suspensión por CPU de la lista de peligros. El tiempo que costaría migrar y rehacer crons y webhooks vale más que ese gasto.
2. Si el gasto fijo es el problema, **antes de migrar a nada**, medir: en Vercel → Usage, anotar las 5 funciones con más CPU (lo hace Juan). Con ese dato se sabe si una opción gratuita aguantaría.
3. La opción gratuita más realista es Netlify, con su tope duro; Cloudflare gratis no la veo viable para esta app.

## Si se decide migrar: lista de lo que hay que mover
- Variables de entorno (la lista está en `.env.example`) y `NEXT_PUBLIC_GA_ID`.
- DNS de `jnguitarra.com` (y la redirección a `www`).
- Los 3 crons de `vercel.json` (`recordatorios-cohorte`, `envios`, `suscripciones`) y su `CRON_SECRET`.
- Avisos de pago: URLs de los webhooks en Mercado Pago, TiendUp y Resend; URLs de retorno de Mercado Pago.
- Supabase: URLs de redirección de Auth. Cloudflare Turnstile: dominio.
- `next.config.ts` (redirecciones y CSP).
- Antes de tocar nada: respaldo de la base (`guia_respaldos_y_monitor.md`) y una etiqueta de git.

## Fuentes
[Vercel fair use](https://vercel.com/docs/limits/fair-use-guidelines) · [Vercel Hobby](https://vercel.com/docs/plans/hobby) · [Cloudflare Workers limits](https://developers.cloudflare.com/workers/platform/pricing/) · comparadores de precios de Netlify y Vercel de 2026 (terceros; confirmar en netlify.com/pricing y vercel.com/pricing).
