# Cómo gestionar el catálogo (categorías y productos)

Guía para personal con rol `ADMIN` en el panel `admin` (`http://localhost:3000` en local). Requiere un JWT de administrador (ver [[Admin Getting Started]] — no hay login en la UI todavía).

## Categorías

### Ver y crear

Entra en **Categories** en el menú lateral (`/catalog/categories`). Verás un listado paginado simple, sin filtros (el backend no soporta filtrar categorías, solo paginar).

Pulsa **+ New** (o navega a `/catalog/categories/new`) para crear una. El formulario pide: **Name**, **Slug**, **Description**, **Image URL**, **Parent category** (desplegable, "— None (top level) —" para una categoría raíz), **Sort order**, y la casilla **Active**. Pulsa **Create category**.

### Editar

Desde el listado, entra en una categoría para abrir su formulario de edición (mismos campos). El botón cambia a **Save changes**.

### Borrar — en realidad es un archivado

El botón **Delete** pide confirmación con el texto *"Delete this category? Its products will be archived."* — es importante leerlo: **no es un borrado real, es un archivado en cascada**. La categoría y sus productos dejan de estar disponibles, pero no se eliminan de la base de datos. No existe una opción para "bloquear" el borrado si tiene productos o subcategorías; simplemente se archiva todo.

## Productos

### Ver y crear

**Products** en el menú lateral (`/catalog/products`). El listado sí admite filtro por **texto** y por **categoría** (los únicos dos filtros que soporta el backend — no hay filtro por estado de stock).

**+ New** abre el formulario con: **SKU**, **Name**, **Category** (desplegable), **Short description**, **Description**, **Base price**, **Cost price**, casilla **Featured**. Pulsa **Create product** — el producto se crea en estado `DRAFT`.

### Editar y cambiar estado

En la edición de un producto, además de los campos anteriores aparece **Status**, con una nota explícita: *"Only DRAFT→PUBLISHED and PUBLISHED→ARCHIVED transitions are allowed."* No puedes pasar un producto de vuelta a `DRAFT` desde `PUBLISHED`, ni de `ARCHIVED` a ningún otro estado.

El botón **Archive product** (con confirmación *"Archive this product? It will no longer be sellable."*) es un atajo para pasar directamente a `ARCHIVED`.

### Variantes y stock

En la sección **Variants** del formulario de producto:

- Verás una tabla con SKU, atributos, precio y stock de cada variante existente, y un botón **Adjust stock** por fila.
- **Adjust stock** pide por dos cuadros de diálogo del navegador: la cantidad a ajustar (puede ser negativa, p. ej. `-5`) y el motivo del ajuste.
- El formulario **Add variant** permite crear una variante nueva (SKU opcional — se autogenera si se deja en blanco —, atributos en texto libre tipo `color:black;storage:64gb`, precio, peso).

**Limitación importante, visible en la propia pantalla**: *"Variant editing isn't available yet (the backend only supports creating variants)"*. No hay forma de editar ni borrar una variante ya creada desde `admin` — ni el formulario lo permite ni el backend tiene el endpoint conectado (el servicio existe, pero nadie lo expone todavía en el controlador). Si creaste una variante con datos incorrectos, hoy no hay forma de corregirla desde la UI.

**No hay gestión de imágenes de producto** en absoluto — ni para el producto ni para sus variantes. El backend de Catalog no tiene esa capacidad hoy.

## Mensajes de error genéricos

Si una operación de Catalog falla (slug duplicado, categoría padre inexistente, transición de estado inválida...), verás un mensaje de error plano como *"Failed to save. Please try again."*, sin detalle de qué fue exactamente lo que falló. Esto es una limitación conocida del backend (no traduce esos casos a códigos de error específicos) — no es que la UI esté ocultando información; simplemente no la tiene. Si una operación falla sin motivo aparente, revisa manualmente los datos introducidos (slugs y SKUs duplicados son la causa más común).

## Siguiente paso

[[Admin SEO]] para editar los metadatos SEO de un producto o categoría concretos, enlazado desde su propia pantalla de edición.
