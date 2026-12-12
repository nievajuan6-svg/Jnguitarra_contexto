# Diagramas de mástil

- **Etapa:** Beta (declarado por Juan el 13/10/2026; no verificado app por app)
- **Perfil:** pública
- **Última actualización:** 2026-10-13
- **Decisión de triage:** Avanzar

## Qué es
Diagramas de acordes, escalas y posiciones sobre el mástil, para descargar en PNG o imprimir.

## Para quién es
Alumnos con cuenta gratis.

## Datos que maneja
- ¿Guarda datos personales? Sin verificar (lo decide la web)
- ¿Hay pagos? No en esta app
- Trabajo no regenerable: el código de esta carpeta (versionado en Git)

## Stack
JavaScript plano + marcado en TypeScript (se entrega tal cual a la web, que usa Next.js).

## Dónde vive y qué se publica
Se edita acá; llega a la web con `node publicar-en-web.mjs DIAGRAMAS_MASTIL`. Sus estilos los usa también Machete Modal. URL: `/herramientas/diagramas-mastil`.

## Próximo paso concreto
Correr las revisiones de accesibilidad y rendimiento; tests del núcleo (`_comun`).

## Historial de revisiones
| Fecha | Tipo | Resultado | Informe |
|---|---|---|---|
