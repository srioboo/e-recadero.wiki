# Cómo gestionar promociones y cupones

Guía para personal con rol `ADMIN`. Igual que Orders, todas las pantallas de Promotions requieren JWT de administrador incluso para leer.

## Listado

**Promotions** en el menú lateral (`/promotions`). Filtro por **estado**. La columna de uso muestra el contador actual frente al límite (`current_usage` / `usage_limit`) en vez de un estado derivado "agotado" — el backend no tiene un estado `EXHAUSTED` separado, así que una promoción que llegó a su límite de uso sigue apareciendo como `ACTIVE` hasta que la archives o expire por fecha.

## Crear una promoción

**+ New** (`/promotions/new`). Campos: **Name**, **Type** (desplegable: `PERCENTAGE_DISCOUNT`, `FIXED_DISCOUNT`, `FREE_SHIPPING`, `BOGO` — con la nota *"Type cannot be changed after creation"*), **Discount value**, **Max discount amount**, **Minimum order amount**, **Start date**/**End date**, **Usage limit** (total, opcional), **Priority**.

Pulsa **Create promotion**.

## Editar y cambiar estado

En la edición de una promoción existente, los mismos campos (salvo Type, fijo) más tres botones de acción: **Activate**, **Pause**, **Archive**. **Archive** pide confirmación (*"Archive this promotion? It will stop applying immediately."*) — a diferencia de Catalog, aquí sí parece un archivado con efecto inmediato real, no uno diferido.

## Reglas de alcance

Sección **Rules (scope)**: si una promoción no tiene ninguna regla, se aplica a toda la tienda (nota explícita: *"No rules = applies store-wide."*). Para limitar su alcance, usa el formulario **Add rule**:

- **Rule type**: `PRODUCT_INCLUDE`, `CATEGORY_INCLUDE`, `USER_SEGMENT`, `NEW_CUSTOMER_ONLY`.
- **Condition**: JSON libre, por ejemplo `{"category_ids":[1,2]}` para `CATEGORY_INCLUDE`.

Cada regla añadida aparece en la lista con un botón **Remove**.

## Cupones

Sección **Coupons**, dentro de la misma página de detalle de la promoción (no es una pantalla separada):

- Tabla con código, uso actual/límite, si está activo, fecha de expiración, y un botón **Activate**/**Deactivate** por fila.
- Formulario **Generate coupons**: **Count** (cuántos generar de una vez), **Code prefix** (opcional), **Usage limit per coupon** (opcional), **Expiry date** (opcional). Pulsa **Generate**.

**No existe un formulario para crear un único cupón manualmente** — los cupones solo se generan en lote a través de "Generate coupons", aunque pidas `Count: 1`. Tampoco hay botón para borrar un cupón, solo para activarlo/desactivarlo.

## Limitaciones conocidas

- No hay vista de historial de uso por cupón/promoción conectada en esta pantalla (el backend expone `GET /promotions/{id}/usage`, pero `admin` no lo usa todavía en la UI — solo lo tiene disponible en el cliente de API para una futura pantalla).
- Si ves "Could not load" en vez de un listado vacío real al entrar en `/promotions` sin que falte ningún dato: comprueba que tienes un JWT de administrador cargado — este endpoint devuelve `401` sin uno, y el mensaje de error se parece a una lista vacía a simple vista.

## Siguiente paso

[[Admin Gestion de Pedidos]] para ver cómo se refleja un cupón aplicado en un pedido concreto.
