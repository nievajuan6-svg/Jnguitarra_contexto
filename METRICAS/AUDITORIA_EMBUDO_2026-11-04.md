# Auditoría: el embudo de la imagen contra la web de Juan (2026-11-04)

Referencia: `refes/Esquema-del-embudo-1536x800.png` («Esquema del embudo mínimo viable», Dinamiza Digital). Pregunta de Juan: ¿pasa algo así en mi página?, ¿qué hay que mejorar?, ¿cómo se puede medir?, ¿qué falta construir?

Fuente: código y documentos de `JNGUITARRA_V2` (`/regalo`, `acciones/contactos.ts`, `dominio/marketing/secuencias.ts`, `dominio/regalo/seguimiento.ts`, `dominio/analitica/recorridos.ts`, `datos/meta.ts`, `dominio/marketing/eventosResend.ts`, `docs/plan_mails_automaticos.md`). **No se miró la base de datos:** no se sabe qué automatizaciones están prendidas hoy (se ve en Marketing → Automatizaciones).

## 1. La imagen contra la web

| Paso de la imagen | Qué hay en la web | Estado |
|---|---|---|
| Anuncios / redes → landing | `/regalo`: formulario, 4 videos y PDFs; llega con link medido de Instagram | Está |
| Página «A un paso» | No hay: el formulario está en la misma landing (casilla de consentimiento + anti-bots) | No tiene |
| Correo de confirmación (doble opt-in) | No hay. El mail 1 sale al instante con el link personal a los 4 videos, así que funciona como confirmación | No tiene (lo cubre el mail 1) |
| Página «Gracias» | No hay página aparte: aviso «¡Listo!» en la misma pantalla con botón «Conocé el curso EGC» | Parcial |
| Mail con el regalo | Mail 1: 4 videos, 72 horas de acceso | Está |
| Oferta irresistible | Mail de cierre a los 3 días (`minicurso_5`) y mail de oferta (`minicurso_6`) tras terminar el curso gratis | Está |
| Compra → bienvenida → secuencia 1 | Automatización «Después de comprar» y mail de compra | Existe, apagada de fábrica |
| No compra → secuencia 2 | «Retomar» (7 días), «Después de terminar» (2 mails), «Invitaciones cada 15 días a quien no tiene cuenta» | Existen, apagadas de fábrica |

Nota: el mini-curso pasó de 5 mails a 2 (17/11/2026) por decisión de Juan (fricción). Va contra el esquema de la imagen, pero es decisión tomada.

## 2. Cómo se mide hoy

- **Métricas → Recorridos → `/regalo`:** visitas a la página → mail dejado → play y PDF de cada video → «terminaron los 4 videos» → clic en «Ver el curso EGC» → landing EGC → clic en pagar → pagaron.
- Seguimiento por persona del mini-curso (semáforo de mails y videos), widget de mails que salieron, aviso de rebotes y quejas (webhook de Resend), clics de los mails si Resend tiene el seguimiento de clics activado.
- El origen de la primera visita (`utm_source/medium/campaign` y referrer) se guarda y el «Informe para Claude» lo exporta.

## 3. Qué falta (de mayor a menor impacto)

1. **La ruptura red → web:** no existe `utm_content`, así que no se sabe qué reel trajo a quién; Facebook e Instagram por mensaje privado entran mezclados como canal `meta`. (Es la capa 2 del plan de `METRICAS`; requiere aprobación de Juan y no toca pagos.)
2. **Meta no se entera del mail dejado:** el píxel manda solo `PageView` (y un `Lead` de WhatsApp); la API de conversiones manda solo `Purchase` de cohortes. El mail del regalo no se informa como `Lead`. Importa solo si en el futuro hay anuncios pagos. Toca el formulario público: pedir OK antes.
3. **Mails medidos por clics, no por aperturas** (a propósito: las aperturas no son confiables). Confirmar que Resend tenga activado el seguimiento de clics.
4. **Las ventas no guardan su origen:** se reconstruye cruzando mail → contacto → navegador → primera visita; si la persona vuelve otro día sin link cae en «Directo».
5. **No hay medida de compras después de cada mail** de las secuencias (solo cuántas personas recibió cada mail).

## 4. Qué se puede mejorar (sin construir de más)

- Mostrar la pantalla de éxito del formulario («¡Listo!») como una etapa más del Recorrido (hoy existe el clic, no la etapa).
- Prender las secuencias de a una y mirar el efecto; con pocas ventas conviene empezar por «Después de terminar un curso gratis». Los textos de «Llegó a un candado» y «Después de comprar» están pendientes (ver `docs/plan_mails_automaticos.md` §13).
- Probable cuello de botella: entre dejar el mail y ver los 4 videos dentro de las 72 horas; el Recorrido ya lo mide.

## 5. Para el prototipo de `METRICAS`

Sumar un embudo por etapa del esquema (regalo → confirmación → oferta → compra → secuencias) con datos reales cuando existan, y marcar la ruptura red → web como «a construir».

## 6. Decisión de Juan (2026-11-04)

Solo documentar: no se construye nada ahora (ni `utm_content` ni cambios en la web).
