---
name: reference-ga4-script-descargar
description: "Cómo bajar datos de Google Analytics 4 a la PC: script ga4_descargar.py en METRICAS, ya conectado y probado el 2026-12-01"
metadata:
  node_type: memory
  type: reference
  originSessionId: 7be4d84d-76e3-4b72-a5ec-fab6f899aee2
  modified: 2026-12-01T17:38:25.434Z
---

Acceso a GA4 funcionando (2026-12-01): `python -I scripts/ga4_descargar.py [--dias 30] [--diagnostico]` desde `METRICAS/`. Guarda fuentes, páginas, eventos, dispositivos y páginas de venta en `METRICAS/datos/ga4/*.json`. Clave en `METRICAS/ga-clave.json` (git la ignora) y `GA4_PROPERTY_ID` en `METRICAS/.env`; el script firma con el `openssl` de Git (sin instalar nada). Tests: `python -I -m unittest discover scripts -p "test_ga4*.py"`.

Línea de base del 2026-12-01 (panel de la web + GA, sin datos personales): `METRICAS/LINEA_DE_BASE_2026-12-01.md`; copia fechada de GA en `datos/ga4/historial/AAAA-MM-DD/`. `MAPA.html` (01/12/2026) tiene 4 pestañas: Kanban (primera, pantalla completa, tarjetas en `TABLERO.md`), Escalera de valor (`.claude/skills/cerrar/escalera_de_valor.html`), Clientes (`clientes.html`, solo conteos por etapa, sin nombres ni mails) y Atajos (dentro de `generar_mapa.py`). Se regenera con `generar_mapa.py`; nunca se edita a mano. La tabla privada de clientes con nombres (fuera de git) está propuesta y sin armar. Los links de YouTube llevan `utm campaña=curso-1` (curso, no video): no se sabe de qué video viene el clic hasta marcar cada link. `datos/metricas-panel-*.md` lleva nombres y mails de alumnos y git NO lo ignora (el del 17/11 ya está subido): no commitear.

**Why:** Juan ya había armado el acceso en otra sesión pero no quedó anotado; faltaba solo el script.
**How to apply:** para métricas de la web (origen, páginas, botones) correr el script en vez de pedirle capturas a Juan. No abrir ga-clave.json ni el .env. GA incluye las visitas propias de Juan (no se pueden excluir). Falta: ver las etiquetas de `clic_boton` (parámetro a comprobar) y registrar la herramienta en `HERRAMIENTAS.md`. Ver [[proyecto-oferta-diciembre-libro-membresia-3m]].
