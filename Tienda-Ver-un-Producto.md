# Cómo ver el detalle de un producto

Guía para un visitante de la tienda (`front`). Acceso público, sin cuenta.

## Abrir la ficha de producto

Desde cualquier cuadrícula de productos (catálogo, categoría, "Related Products"), haz clic en un producto para ir a `/product/{id}`. Verás:

- Imagen principal y, si el producto tiene varias, miniaturas debajo para cambiarla.
- Nombre, SKU, valoración (actualmente **datos de ejemplo fijos**, no reseñas reales de clientes).
- Descripción.
- Precio y estado de disponibilidad: **In Stock**, **Low Stock – N left**, o **Out of Stock**, según el inventario de la variante principal.
- Si el producto tiene variantes con atributos (p. ej. color, talla), un selector **Options** por atributo.
- Selector de **Quantity** (+/−), salvo si está agotado.
- Botones **Add to Cart** y **Add to Wishlist**.
- Sección **Available Variants** con el precio de cada variante.
- "Related Products": hasta 4 productos de la misma categoría.

## Limitación importante: el carrito no funciona todavía

**El botón "Add to Cart" no hace nada** — no está conectado a ninguna llamada al backend. El backend sí tiene un módulo de carrito completo y funcional (`POST /cart/items`, etc. — ver [[Backend API Reference]]), pero `front` todavía no lo consume desde esta pantalla. Lo mismo aplica a "Add to Wishlist": es un botón visual sin funcionalidad. No hay checkout en `front` en absoluto a día de hoy.

Si necesitas comprar o probar el flujo de compra completo, por ahora solo es posible llamando directamente a la API del backend (`/cart`, `/orders`), no a través de esta interfaz.

## Otras limitaciones conocidas

- La valoración/reseñas que ves ("4.5 estrellas", número de reseñas) son datos de muestra fijos en el código, no provienen de ningún backend de reseñas — ese módulo no existe.
- Si el producto no aparece o la página muestra "Product not found or could not be loaded" con un ID que sabes que existe, puede deberse a un bug conocido de nombres de campo entre el tipo de `front` y la forma real del backend (ver [[Frontend Architecture]]) — no es necesariamente un problema de datos.

## Siguiente paso

[[Tienda Buscar en el Catalogo]] para volver a la búsqueda/filtrado.
