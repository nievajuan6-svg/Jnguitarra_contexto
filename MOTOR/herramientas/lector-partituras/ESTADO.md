# Lector de partituras con Claude (revisor y exportador)

- **Etapa:** Prototipo
- **Perfil:** interna
- **Última actualización:** 2026-10-13
- **Decisión de triage:** Avanzar

## Qué es
PDF de partituras → JSON de armonía leído por Claude (Haiku) → SVG editable estilo Machete; revisor local para comparar y corregir; exportador de lo aprobado al formato v2.

## Para quién es
Juan (uso personal; si lo usan alumnos tiene que ir por clave de API).

## Datos que maneja
- Trabajo no regenerable: `salida/*/json` (lo leído y corregido, versionado).
- Contenido de terceros: se cita al autor; solo los acordes del autor original; fuente en `origen` (ADR-002).

## Stack
Python (lector, `.venv` de MOTOR_TEORIA) + Node sin dependencias (revisor, exportador, núcleo del SVG).

## Dónde vive y qué se publica
No se publica. Se usa con los `.bat` de la carpeta y `TUTORIAL_PASO_A_PASO.md`.

## Próximo paso concreto
Pruebas automáticas del núcleo (`node --test`) y leer más páginas del libro de folclore.

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
