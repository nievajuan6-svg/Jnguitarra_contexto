# Contexto de Juan para Claude Duet
**Fecha:** 2026-12-12 · **Actualizar cuando cambien precios o productos.**
**Precios confirmados por Juan el 12/12/2026.** Fuentes: `CLAUDE.md`, `memory.md`, `TABLERO.md`, `ESTADO.md` de cada área, código de la web y la base (Supabase, solo lectura). Lo que no pude verificar dice **«a confirmar con Juan»**. Sin datos personales de alumnos ni claves.

## 1. La escuela en 5 líneas
- Escuela de guitarra online de Juan Nieva (jnguitarra.com), centrada en folklore argentino, ritmos y armonía.
- Vende una **membresía** (cursos, rutas, vivos, comunidad, apps y juegos), cursos por cohorte (EGC, Ritmos Folclóricos), un libro y clases 1 a 1.
- Público: guitarristas de 25 a 44 años (63 % de los seguidores de Instagram) y de 45 o más (27 %); se muestra por Instagram, Facebook y YouTube.
- **Objetivo actual:** vender membresías. **Ya hay 2 vendidas (08/12/2026).** Lo demás está en pausa.
- Juan es profe, no programador.

## 2. Productos y precios vigentes
Montos tal como figuran hoy en la base. Sirve para reconocer qué se vendió por el monto.

| Producto | Monto ARS | Monto USD | Notas |
|---|---|---|---|
| Membresía **mensual** | 15.000 | sin valor cargado | Débito automático de Mercado Pago cada mes |
| Membresía mensual, **precio fundador** (primer mes, cuentas anteriores) | 5.000 | — | Juan confirmó los precios el 12/12; si sigue ofreciéndose, a confirmar |
| Membresía **3 meses** (incluye el libro) | 30.000 | 35 | Pago único |
| Membresía **1 año** (incluye el libro) | 100.000 | 120 | Pago único |
| Membresía **año fundador** | 80.000 | — | Vale hasta el **20/12/2026** (cargado en el panel) |
| Curso EGC (cohorte) | 200.000 | sin valor cargado | 2 cuotas de 100.000. **En pausa hasta el año que viene (Juan, 12/12/2026)** |
| Curso Ritmos Folclóricos (cohorte) | 50.000 | sin valor cargado | **En pausa hasta el año que viene** |
| Ruta suelta (ids 6 y 7) | 25.000 | 30 | A confirmar con Juan si se sigue vendiendo (la ruta se compra completa o se entra con la membresía) |
| Libro «Entender la guitarra · Arreglando canciones» | **a confirmar con Juan** | a confirmar | Lo cobra Tiendup; el precio lo define ahí |
| Clase 1 a 1 | **a confirmar con Juan** | a confirmar | Fuera de la membresía |

- Ventas reales anotadas hasta hoy: **2 membresías el 08/12/2026**, una de **30.000** (3 meses) y una de **80.000** (año fundador). No hay otras ventas anotadas.
- 9 contactos figuran como compradores del libro.
- Fechas de la membresía: corte de cuentas gratis el 01/01/2027 (las 72 cuentas anteriores al 11/11 tienen acceso gratis hasta el 31/12); la oferta llega hasta el 01/02/2027. Sin días de prueba.

## 3. Cómo llegan las ventas
| Medio | Qué es | Qué pasa después |
|---|---|---|
| **Mercado Pago** | Membresía mensual (suscripción), pagos únicos y cohortes en pesos (Checkout Pro) | La web recibe el aviso (webhook), da el acceso **solo** y registra la venta. La persona recibe el mail «**Compra confirmada — JNGuitarra**» (el texto lo edita Juan en Marketing) |
| **Tiendup** | Libro y pago internacional | Tiendup avisa por Zapier a la web; **no entrega acceso**: crea una tarea en «Qué hacer hoy» del admin y Juan invita a mano |
| **PayPal** | Exterior (dólares): la persona escribe por WhatsApp y Juan arma el pago a mano | Acceso **manual** en el admin |

- Asunto y datos exactos de los mails que llegan **a Juan** desde Mercado Pago, Tiendup y PayPal: **a confirmar con Juan** (no están en ningún archivo).
- Datos que la web guarda por venta: tipo, monto, moneda, fecha y referencia del pago.

## 4. Alumnos y clases
- Cohortes (EGC, Ritmos Folclóricos): **en pausa hasta el año que viene**, sin inscripciones nuevas. Quedaron 16 inscripciones confirmadas y 8 pendientes de las anteriores.
- Miembros activos hoy: **a confirmar con Juan** (hay 2 ventas de membresía; las cuentas gratis son otra cosa).
- Convención de nombres de eventos del calendario (individuales, cohortes EGC, curso de folclore, MNM), cantidad de alumnos activos por tipo y días y horarios fijos: **a confirmar con Juan** (no hay nada escrito).
- Vivos: los de la semana se cargan en el Calendario del Editor IA y se exportan a la web. Los vivos gratis y los de membresía son distintos: la cuenta gratis ve los títulos, no entra.
- Las cohortes en vivo (EGC, Ritmos) y las clases 1 a 1 están **fuera** de la membresía.

## 5. Foco actual y decisiones pendientes (al 12/12/2026)
- Foco: vender más membresías con la oferta de diciembre (libro + 3 meses o 1 año).
- Año fundador: cierra el **20/12/2026** (el Tablero sugería esa fecha; era 31/12). Falta decidir si se prueba un valor en dólares.
- Aprobar los textos de los 2 envíos de la campaña (los que ya compraron el libro y los demás).
- Subir la web: tiene 19 cambios sin publicar (panel, Tutoriales, Canciones, Contenido web) y migraciones 0127 a 0137 sin confirmar.
- Probar y publicar el test de nivel (/desafio); grabar los tutoriales cortos (unos 19).
- YouTube «Chacarera trunca»: probar en DaVinci, renderizar y publicar.
- Probar la app de rasgueos en celular.

## 6. En pausa: no tocar ni sugerir
**Cohortes (EGC y Ritmos Folclóricos): hasta el año que viene, no ofrecerlas ni agendar inscripciones.** Web liviana y panel admin desde la PC; mini-curso nuevo, generador de curso y módulo 2 de Armonía; árboles y biblioteca del motor de teoría; lector de partituras y formas folclóricas; unificar cifrados; sonidos de percusión; respaldo en disco externo; achicar `CLAUDE.md`. No proponer cambios al motor de teoría ni nuevas funciones de la web.

## 7. Herramientas y stack
- **Web:** Next.js en Vercel (solo login, pagos y comunidad), repo aparte.
- **Base y login:** Supabase.
- **Mails:** Resend; la web los programa en Marketing → Redactar (cupo de 90 por día).
- **Cobros:** Mercado Pago (suscripción y cohortes), Tiendup + Zapier (libro), PayPal a mano.
- **Medición:** Google Analytics 4 y datos de Meta.
- **Editor IA:** app local de Juan para guiones, reels, calendario y publicar.
- **Video:** DaVinci Resolve y Remotion (animaciones y subtítulos).
- **Notas y código:** Obsidian y GitHub (repo privado de la escuela y este repo de contexto).
- **Claude Code:** trabaja en la PC de Juan con memoria y reglas propias.

## 8. Cómo hablarle y qué no hacer
- Español, **voseo**, simple y concreto, sin jerga. Directo, cero adulación.
- Explicar en pasos numerados; para comparar, tabla.
- Decir qué está probado y qué no. Si falta un dato, decirlo, no suponerlo.
- **Nada se publica ni se responde en redes ni a clientes sin el OK de Juan, cada vez.**
- No usar frases de IA que Juan no dice: «paso a paso», «a tu tiempo», «en vivo», «reales».
- Sin fechas límite ni prioridades ALTA/MEDIA/BAJA: Juan trabaja en sprints abiertos.
- Nada de datos de alumnos en textos de venta.
- Para el alumno no hay principio ni fin: no hablar de «90 días», etapas ni «terminaste».
- No sumar ni quitar cosas que no pidió.

## 9. Avisos que sirven y que no
**Sirven (a confirmar con Juan):** venta o pago nuevo con su monto; pago fallido o baja de membresía; aviso de que se acerca un vivo o una clase del día; mails sin responder de gente que quiere comprar; vencimientos cercanos (año fundador el 20/12, corte del 31/12).
**No sirven (a confirmar con Juan):** resúmenes genéricos de métricas, novedades de herramientas, avisos de tareas sin fecha ni dueño, todo lo del motor de teoría.
