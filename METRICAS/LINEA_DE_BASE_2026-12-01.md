---
estado: vigente
actualizado: 2026-12-01
---
# Línea de base de la web — 01/12/2026 (últimos 30 días)

Referencia para los próximos contenidos y para comparar diciembre contra noviembre. **Sin datos personales** (los nombres y mails están solo en `datos/metricas-panel-2026-12-01.md`, que no se comparte).

**Fuentes:** panel de la web (base propia, personas) y Google Analytics (`datos/ga4/historial/2026-12-01/`, conjunto; incluye las visitas propias de Juan). Para repetir: `python -I scripts/ga4_descargar.py` desde `METRICAS/`.

## Panel de la web (personas)
| Dato | Valor |
|---|---|
| Personas con movimiento | 74 |
| Cuentas nuevas | 36 en 30 días (+64% contra los 30 anteriores); 5 en los últimos 7 días |
| Mail nuevos por puerta | Regalo 27 · Lista de espera 5 |
| Mini-curso | 65 anotados · 57 completos · 7 en curso · 1 baja |
| Mails automáticos | Mini-curso paso 1: 61 · Bienvenida: 37 · Invitación comunidad y cuenta gratis: 33 · Cierre del mini-curso: 29 · Invitación a un curso gratis: 20 · Retomar curso a los 7 días: 10 · Oferta: 2 |
| Ventas según el panel | 0 (Curso EGC, Libro, Rutas, Ritmos Folclóricos). **El panel no registra lo de Tiendup** |
| Ventas según Tiendup (libro) | 1 en los últimos 30 días (26/11) · 11 desde agosto, todas a $20.000 salvo una de USD 25. 3 de los 21 tibios/semitibios ya lo compraron |
| Comunidad | 0 mensajes en los últimos 7 días |
| Clics por mail (Redactar) | Aviso de membresía 10/11: 9 de 72 (13%) · Vivo 17/11: 5 de 78 (6%) · Curso La Flor Azul 2/11: 5 de 55 (9%) |
| Tibios (volvieron en 2 o más días distintos, sin contar clics de «confirmar cuenta» ni cuentas de prueba) | 16 personas con ese movimiento: 3 ya compraron el libro (calientes) y 13 no compraron nada (tibios). Otros 5 miraron la membresía un solo día. Nadie compró membresía |

## Google Analytics (conjunto)
| Dato | Valor |
|---|---|
| Visitas / personas | 135 sesiones · unas 58 personas |
| Celular / PC | 75 / 60 sesiones |
| De dónde llegan (sesiones) | Directo 67 · Mail 18 · YouTube (descripción) 12 · Google 11 · Instagram ~7 · Facebook/Meta ~10 |
| Páginas más vistas (vistas/personas) | Home 74/26 · Login 51/18 · Curso Rasgueo de chacarera en 8 capas 46/12 · Membresía 29/14 · Vivo 27/6 · Registro 24/14 · Regalo 14/7 · Libros 4/4 |
| Herramientas (vistas/personas) | Hojas de arreglos 29/7 · Diagramas de mástil 23/5 · Bombo 20/5 |
| Eventos | Clics en botones 450 (34 personas) · Video: inicio 48, avance 134, completo 1 · No hay evento de compra |
| YouTube | Los links de las descripciones llevan origen `youtube`, medio `descripcion`, campaña `curso-1` (el curso, no el video): 12 sesiones, todas al curso de las 8 capas. **No se sabe de qué video puntual** |

## Cómo se comparan
- Para contar **personas** manda el panel; Analytics sirve para saber **de dónde llegan** y qué páginas miran.
- No cuadra: el panel cuenta 36 cuentas nuevas y Analytics ve 14 personas en `/registro` (a comprobar: bloqueadores o cuentas creadas por otro camino).
- Las compras no figuran en Analytics; viven en Mercado Pago y Tiendup.
- Lo que no se mide todavía: de qué video de YouTube viene cada clic, el nombre de cada botón (`clic_boton`) y cuántos llegan al pago.

## Decisiones que se apoyan en esto
Producto de diciembre, meta y palabras clave: `memory` de Juan «Oferta de diciembre»; tarjetas y próximos pasos en `MAPA.html` («Tibios y métricas»).
