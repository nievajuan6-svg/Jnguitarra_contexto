---
name: cerrar
description: "Cierra una sesión que cambió archivos: actualiza memory.md, ESTADO.md y bitácora del área tocada. Usar cuando digo «cerremos» o «terminamos». No usar si no se cambió nada, ni para hacer commit o push."
---
Trabajás en `C:\Users\dell\Desktop\ESCUELA DE GUITARRA`. Hacelo corto: solo lo que se hizo.
1. **`memory.md`** (máx. 40 líneas): sumá 1-2 novedades de 1-2 líneas cada una (la más nueva arriba, máx. 7 días), borrá lo hecho, unificá los pendientes parecidos y sacá lo viejo aunque no esté terminado (queda en su `ESTADO.md`). **Sin ALTA/MEDIA/BAJA ni fechas.**
2. **`ESTADO.md` del proyecto tocado** y **una entrada nueva en su bitácora** (`BITACORA.md` o `docs/bitacora.md` de esa área): qué se hizo, qué quedó, dónde se retoma.
3. Si apareció una herramienta nueva: `HERRAMIENTAS.md` (y subí su `actualizado:`). Si apareció una carpeta nueva: el `CLAUDE.md` de su área. Si este cierre tocó herramientas o carpetas, corré `python -I .claude/skills/cerrar/verificar_rutas.py` y arreglá las rutas que avise.
4. Sin commit ni push (los cierra Juan): decile en una línea qué quedó listo para commitear.
5. **Tablero:** repasá `TABLERO.md` (las tarjetas que muestra MAPA_V2): sumá o ajustá tarjetas según lo que cambió, **en lenguaje simple y corto (1-2 frases, sin rutas ni siglas)**, y no pises lo que Juan movió.
6. **Si se tocó `MOTOR/` o algo que lea teoría:** pasá la **revisión** de `MOTOR/NORMA_DEL_MOTOR.md` §4 (¿escribí tablas o reglas musicales fuera del motor madre? ¿quedó en bitácora y en `CAMBIOS_PARA_LA_WEB.md`? ¿avisé qué espera revisión?). Si alguna da «sí», corregila antes de cerrar.
