# Cómo buscar en el catálogo

Guía para un visitante de la tienda (`front`, `http://localhost:3001` en local). No requiere cuenta ni login — navegar y buscar en el catálogo es público.

## Ver todo el catálogo

Entra en **Catálogo** (`/catalog`). Verás la cabecera "Product Catalog" con la lista completa de productos publicados, en una cuadrícula (1 columna en móvil, 2 en tablet, 3 en escritorio).

## Buscar por texto

En el cuadro de búsqueda ("Search products...") escribe un término y pulsa **Search**. Los resultados muestran la cabecera "Search results for '...'" con los productos que coinciden.

## Filtrar

Debajo del buscador hay un desplegable **Filter**. Al abrirlo:

- **Price Range** — precio mínimo y máximo (campos "Min"/"Max").
- **Sort By** — Newest, Price: Low to High, Price: High to Low, Name: A to Z, Most Popular.
- **In Stock Only** — casilla para excluir productos sin stock.

Pulsa **Apply Filters** para aplicar. Los filtros se combinan con la búsqueda por texto si ambos están activos.

## Navegar por categoría

La barra lateral **Categories** lista todas las categorías (enlace **All Products** para quitar el filtro de categoría). Al entrar en una categoría (`/catalog/{slug}`) ves solo sus productos, con la misma barra de búsqueda y la cuadrícula de resultados.

## Limitaciones conocidas

- No hay búsqueda facetada por atributos de variante (color, talla, etc.) — solo texto, precio, categoría y orden.
- Si una página de categoría muestra "No products in this category yet" o "Category not found" con datos que sabes que existen en el backend, no es necesariamente un problema de contenido: `front` ha tenido bugs de formato de paginación y de nombres de campo que pueden producir justo ese síntoma (ver [[Frontend Architecture]]). Si te encuentras con esto como desarrollador, no asumas que el catálogo está vacío sin comprobar primero contra el backend directamente.

## Siguiente paso

[[Tienda Ver un Producto]] para la ficha de producto una vez encontrado lo que buscabas.
