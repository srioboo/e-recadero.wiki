# Admin Architecture (`admin`)

## Estructura por dominio

Cada dominio de negocio tiene su propia carpeta de páginas y componentes, siguiendo el precedente que dejó `specs/003-templates-frontend-admin` (Templates) y que `specs/004-admin-store-management` replicó para el resto:

```
admin/src/
├── pages/
│   ├── templates/{index,new}.astro, [templateId]/{edit,versions}.astro
│   ├── catalog/categories/{index,new}.astro, [categoryId]/edit.astro
│   ├── catalog/products/{index,new}.astro, [productId]/edit.astro
│   ├── orders/index.astro, [orderId]/index.astro
│   ├── promotions/{index,new}.astro, [promotionId]/index.astro
│   └── users/index.astro, [userId]/index.astro
├── components/
│   ├── templates/   # BlockEditor.tsx, BlockForm.tsx (islas React), TemplateList/Preview/VersionHistory.astro
│   ├── catalog/     # CategoryList/Form, ProductList/Form, SeoMetaPanel — todo .astro
│   ├── orders/      # OrderList, OrderDetail — todo .astro
│   ├── promotions/  # PromotionList/Form, CouponManager — todo .astro
│   └── users/       # UserList, RoleManager — todo .astro
├── layouts/MainLayout.astro   # sidebar con enlaces a Templates/Categories/Products/Orders/Promotions/Users
└── lib/{api.ts, types.ts, storage.ts, i18n.ts}
```

`MainLayout.astro` es el único layout — todas las páginas de gestión lo usan, a diferencia de `front` (que para catálogo/producto construye su propio `<head>`).

## `.astro` + `<script>` inline vs. isla React: cuándo se usa cada una

El único precedente de UI de gestión no trivial antes de esta feature era el editor de plantillas, y usa **islas React** (`BlockEditor.tsx`, `BlockForm.tsx` con `client:load`) porque el editor de bloques tiene estado complejo del lado cliente: arrastrar/reordenar bloques, edición de contenido estructurado por tipo de bloque, preview reactivo.

Para Catalog, Orders, Promotions y Users (`004-admin-store-management`), la decisión fue **downgradear a `.astro` plano + `<script>` inline**, no usar React, en cada uno de `CategoryForm`, `ProductForm`, `OrderDetail` (acciones de estado/envío), `PromotionForm`, `CouponManager`, `RoleManager`. Razón documentada en `research.md` de esa feature (Decisión 3) y en las notas de implementación de cada tarea: una vez adaptada la UI al backend real, la superficie interactiva de cada pantalla se redujo a formularios simples + un puñado de botones de acción (sin edición de imágenes, sin edición de variantes, sin drag-and-drop) — no había estado del lado cliente suficiente para justificar una isla. El patrón en cada componente es el mismo: el `.astro` renderiza el HTML con los datos ya cargados en el servidor (frontmatter `await`), y un `<script>` al final hace `document.querySelectorAll(...)` + `addEventListener('submit'/'click', ...)` llamando a las funciones de `lib/api.ts`, mostrando el resultado en un `<div role="status">` y, en varios casos, recargando la página (`window.location.reload()`) en vez de actualizar el DOM a mano.

**Regla práctica para código nuevo en `admin`**: si la pantalla es lista/detalle/formulario con acciones puntuales (guardar, cambiar estado, borrar), usa `.astro` + script inline. Si necesitas estado complejo que sobrevive varias interacciones sin recargar la página (reordenar, previsualizar en vivo, edición inline de una lista), considera una isla React — pero es la excepción, no la norma, en este código base.

## Tres formas de paginación distintas según el módulo

El dolor de cabeza más grande de `src/lib/api.ts`: cada módulo del backend pagina diferente, y el cliente de `admin` tiene que normalizar cada una a la misma forma interna (`PaginatedResponse<T>`) antes de que los componentes la usen.

| Módulo | Forma real del backend | Parámetros de query | Normalizador en `api.ts` |
|---|---|---|---|
| **Catalog** (categorías, productos) | `PageImpl` legado de Spring: `{content, totalElements, size, number, last, ...}` en el nivel superior | `page`, `size` (base 0) | `toPaginatedResponse()` |
| **Orders, Promotions, Users** | Envoltura propia (`shared.dto.PaginationResponse`): `{data, page, size, total_elements, total_pages, is_first, is_last, has_next, has_previous}` | `page`, `size` (base 0) | `toSharedPaginatedResponse()` |
| **Templates** | `{data, pagination: {total, limit, offset, has_more}}` (la forma "aspiracional" original de los contratos) | `limit`, `offset` | Ninguno — ya coincide con `PaginatedResponse<T>` |

Si añades un listado nuevo, **no asumas que la forma es la misma que el último módulo que tocaste** — comprueba primero cuál de las tres usa el controlador real (o el contrato en `specs/002-backend-ecommerce/contracts/`).

## Mapeo de errores: `error_code` → clase tipada

`templatesFetch()` (la función base que usan todos los `fetch`, pese al nombre heredado del primer módulo que la usó) centraliza el manejo de errores:

- `401`/`403` → `UnauthorizedError`.
- `404`/`4xx` con `body.error_code` reconocido → una clase de error tipada específica: `DuplicateSlugError`, `InvalidBlockContentError`, `InvalidStatusTransitionError`, `InvalidStructuredDataError`, o la genérica `ResourceConflictError` (reusada para `CANNOT_CANCEL`, `REFUND_WINDOW_CLOSED`, `INVALID_PROMOTION_STATE`, y `LAST_ADMIN`).
- Cualquier otro error → `Error` genérico con `body.message` o un texto de fallback.

Este mapeo **solo funciona bien para los módulos cuyo `GlobalExceptionHandler` realmente distingue el caso** (Orders, Promotions, Users: `ResourceConflictException` → `409` + `error_code` + `details`, un patrón limpio). **Catalog es la excepción**: su `GlobalExceptionHandler` no traduce `IllegalArgumentException`/`IllegalStateException`/`EntityNotFoundException` a códigos específicos, así que un slug duplicado, una transición de estado de producto inválida o un padre de categoría inexistente devuelven un `500` genérico sin `error_code` — en la UI de Catalog esos casos se ven como un mensaje de error plano ("Failed to save. Please try again."), no un mensaje específico. Si trabajas en Catalog, no esperes poder mostrar un error más específico sin tocar primero el backend.

## Autenticación

No hay pantalla de login en `admin` (ver [[Admin Getting Started]] para cómo probar en local sin ella). El token se lee de `localStorage` vía `src/lib/storage.ts`; si no hay token, las llamadas a endpoints protegidos simplemente devuelven `401` → `UnauthorizedError`, que cada componente atrapa y muestra como un mensaje de carga fallida.

## Siguiente lectura

- [[Admin Overview]] para qué pantallas existen por módulo.
- [[Backend API Reference]] y [[Backend Security]] para la forma real y las reglas de auth de cada endpoint que este cliente consume.
- [[Frontend Architecture]] para los mismos gotchas de forma de datos, pero del lado de `front` (que tiene su propia versión, algunas corregidas, algunas no).
- Sección **Guías de Uso → Administración** para el paso a paso de cada pantalla desde la perspectiva de quien la usa.
