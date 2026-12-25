# Delivery Pro — versión BLINDADA

## Qué cambió en esta versión
- **La app ya no sube nada al servidor sin haber leído antes lo que hay allá.** Si no hay conexión, guarda en el teléfono y reintenta sola cada 20 segundos, al volver internet y al abrir la app.
- **Aviso naranja visible** abajo mientras haya cambios guardados solo en el teléfono, con botón **Reintentar**.
- **Al juntar la copia del teléfono con la del servidor no se pierde ningún mes con datos**, ni el kilometraje, ni cuentas, depósitos o gastos.
- **Rescate automático** de copias guardadas en el teléfono por versiones anteriores de la app.
- **Respaldo local** de la última copia buena del servidor.
- El SQL `supabase/seguridad-delivery-pro.sql` ahora incluye el **guardado blindado** y el **historial automático**. Si alguna vez lo volvés a correr, no se pierde la protección.
- **No borres la tabla vieja `datos_usuario`**: queda como respaldo de emergencia.

Para subir: en GitHub **Add file → Upload files**, arrastrá `index.html` y `sw-delivery.js` (y la carpeta `supabase`) → **Commit changes**.
El blindaje del servidor ya está instalado en Supabase; no hace falta correr SQL.

---

# Delivery Pro — guía para subir esta versión

## Novedades de esta versión: CUENTAS
- **Cuentas** (antes "Fijos") ahora está en la barra de abajo, con un globito rojo cuando hay algo atrasado o que vence hoy.
- Al tocar **Pagar**, elegís el monto, la **fecha y hora exacta** y una nota. Te sale un comprobante.
- **Historial de pagos**: pestaña *Historial* (todas las cuentas o una sola) y dentro de cada cuenta.
- **Cuotas**: cuántas pagaste, cuántas faltan, cuánto pagaste y cuánto te falta, y la fecha estimada de la última.
- **Atrasos**: aviso rojo con los días de atraso y los meses sin pagar. Ya no se "resetea" al cambiar de mes, así que un mes sin pagar no desaparece.
- **Anular pago** si te equivocaste; **Deshacer** después de eliminar cualquier cosa.
- **PDF del mes**: estado de cada cuenta + lista de pagos con fecha y hora exactas.
- Todo es **opcional**: si no cargás cuentas, no aparece nada.
- Tus gastos fijos actuales se convierten solos, sin perder nada.

**SQL:** esta versión NO necesita SQL nuevo. Las cuentas se guardan dentro de tus datos de siempre.
El único SQL es `supabase/seguridad-delivery-pro.sql` (el mismo de antes). Si ya lo corriste, no hace falta correrlo de nuevo.

La app funciona **antes y después** de correr el SQL: el orden de los pasos no la rompe.

---

## PASO 1 — Subir a GitHub

### Opción A: desde la página de GitHub (sin instalar nada)
1. Abrí tu repositorio en github.com.
2. Borrá el ícono viejo: entrá a `icon-delivery.png` → ícono de papelera → **Commit changes**.
3. Volvé al inicio del repo → **Add file → Upload files**.
4. Descomprimí el zip en tu PC y **arrastrá TODO el contenido** (incluidas las carpetas `.github` y `supabase`).
   - En Windows, si no ves `.github`: Explorador → **Vista → Mostrar → Elementos ocultos**.
5. Abajo tocá **Commit changes**.
6. Revisá que exista el archivo `.github/workflows/keepalive-supabase.yml` en el repo.
   Si no se subió, creálo a mano: **Add file → Create new file**, nombre
   `.github/workflows/keepalive-supabase.yml`, pegá el contenido del archivo y **Commit changes**.

### Opción B: con git (terminal, dentro de la carpeta del repo con el zip ya descomprimido ahí)
```bash
git rm --ignore-unmatch icon-delivery.png && git add -A && git commit -m "Seguridad + robot keep-alive + mejoras" && git push
```

---

## PASO 2 — Activar el robot anti-sueño
1. En el repo: pestaña **Actions**. Si pide habilitarlas: **I understand my workflows, go ahead and enable them**.
2. Elegí **Keep-alive Supabase** → **Run workflow** → **Run workflow**.
3. Esperá a que termine y verificá que la ejecución quede en verde ✅. El robot consulta Supabase sin descargar registros ni modificar pedidos.

Desde ahí corre automáticamente todos los días a las 09:00 UTC (06:00 en Paraguay). Si falla, GitHub muestra el error en Actions; revisá esa ejecución antes de asumir que Supabase está protegido.

---

## PASO 3 — Activar la seguridad en Supabase
1. supabase.com/dashboard → proyecto de Delivery Pro → **SQL Editor** → **New query**.
2. Pegá TODO el contenido de `supabase/seguridad-delivery-pro.sql` → **Run**.
3. Al final tiene que mostrar `usuarios_migrados` y `datos_migrados` con números mayores a 0.

No toca las tablas `usuarios` / `datos_usuario`: tus otras apps siguen igual.
Se puede correr más de una vez sin problema.

Después de esto, la app pide ingresar una vez más (mismo usuario y contraseña) y ya queda en modo seguro.

---

## PASO 4 — Cambiar tu contraseña
En la app tocá tu nombre (arriba a la derecha) → **Cambiar contraseña**.
Usá una NUEVA que no uses en tus otras apps (la vieja sigue visible en la tabla `usuarios`).

---

## PASO 5 — Limpieza final (unos días después, cuando todo ande bien)
En el SQL Editor corré:
```sql
delete from public.datos_usuario where username like 'delivery\_%';
```

---

## Si algo falla
| Problema | Solución |
|---|---|
| El robot sale en rojo ❌ | El proyecto quedó pausado: supabase.com/dashboard → **Restore project**, y volvé a correr el robot. |
| No aparece la pestaña Actions o el robot | Falta la carpeta `.github` (ver Paso 1, punto 6). |
| La app sigue mostrando la versión vieja | Cerrala del todo y abrila de nuevo (o recargá 2 veces en el navegador). |
| "Demasiados intentos fallidos" | Esperá 15 minutos. |

---

# Nueva sección AUTO — control de varios vehículos

La versión agrega **Más → Auto**. El módulo permite:
- Registrar uno o varios vehículos, activar, archivar y reactivar sin borrar sus historiales.
- Registrar mantenimientos y reparaciones por fecha y kilometraje, con piezas, referencia, cantidad, costos, mano de obra, taller, garantía, comprobante/referencia y notas.
- Definir el próximo control por kilometraje o por fecha; los avisos se calculan con el kilometraje actual del vehículo.
- Buscar y filtrar el historial por texto, categoría y período.
- Descargar un informe del vehículo o del período. En el diálogo de impresión del teléfono, elegir **Guardar como PDF**.
- Mantener los registros de Auto separados de Moto, Delivery y gastos personales.

Los gastos de Auto no se suman a los gastos de Moto ni alteran el neto de Delivery.

**Datos y sincronización:** Auto se guarda en el bloque `autos` del mismo objeto privado de Delivery Pro. El guardado del servidor combina vehículos y mantenimientos por ID, conserva el historial al guardar desde versiones anteriores y utiliza bajas lógicas para que un mantenimiento eliminado no reaparezca desde una copia antigua.

**Publicación:** subir juntos `index.html`, `auto-module.js`, `auto-module.css` y `sw-delivery.js`. La migración `supabase/preservar-autos-en-guardado.sql` ya está aplicada en el proyecto conectado. El SQL completo de instalación también incluye esta protección.

