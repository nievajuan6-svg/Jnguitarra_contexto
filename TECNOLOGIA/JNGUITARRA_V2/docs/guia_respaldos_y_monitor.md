# Respaldos de la base y monitor de caídas — paso a paso (13/11/2026)

Para Juan. Lo marcado **[a comprobar]** no está verificado en tu cuenta: se confirma al hacerlo. Contexto: el plan gratuito de Supabase **no hace copias automáticas** (fuentes al final): si la base se rompe o se borra algo, no hay vuelta atrás salvo una copia que hagas vos. Un `pg_dump` funciona en cualquier plan porque se conecta directo a la base.

## 1. Respaldo manual con `pg_dump` (el camino que recomiendo primero)

**Una sola vez**
1. Instalar las herramientas: en PowerShell, `winget install PostgreSQL.PostgreSQL.17`. En el instalador marcá **solo «Command Line Tools»** (no hace falta el servidor).
2. Cerrar y abrir PowerShell, y comprobar con `pg_dump --version`.
3. En Supabase → tu proyecto → botón **Connect** → pestaña de cadenas de conexión → copiá la de **«Session pooler»** (sirve con internet que solo tiene IPv4). Trae `[YOUR-PASSWORD]`: reemplazalo por la contraseña de la base (Project Settings → Database; si no la tenés, «Reset database password» **[a comprobar]** que no afecta a la web, que usa las claves de API). **Esa cadena lleva la contraseña: no la pegues en el chat ni la guardes en un archivo del repositorio.**

**Cada vez que hagas el respaldo** (PowerShell):
```
pg_dump "LA_CADENA_CON_LA_CONTRASEÑA" --format=custom --no-owner --no-privileges --schema=public --schema=auth --file="C:\Users\dell\Desktop\ESCUELA DE GUITARRA\TECNOLOGIA\BACKUP\respaldo-2026-11-13.dump"
```
Cambiá la fecha del nombre. `public` son tus datos (personas, compras, cursos); `auth` son las cuentas y claves de acceso. **No incluye** los archivos de Storage ni los videos de Bunny (esos viven en otro lado).

**Después de hacerlo**
4. Copiá el archivo **fuera de esta PC** (disco externo o tu nube privada). Lleva mails y datos de alumnos: **nunca a un repositorio público**.
5. Frecuencia: una vez por semana y **antes de cada migración**. Ponelo en tu calendario.

## 2. Probar que se puede restaurar (sin esto el respaldo no vale)
1. En Supabase creá un **segundo proyecto gratis** para pruebas (por ejemplo «prueba-restauracion»).
2. Con la cadena de **ese** proyecto: `pg_restore --no-owner --dbname="CADENA_DEL_PROYECTO_DE_PRUEBA" "...\respaldo-2026-11-13.dump"`.
3. Mirá en su Table Editor que estén las tablas y que los conteos se parezcan. **[a comprobar]** `pg_restore` puede dar errores con el esquema `auth` por permisos de Supabase: si pasa, lo importante es que `public` quede bien, y se anota qué hizo falta.
4. Borrá el proyecto de prueba.

## 3. Otros caminos
| Camino | Qué es | Pros / contras |
|---|---|---|
| **A. Manual** (arriba) | Vos corrés `pg_dump` | Gratis, sin claves nuevas en ningún lado. Depende de que te acuerdes |
| **B. Automático con GitHub Actions** | Una tarea programada de GitHub corre `pg_dump` cada semana y guarda el archivo | No depende de tu PC. Pero pone la cadena de conexión de producción como «secreto» en GitHub y hay que escribir la tarea. **[a comprobar]** límites de GitHub para repos privados. Lo armo si decidís este camino |
| **C. Supabase Pro** | Copias diarias incluidas (USD 25/mes según la documentación de terceros) | Cero trabajo, pero es un gasto fijo |

## 4. Monitor de caídas (UptimeRobot, gratis)
1. Entrá a uptimerobot.com y creá una cuenta con tu mail (confirmalo).
2. **«+ New monitor»** → tipo **HTTP(s)** → nombre «jnguitarra.com» → URL **`https://www.jnguitarra.com`** (sin `www` redirige; el monitor mira la dirección final).
3. Intervalo: **5 minutos** (es lo que da el plan gratuito).
4. Contacto de alerta: tu mail. Guardá.
5. Probá que llegue un aviso (UptimeRobot permite enviar una alerta de prueba).
- **[a comprobar]** Una publicación de 2026 sostiene que desde diciembre de 2024 el plan gratuito de UptimeRobot es solo para uso no comercial, y su propia página dice que es para cualquier uso. Verificalo en sus términos al registrarte. Alternativas equivalentes si hiciera falta: Better Stack o similares (no investigadas).

## Fuentes (todas de terceros salvo UptimeRobot/Vercel; verificar con la documentación oficial antes de apoyarse)
- Supabase gratis sin copias automáticas y `pg_dump` en cualquier plan: simplebackups.com/blog/how-to-backup-supabase · erp.blackboxoperations.com/blog/supabase-free-tier-backup-strategies
- UptimeRobot (50 monitores, intervalo de 5 min en el plan gratuito): uptimerobot.com/pricing
