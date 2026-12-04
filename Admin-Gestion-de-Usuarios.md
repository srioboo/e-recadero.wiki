# Cómo gestionar usuarios y roles

Guía para personal con rol `ADMIN`. Requiere JWT de administrador incluso para listar.

## Listado

**Users** en el menú lateral (`/users`). El único filtro disponible es por **estado** (`ACTIVE`, `INACTIVE`, `SUSPENDED`, `DELETED`) — la pantalla trae una nota explícita: *"No search by name/email yet — the backend only supports filtering by status."* No busques por nombre o email desde aquí, no está soportado.

La tabla muestra email, username, estado, roles asignados, fecha de alta y último login.

## Detalle de un usuario

**View →** abre `/users/{id}`, con secciones:

- Cabecera con email, estado, y si el email está verificado.
- **Roles** — lista de roles actuales, cada uno con un botón **Revoke**.
- **Account status** — cambiar el estado de la cuenta.
- **Profile** — nombre, teléfono, idioma y moneda preferidos (si el usuario tiene perfil — ver nota abajo).
- **Addresses** — direcciones guardadas, si tiene alguna.

## Conceder un rol

Si el usuario no tiene todavía uno de los cinco roles (`CUSTOMER`, `VENDOR`, `SUPPORT`, `ANALYST`, `ADMIN`), aparece en el desplegable **Grant role**. Selecciona el rol y pulsa **Grant**.

## Revocar un rol — con protección contra dejar la tienda sin administradores

Cada rol asignado tiene un botón **Revoke**, que pide confirmación (*"Revoke {rol} role from this user?"*).

**Protección importante**: si intentas revocar el rol `ADMIN` del **último** usuario que lo tiene en todo el sistema, el backend rechaza la operación con un error 409 ("LAST_ADMIN") y la UI lo muestra como fallo de la acción. Esta guarda vive en el backend, no solo en la pantalla — un intento directo a la API tendría el mismo resultado. **La UI no deshabilita preventivamente el botón** cuando parece ser el único admin (sería una suposición del cliente, no un hecho verificado); simplemente intenta la acción y muestra el error del backend si corresponde. Si ves ese error, significa que efectivamente es el último `ADMIN` — no lo interpretes como un fallo genérico.

## Cambiar el estado de la cuenta

Sección **Account status**: desplegable con los estados distintos al actual, campo de **Reason** opcional, botón **Update status**. No hay una máquina de transiciones restringida aquí (a diferencia de Orders) — cualquier estado es alcanzable desde cualquier otro.

## Limitaciones conocidas

- **No se puede buscar por nombre o email**, solo filtrar por estado.
- El perfil (`Profile`) puede aparecer vacío/ausente para algunos usuarios — hay un bug conocido en el backend (módulo `users`, columna `notification_preferences` mal mapeada como texto cuando la columna real es `jsonb`) que hace que la creación automática del perfil falle en ciertos casos, dejando usuarios sin fila de perfil. La UI lo maneja sin romperse (sección oculta en vez de un error), pero no lo "arregla".
- Mientras ese mismo bug no se corrija, `POST /auth/register` y `POST /auth/login` devuelven `500` en el backend para cualquier usuario — en la práctica, hoy no hay forma de iniciar sesión como administrador a través del flujo normal para probar estas pantallas con datos reales; ver [[Admin Getting Started]] para cómo obtener un token de prueba sin pasar por login.

## Siguiente paso

[[Admin Gestion de Pedidos]] y [[Admin Gestion de Promociones]] usan el mismo patrón de "backend es la fuente de verdad de las reglas, la UI solo las refleja" que la guarda del último ADMIN descrita arriba.
