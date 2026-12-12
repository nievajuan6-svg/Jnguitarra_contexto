# Pruebas de la comunidad

Lo que el prototipo ya demostró (se probó en un navegador automatizado, sin errores de consola) y que la versión real **tiene que
volver a cumplir**. Sirve de criterio de aceptación por fase y de lista de tests para `dominio/comunidad/*.test.ts`.

## 1. Tests unitarios de `dominio/` (los más importantes)

Las funciones son puras: un caso por fila, sin base ni red.

### Permisos (`permisos.test.ts`) — Fase 1

Recorrer **cada categoría contra cada tipo de canal**. Esperado:

| Persona | Canal público (bienvenida, reglas, anuncios) | General | Espacio de ruta (no es suyo) | Espacio de ruta (es suyo) | Cohorte ajena | Cohorte propia | Cohorte archivada |
|---|---|---|---|---|---|---|---|
| Visitante | **redirige al login** | — | — | — | — | — | — |
| Gratis | lee | lee y escribe | **lee, no escribe** | — | no | — | no |
| Ruta (vigente) | lee | lee y escribe | lee | lee y escribe | no | — | no |
| Cohorte | lee | lee y escribe | lee | según su ruta | no | lee y escribe | no |
| Suscriptor | lee | lee y escribe | lee y escribe | lee y escribe | no | — | no |
| Admin | todo | todo | todo | todo | todo | todo | **lee, no escribe** |

> En la web **no hay nada público** dentro de `/comunidad`: el Visitante es redirigido al login (el prototipo, en cambio, le deja leer `bienvenida`, `reglas` y `anuncios`). Las demás filas son personas con sesión.

Casos extra obligatorios:
- Nadie escribe en canales `anuncio`, `reglas`, `juegos`, `historial`, `envivo`, `material` (salvo el admin donde corresponde; **nadie** escribe en `reglas` por chat).
- **Cuenta bloqueada:** solo lee `reglas`, ni siquiera lo público.
- **Silenciada o en pausa preventiva:** lee, no escribe.
- Una compra de ruta **vencida** no da escritura; una **suscripción activa** sí en todas las rutas.
- Inscripción `pendiente` o `rechazada` **no** da pertenencia; solo `confirmada`.
- Inscripción con `user_id` nulo **no** da pertenencia a nadie.
- **Libro:** lee y escribe en el espacio Libro y en General, lee las rutas sin escribir y **no** entra a cohortes. Gratis, ruta, cohorte y suscriptor ven el espacio Libro **con candado** y sin contenido.
- Una cohorte archivada **no aparece** en el menú de nadie salvo el admin (y un pedido directo da "no encontrado").

### Categorías (`categorias.test.ts`)
- Sin compras vigentes → Gratis. Cohorte + ruta → dos etiquetas, principal = cohorte. Suscriptor sin cohorte → principal = suscriptor.
- El orden de prioridad es cohorte, suscriptor, ruta, **libro**, gratis.
- **Libro:** se da solo con el **mail verificado** de la cuenta y la marca `compro_libro` de ese mail, sin distinguir mayúsculas. Un mail sin verificar **no** da LIBRO; una compra con otro mail tampoco (solo por alta manual en «Miembros»).

### Antispam (`antispam.test.ts`) — Fase 2
- Enlace de cuenta **gratis** → retiene. Mismo enlace de cuenta de ruta/cohorte/suscriptor/**libro** → **no** retiene. Texto sin enlace → no.
- Direcciones que cuentan: `http://…`, `https://…`, `www.…`, `algo.com`, `.net`, `.org`, `.ar`.
- 5 mensajes en 30 s → pausa (el umbral es configurable de 3 a 10); 4 mensajes → no. 5 mensajes separados por más de 30 s → no.
- El mismo texto 3 veces seguidas → pausa; dos veces → no.
- Cada regla se puede apagar; el admin nunca pasa por el antispam; solo se evalúa en canales de charla.
- Liberar devuelve el mensaje y levanta la pausa; sancionar elimina el mensaje y aplica la sanción elegida.

### Sanciones (`sanciones.test.ts`)
- **Un silencio nunca se levanta solo**, ni al pasar el plazo.
- Plazo cumplido = `vence_el` pasado y sin levantar ni revisar; "Mantener" lo marca revisado y deja de avisar; "Levantar" lo levanta.
- Un bloqueo gana sobre un silencio. Cada acción genera su registro.

### Sin leer (`noLeidos.test.ts`)
- Cuenta solo mensajes de **otras** personas, **no eliminados**, **visibles** para quien mira, posteriores a lo último visto.
- Un mensaje **retenido** no cuenta para los demás; sí para su autor y el admin.
- Abrir el canal lo deja en cero. Lo que ya estaba escrito al empezar no cuenta como nuevo.
- El estado de "visto" es **por persona**.

### Agrupar mensajes (`agruparMensajes.test.ts`)
- Mismo autor, mismo día, seguidos → se juntan. Distinto día → separador y nuevo encabezado. Una respuesta, un eliminado o un retenido **rompen** el grupo.

### Actividades y entregas — Fases 3 y 4
- La **corrección se hace en el servidor**; la respuesta correcta no llega al cliente antes de contestar.
- Un borrador no lo ve nadie más; despublicar o eliminar lo saca del historial de los alumnos.
- Validación del editor: título obligatorio; cada pregunta con enunciado, ≥ 2 opciones con texto y una correcta con texto; el video con enlace.
- Entregas: `borrar_en = fin + 30 días`; el borrado es **idempotente** (404 = ya borrado); si Bunny falla no se marca nada; la devolución escrita sobrevive;
  "conservar" solo con permiso registrado; sin consentimiento no se puede subir.

## 2. Pruebas en el navegador (manuales o E2E)

Hacerlas con cuentas reales de cada categoría (el prototipo usaba "Ver como").

**Apertura y entrada (`/comunidad`)**
- Sin sesión, `/comunidad` redirige a `/login?volverA=/comunidad` y, tras entrar, vuelve y cae en el panel (`/comunidad/general`); con sesión cae directo.
- Con `COMUNIDAD_ABIERTA` apagado, toda la comunidad responde «no encontrado» salvo al admin, y el panel del alumno no muestra el enlace.
- El sitemap ya no lista `/comunidad`. No existe ninguna página pública de reglas.

**Menú y navegación**
- Abrir un canal de un grupo y luego uno de otro: **ninguno de los dos se pliega**. Cerrar uno a mano se respeta aunque tenga el canal activo.
- Los espacios propios arrancan abiertos; rutas y cohortes finalizadas, plegadas; "Rutas" y "Cohortes" tienen su encabezado.
- Cohorte ajena: candado y sin contenido. Cohorte archivada: ausente para todos menos el admin.

**Chat**
- Mensajes agrupados por autor y por día, con avatar; las acciones aparecen al pasar el mouse (y siempre, en pantalla táctil).
- Responder cita el mensaje y **avisa al autor**; fijar muestra el mensaje arriba; eliminar deja "Mensaje eliminado por moderación".
- Borrar, vaciar y bloquear piden confirmación en **dos pasos**.
- Un usuario gratis en una ruta ve el aviso "Sumate a esta ruta para participar" y no ve el campo de escritura.

**Avisos**
- La campanita muestra el contador y la lista; tocar un aviso lleva al canal y lo marca leído; "Marcar todas como leídas" funciona sin cerrar la lista.
- Llega un mensaje a un canal que no se mira: aparece **un** aviso (se agrupan: "2 mensajes nuevos en #general"), con ✕, y **desaparece al abrir el canal**.
- Máximo 3 avisos de canal a la vez; el contador del menú no se pierde.
- **Ningún mail** sale en ningún caso.

**Moderación**
- Enlace de una cuenta gratis → "En revisión" para el autor, "Retenido: …" para Juan, y una entrada en Hoy. Liberar / Eliminar y silenciar / Bloquear.
- 5 mensajes seguidos pausan la cuenta; el campo de escritura muestra el motivo.
- Un silencio con plazo cumplido aparece en Hoy; Levantar y Mantener funcionan; mientras tanto la persona sigue silenciada.
- Una cuenta de cohorte que manda un enlace **no** se retiene.
- La categoría de cada persona se ve **solo para Juan** (en el chat, reportes y lista de usuarios), con filtro por categoría.

**"Ver como"**
- Solo aparece con sesión de admin, **en cualquier ancho de pantalla** (en el prototipo falló en celular porque una regla de `display` pisaba el atributo `hidden`).
- Con un perfil simulado desaparece todo lo de administración, y el cartel "Estás viendo como…" tiene un botón para volver.
- No cambia la sesión real ni permite ejecutar acciones a nombre de otra persona.

**Espacio Libro**
- Quien compró el libro por Tiendup y entra con ese mail ve y escribe en el espacio Libro; los demás lo ven con candado y sin contenido.
- Cargar un mail en Contactos con «compró el libro» da acceso cuando esa persona tenga una cuenta con ese mail.
- No cambia nada en `/admin`, ni en el panel de usuario, ni en los roles (no hay migración).

**Panel de administración (dentro de la comunidad)**
- Un usuario que no es admin pide `/comunidad/admin/hoy` o `/comunidad/admin/panel` y recibe "no encontrado"; `/admin` no muestra nada de la comunidad.
- Crear una ruta o cohorte con el formulario que aparece al pedirlo; la ruta toma el primer ícono libre del catálogo; el selector de ícono funciona.
- Ordenar con flechas (primer elemento "Subir" apagado, último "Bajar" apagado); una ruta oculta no deja una flecha muerta.
- Cohorte: Finalizar → Archivar (con confirmación) → Restaurar. "Visible" oculta una ruta del menú de todos.
- Respuestas rápidas: **Guardar** apagado hasta que haya cambios, "Sin guardar" mientras tanto, Enter guarda, Escape vuelve, vacía o repetida no se guarda.
- Las pestañas Moderación y Antispam muestran el número de pendientes.

**Celular (390 px)**
- Sin desborde horizontal en ninguna pantalla. Barra inferior (Inicio, Tareas o Juegos, Avisos, Espacios) y menú tipo cajón.
- Las acciones de cada mensaje siempre visibles; la ventana de avisos entra en pantalla.

## 3. Cómo se verificó el prototipo (para repetirlo)

Todo con un navegador automatizado: cargar `docs/comunidad/prototipo/index.html`, cambiar "Sesión (demo)" y "Ver como", y comprobar por
texto y atributos (no por capturas): menú, contadores, avisos, candados, botones deshabilitados, y que `console` y las peticiones de red no
den errores. Los íconos se cargan de `public/imagenes/iconos-rutas/` por ruta relativa.

**Errores que aparecieron y quedaron corregidos** (no repetirlos en la web):
1. Un `display` en CSS pisa el atributo `hidden` → un control de admin se veía para todos en celular. Regla global `[hidden]{display:none !important}`.
2. Un ayudante de DOM aplanaba listas solo un nivel y mostraba `[object HTMLDivElement]`.
3. Un menú que plegaba lo abierto al cambiar de canal (un grupo solo se mantenía abierto mientras tenía el canal activo).
4. Una ventana que se cerraba al tocar dentro de ella porque el contenido se redibujaba (usar el camino original del evento).
5. Un cambio de cuenta contaba como "ya visto" porque el canal quedaba abierto: el estado de "visto" **debe ser por persona**.
