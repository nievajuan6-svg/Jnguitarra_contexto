---
tipo: guia
area: aprender
estado: vigente
actualizado: 2026-11-17
---
# Cómo aprende la escuela (una página)

Claude no aprende solo entre sesiones: aprende **lo que queda escrito** acá y se lee antes de trabajar. Detalle completo: `SISTEMA_QUE_APRENDE.md`.

## El ciclo
```
Material nuevo (vivo, clase, grabación) ─► skill contenido ─► propuestas (2-3 reels, comunidad, YouTube si es gratis)
        ▲                                                              │ Juan aprueba
        │                                                              ▼
APRENDIZAJES.md ◄─ Juan confirma ◄─ PROPUESTAS.md ◄─ skill semana ◄─ publicado con link medido
 (lo ÚNICO que se lee                                    (lunes: métricas + transcripciones)
  antes de un guion)
```

## Las fuentes y qué se saca de cada una
| Fuente | Dónde está | Qué se saca |
|---|---|---|
| Métricas de Instagram y Facebook | `METRICAS/datos/meta/` (API de Meta; `scripts/`) | Qué pieza trajo alcance, guardados, compartidos (siempre las dos redes) |
| Google Analytics | `METRICAS/` (API ya enlazada) | Visitas y orígenes a la web |
| Comunidad, altas y bajas | la web (admin) | Cuántos activos, quién se va |
| Transcripciones de clases y vivos | `TRABAJO/TRANSCRIPCIONES/` | Dudas que se repiten, temas fuertes, cómo explica Juan |
| Lo que Juan dice en la sesión | la conversación | Cómo enseña y decide (skill `aprender`, modo canon) |

## Los archivos
| Archivo | Qué es |
|---|---|
| `APRENDIZAJES.md` | **Lo confirmado por Juan**, en tarjetas. Lo único que Claude lee antes de un guion |
| `PROPUESTAS.md` | Lo que Claude cree haber aprendido, esperando el OK |
| `CRITERIOS.md` · `FORMATOS.md` | Cuándo conviene cada formato · qué formatos existen y cuáles están construidos |
| `SEMANAS/AAAA-MM-DD.md` | Informe del lunes: números + transcripciones de la semana + 3 propuestas |
| `SISTEMA_QUE_APRENDE.md` | Las reglas completas (niveles pista/probando/confirmado, personas y no %, una cosa por vez) |

## El ritual del lunes (flexible)
1. Juan dice «¿cómo fue la semana?» (o abre Claude un lunes y el aviso lo recuerda) → skill `semana`.
2. Claude arma `SEMANAS/<lunes>.md` y deja 3 propuestas en `PROPUESTAS.md`.
3. Juan confirma, ajusta o descarta (en Obsidian o hablando) → skill `aprender` lo pasa a `APRENDIZAJES.md`.
4. El próximo guion nace de `APRENDIZAJES.md`.

*Si algo de esta guía no sirve, se ajusta: es una guía, no una ley.*
