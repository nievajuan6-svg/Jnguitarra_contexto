# Contribuir

Flujo de trabajo humano (issue #4). Las reglas técnicas están en `AGENTS.md` y
`docs/reglas/`; el setup del entorno está en `docs/onboarding.md`.

## Flujo

1. Rama nueva por cambio, desde `main`. Nunca commitear directo a `main`.
2. PR contra `main`, con el template (se completa solo al abrirlo). Los tres checks —
   typecheck, lint y test — tienen que estar verdes antes de pedir revisión (`build`
   además cuando corresponda, ver `AGENTS.md` §Verificar).
3. Entrada en `docs/bitacora.md` en el mismo PR, no después.
4. Si el cambio toca un flujo de usuario (login, compra, progreso, panel de admin...),
   la sección QA del template no es opcional — ver el PR #3 como ejemplo de referencia.
5. Si el cambio depende de una librería, framework, API o servicio externo, validar contra
   [Context7](https://context7.com/) si aplica, usando la versión correspondiente.
6. Merge cuando los checks están verdes. Preview de Vercel (automático por PR, issue #7) para el QA visual
   una vez que exista.

## Quién decide qué

| Decide Juan | Decide quien desarrolla |
|---|---|
| Copy del sitio (todo texto que ve un visitante) | Cómo se implementa algo |
| Producto: qué herramienta, qué ruta, qué plan | Refactors, estructura de archivos |
| Precios y qué es gratis vs. pago | Elección de librerías, patrones técnicos |
| Diseño visual — pedidos y aprobación | Nombres de variables, organización del código |

Ante la duda, preguntar es más barato que adivinar mal y rehacer.

## Antes de abrir el PR

```bash
npm run typecheck && npm run lint && npm test
```

Ver `AGENTS.md` §Verificar para cuándo corresponde además `npm run build` o
`npm run medidas`.
