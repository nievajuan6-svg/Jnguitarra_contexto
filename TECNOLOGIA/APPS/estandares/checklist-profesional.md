# Checklist profesional

Es la base que usan las skills de revisión (`.claude/skills/`). **Ninguna casilla se marca sin evidencia** (archivo y línea, salida de un comando, captura). Resultados posibles: ✅ verificado · ❌ falla · ⚠️ riesgo · ❔ no verificable con lo que hay · ➖ no aplica.

## Perfil del proyecto (se declara en su `ESTADO.md`)
No todo se mide igual. Cada app o herramienta declara su perfil y la revisión aplica lo que corresponde:

| Perfil | Qué es | Qué se aplica |
|---|---|---|
| **pública** | La usa gente ajena (web, alumnos, la futura super app compartida) | Todo el checklist |
| **interna** | Solo para uso propio (revisor, lector, importador, panel) | 5.1 código, 5.3 datos (sobre todo no perder tu trabajo), 5.7 respaldo; el resto «➖ no aplica» salvo que cambie el perfil |

Criterio de Juan (13/10/2026): el checklist lo corre el LLM de forma automática; la seguridad de lo interno es liviana (uso propio, código abierto).

## 5.1 Código y proyecto
- [ ] Git con commits de mensaje claro (qué y para qué).
- [ ] `README`/`CLAUDE.md` de la carpeta: qué es, dónde vive, qué no tocar, cómo probar.
- [ ] `ESTADO.md` al día (etapa, próximo paso).
- [ ] Tests automáticos para la lógica crítica (el núcleo, no la pantalla).
- [ ] Una prueba de regresión antes de cambiar algo que ya anda.
- [ ] Un archivo, una responsabilidad; comentarios que explican el porqué.

## 5.2 Seguridad (referencia: OWASP Top 10:2025) — perfil pública
- [ ] Control de acceso verificado en el servidor, no solo ocultando botones. *(A01)*
- [ ] Configuración segura: sin credenciales por defecto ni modo debug en producción. *(A02)*
- [ ] Dependencias auditadas y lockfile versionado. *(A03)*
- [ ] HTTPS y contraseñas nunca en claro. *(A04)*
- [ ] Entradas validadas en el servidor; consultas parametrizadas. *(A05)*
- [ ] Se pensó qué puede salir mal antes de construir. *(A06)*
- [ ] Autenticación con proveedor probado. *(A07)*
- [ ] Despliegues desde fuentes confiables. *(A08)*
- [ ] Logs útiles y alguien se entera si algo falla. *(A09)*
- [ ] Los errores no filtran información interna. *(A10)*
- Siempre (también interno): ningún secreto en el repo; `.env` ignorado; las rutas de archivos de un servidor local no dejan salir de su carpeta.

## 5.3 Datos y privacidad
- [ ] Esquema con migraciones versionadas en Git.
- [ ] Backups y restauración probada al menos una vez.
- [ ] Se sabe qué datos personales se guardan y por qué.
- [ ] **Lo que no se puede regenerar se versiona** (correcciones del revisor, notas, bitácora); lo regenerable no.
- [ ] Pagos delegados a un procesador.
- [ ] **Contenido de terceros:** de cada tema se nombra al autor; del libro se toman solo los acordes del autor original (no la edición ni la impresión) y se anota la fuente en `origen`.

## 5.4 Accesibilidad (WCAG 2.2 AA) — perfil pública
- [ ] HTML semántico y títulos coherentes. [ ] Todo operable con teclado, foco visible. [ ] Contraste suficiente. [ ] Formularios con etiquetas y errores claros. [ ] Imágenes informativas con texto alternativo.

## 5.5 Rendimiento — perfil pública
- [ ] Lighthouse/PageSpeed corridos y guardados. [ ] Imágenes optimizadas y carga diferida. [ ] Core Web Vitals contra los umbrales **vigentes** en web.dev (se consultan en el momento).

## 5.6 PWA — si aplica
- [ ] Manifest e íconos. [ ] Service worker con estrategia de caché y de actualización. [ ] Instalación y modo sin conexión probados en Android e iOS reales.

## 5.7 Operación
- [ ] Entornos separados (local / staging / producción) cuando hay producción.
- [ ] Plan de reversión (`publicar-en-web.mjs --revertir`, `git revert`, la marca `antes-de-…`).
- [ ] Seguimiento de errores en producción.
- [ ] `PUBLICAR_EN_WEB.md` al día; inventario de servicios, costos y renovaciones.
