# Idea: servidor MCP de analítica (conexión con el CRM / la base de datos)

Anotado el 2026-11-06 a pedido de Juan. **Solo es una idea escrita: no se construyó nada todavía.**

## Qué quiere Juan
Armar un servidor MCP de analítica, o una conexión con el «CRM» / la base de datos, para que Claude pueda consultar los números del camino del cliente (reel → web → mail → cuenta → compra) sin que Juan tenga que bajar informes a mano.

## Qué es un MCP, en simple
Un MCP es un «enchufe» que le da a Claude herramientas nuevas. Hoy Claude solo lee archivos de la carpeta. Con un MCP podría preguntar directo: «¿cuántas visitas y cuántos mails trajo el reel de CHACARERA esta semana?» y recibir la cifra. El MCP define **qué preguntas se pueden hacer** y **qué datos devuelve**; lo que no está en esa lista, Claude no lo puede tocar.

## Qué «CRM / base de datos» hay hoy (verificado en `PLAN.md`)
- No hay un CRM aparte: lo que hace de CRM está en la **base de la web (Supabase)**: `contactos`, `contacto_visitantes`, `eventos_uso`, `ventas`.
- Meta (Instagram/Facebook) se baja con los scripts de la fase 1 (todavía no existen).
- Si Juan usa otro CRM (planilla, Skool, Resend, etc.) hay que decirlo: **a confirmar**.

## Cuatro caminos posibles (de menos a más riesgo)
| # | Camino | Qué da | Riesgo |
|---|---|---|---|
| A | **MCP propio de solo lectura sobre los archivos de `METRICAS`** (`datos/meta/*.json`, `web/` con el «Informe para Claude») | Claude consulta redes + informe de la web con herramientas como `resumen_semana`, `ranking_reels`, `camino_por_campana` | Mínimo: no toca la web ni la base |
| B | **MCP propio sobre la ruta `GET /api/exportar/metricas`** (capa 3 de `PLAN.md`) | Datos de la web en vivo, ya **agregados y sin mails ni nombres** | Bajo; requiere antes hacer la capa 3 en la web (con aprobación de Juan) |
| C | **Conectar directo a la base (Supabase)**, por ejemplo con el MCP oficial de Supabase en modo solo lectura | Consultas libres en SQL sobre todas las tablas | **Alto**: puede ver mails, nombres y ventas de alumnos. Si se hace: usuario de base de solo lectura, solo vistas agregadas, nunca `ventas`/pagos crudos |

| D | **Google Analytics 4 (GA4)**, con el servidor MCP oficial de Google Analytics | Visitas, páginas, origen del tráfico y conversiones de la web, sin escribir código de consulta. **GA4 es gratis** | Bajo si se da acceso de solo lectura. **A comprobar:** si jnguitarra.com ya tiene GA4 instalado (no se miró el código) y si el MCP oficial sigue disponible y con qué permisos |

**Decisión de Juan (2026-11-06):** se agrega **GA4** al plan y se arranca con **su MCP propio (camino A)**, que "podría funcionar muy bien". GA4 va después, como segunda fuente de datos de la web junto a la capa 3.

**Recomendación:** empezar por **A** (sirve ya, no toca nada sensible), seguir con **B** cuando se haga la capa 3, y dejar **C** para el final y solo con vistas agregadas. Esto respeta las reglas de `CLAUDE.md`: sin datos personales, la web solo con aprobación, nada de pagos.

## Cómo se haría (paso a paso, para que Juan aprenda)
1. Elegir el camino (A recomendado) y la lista de preguntas que Claude podrá hacer (herramientas).
2. Escribir el servidor en `METRICAS/mcp/` con su `CLAUDE.md`. Cada herramienta devuelve solo cifras.
3. Registrarlo en Claude Code (un comando `claude mcp add ...` o un archivo `.mcp.json` en la carpeta) para que aparezca en las sesiones.
4. Probar con datos de ejemplo y verificar que ningún token ni dato personal salga.
5. Recién después, enchufarlo a datos reales.

## Qué se puede hacer con esto (lo que ganaría Juan)
- Preguntar en lenguaje normal por reels, campañas y ventas, y que Claude cruce redes + web.
- Que el comando `/metricas` (nivel 2 de `PLAN.md`) arme el resumen semanal solo.
- Alertas de «este reel está despegando» (nivel 1).
- Más adelante: lo mismo para YouTube.

## Qué NO hace (límites)
- No publica ni responde en redes: eso sigue siendo solo con OK explícito de Juan, cada vez.
- No guarda ni muestra tokens (van solo en `.env`).
- No baja comentarios ni nombres de seguidores.

## Qué está confirmado y qué hay que comprobar
- **Confirmado (por el plan y las fichas):** la web ya mide visitas, mails, cuentas y ventas en Supabase; falta `utm_content` y la ruta de exportación.
- **A comprobar:** si el MCP se puede escribir respetando «solo biblioteca estándar de Python» (los SDK de MCP suelen ser un paquete aparte, o se usa Node); si el MCP oficial de Supabase ofrece modo solo lectura limitado a ciertas tablas; si Juan usa otro CRM además de Supabase.

## Decisiones que necesito de Juan
1. ¿Empezamos por el camino **A** (archivos locales)?
2. ¿Existe otro CRM o planilla además de la base de la web?
3. ¿Está bien instalar un paquete de MCP (rompe la regla «solo biblioteca estándar»), o preferís mantenerla y escribir el servidor a mano?
4. ¿Querés que agregue esta idea al `CLAUDE.md` y `PLAN.md` de `METRICAS` como una fase nueva? (No lo hice porque no lo pediste.)
