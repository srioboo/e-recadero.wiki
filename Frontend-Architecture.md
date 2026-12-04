# Frontend Architecture (`front`)

## Estructura de páginas

```
front/src/
├── pages/
│   ├── index.astro              # home estático (placeholder, no consume el backend)
│   ├── catalog/
│   │   ├── index.astro          # listado/búsqueda de productos
│   │   └── [slug].astro         # página de categoría (por slug)
│   ├── product/[id].astro       # ficha de producto
│   ├── landing/[slug].astro     # landing page servida por el page builder (Templates)
│   └── 404.astro
├── components/
│   ├── catalog/                 # SearchBar, CategorySidebar, ProductGrid, ProductCard, ProductDetailsPanel
│   ├── templates/                # TemplateRenderer, TemplateSeoHead, un *Block.astro por tipo de bloque
│   └── shared/                   # PriceDisplay, RatingStars
├── layouts/MainLayout.astro
├── lib/api.ts                    # único cliente de API de front
└── types/{catalog,templates}.ts
```

`catalog/[slug].astro` y `product/[id].astro` **no usan `MainLayout`** — construyen su propio `<html>`/`<head>` a mano, porque necesitan decidir entre renderizar una plantilla del page builder (`TemplateRenderer` + `TemplateSeoHead`) o el layout "catálogo por defecto" (header + sidebar + grid) según exista o no una plantilla publicada mapeada a esa entidad. `MainLayout.astro`/`Navigation.astro` existen pero solo los usa `index.astro`, con enlaces de ejemplo (`/about`, `/#features`) que no corresponden a páginas reales.

Todas las páginas de catálogo/producto tienen `export const prerender = false` — se renderizan en el servidor en cada request (SSR vía el adaptor `@astrojs/node`), no en build time, porque dependen de datos en vivo del backend.

## Cómo decide una página qué renderizar: plantilla vs. layout por defecto

Por convención (`spec.md` de `003-templates-frontend-admin`), **el slug de una plantilla es el mismo que el slug/ID de la entidad que representa**: una categoría con slug `ofertas` puede tener mapeada una plantilla con ese mismo slug. En `catalog/[slug].astro` y `product/[id].astro`:

1. Se intenta `fetchTemplateBySlug(slug)` contra `GET /templates/{slug}` (público). Si existe y está publicada, se renderiza con `TemplateRenderer` y el `<head>` sale de `TemplateSeoHead` con el `meta` de la plantilla.
2. Si no hay plantilla (`404` → `null`), se usa el layout por defecto de catálogo. El `<head>` en ese caso sale de la metadata SEO de Catalog (`fetchCategorySeoMeta`/`fetchProductSeoMeta`, ver más abajo) si existe, y si tampoco hay eso, de un `<title>`/`<meta>` construido a mano con el nombre/descripción de la entidad.

Una plantilla mapeada siempre gana sobre la metadata SEO de Catalog — son dos fuentes de verdad independientes para el `<head>`, nunca se mezclan en la misma página.

## Metadatos SEO de Catalog (`specs/004-admin-store-management`, US5)

`fetchProductSeoMeta`/`fetchCategorySeoMeta` llaman a `GET /products/{id}/seo-meta` y `GET /categories/{id}/seo-meta` (públicos, sin auth — igual que el resto de lecturas de Catalog). La respuesta siempre trae un valor usable: si el producto/categoría no tiene metadata propia, el backend devuelve valores calculados por defecto (`isDefault: true`) en vez de `null`s — ver [[Backend Architecture]]. `toTemplateMeta()` en `src/lib/api.ts` adapta esa forma a `TemplateMeta` para poder reusar `<TemplateSeoHead>` sin un segundo componente de `<head>`.

Esta ruta de SEO funciona correctamente hoy end-to-end, a diferencia de la ruta de catálogo/producto "normal" descrita abajo — porque usa su propio tipo (`CatalogSeoMeta`, camelCase, escrito contra el backend real) en vez de los tipos rotos de `types/catalog.ts`.

## Dos gotchas de forma de datos que hay que conocer antes de tocar `src/lib/api.ts`

Ambos se descubrieron verificando `specs/004-admin-store-management` en vivo (ver `research.md` Decisión 10 de ese spec) y afectan a **todo** lo que `front` renderiza de Catalog, no solo a esa feature.

### 1. Paginación — ya corregido

`fetchCategories`/`fetchProducts` originalmente parseaban una envoltura `{data, pagination}` que nunca existió en el backend real. El backend de Catalog devuelve el `PageImpl` legado de Spring (`content`/`totalElements`/`size`/`number` en el nivel superior) y solo acepta `page`/`size` como parámetros de query (no `limit`/`offset`). Antes de la corrección, **cualquier listado de categorías o productos en `front` devolvía siempre un array vacío** contra el backend real, sin lanzar ningún error — un bug silencioso, no un crash. Ya está arreglado en ambas funciones; si ves un listado vacío con el backend respondiendo datos, antes de sospechar de esto, confirma con `curl` que el backend realmente tiene contenido.

### 2. Nombres de campo en `types/catalog.ts` — conocido, SIN arreglar

`Category`/`Product`/`ProductVariant` en `front/src/types/catalog.ts` están escritos enteramente en **snake_case** (`image_url`, `category_id`, `variant_attributes`, `available_quantity`, `base_price`, `long_description`...), pero el backend real de Catalog es **camelCase en todo** (`imageUrl`, `categoryId`, `basePrice`...; ver [[Backend Architecture]] y [[Backend API Reference]]). Como resultado, casi cualquier acceso a un campo en los componentes de catálogo (`ProductCard`, `ProductGrid`, `ProductDetailsPanel`, `CategorySidebar`, `catalog/[slug].astro`, `product/[id].astro`) lee hoy `undefined` contra el backend real — por ejemplo, `product.category_id`, `product.images[0].url`, `category.image_url` en el código fuente actual de `product/[id].astro`/`catalog/[slug].astro`.

Esto es un defecto grande y preexistente que pertenece a `specs/001-migrate-svelte-astro`, no a `004-admin-store-management` — arreglarlo implica retipar `types/catalog.ts` completo y tocar cada componente consumidor, no una función. Se dejó documentado pero sin corregir porque no bloqueaba la feature 004 (cuya propia integración SEO usa su tipo `CatalogSeoMeta` aparte, correctamente tipado, y por eso sí funciona en vivo). **Si vas a trabajar en páginas de catálogo/producto de `front`, cuenta con que la mayoría de los campos de producto/categoría que no sean el nombre están probablemente rotos hasta que esto se corrija.**

## Sin paquete compartido con `admin`

`front` y `admin` son proyectos Astro independientes (`package.json`/`astro.config.mjs` propios) sin ningún paquete común. Cada uno tiene su propio `src/lib/api.ts` y sus propios tipos — lo que explica, entre otras cosas, por qué el bug de paginación de la sección anterior se duplicó: se escribió, se encontró y se corrigió una vez en `admin` (para Catalog) y de forma independiente otra vez en `front`, en vez de arreglarse en un solo lugar.

## Siguiente lectura

- [[Backend API Reference]] para la forma real de cada endpoint de Catalog que `front` consume.
- [[Admin Architecture]] para el mismo tipo de gotchas, pero del lado de `admin` (que tiene su propia versión, ya corregida, de los mismos problemas).
