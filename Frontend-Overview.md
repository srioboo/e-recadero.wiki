# Frontend Overview (`front`)

`front` es la tienda pública de E-Recadero: el sitio que ve un visitante o cliente final. Es un proyecto **Astro** independiente, con su propio `package.json`/`astro.config.mjs` — no comparte código con `admin` (ver [[Frontend Architecture]] para el porqué y qué implica).

## Qué hace hoy

- Lista y busca productos del catálogo (`/catalog`), con filtro por categoría, rango de precio, orden y "solo en stock".
- Página de categoría (`/catalog/{slug}`) y página de producto (`/product/{id}`).
- Renderiza páginas construidas con el page builder de `admin` (landing pages, páginas de categoría/producto personalizadas) cuando existe una plantilla publicada mapeada a esa entidad — ver `TemplateRenderer`.
- Metadatos SEO (`<title>`, `og:*`, canonical, JSON-LD) en páginas de categoría y producto, vía la extensión SEO del módulo Catalog (`specs/004-admin-store-management`, US5).

## Qué no hace todavía

- **No hay carrito ni checkout.** El botón "Add to Cart" de `ProductDetailsPanel.astro` no está conectado a ninguna llamada de API — es un placeholder visual. El backend ya tiene un módulo `cart` completo (ver [[Backend API Reference]]), pero `front` todavía no lo consume.
- No hay páginas de cuenta de usuario (login, registro, historial de pedidos) en `front`.
- No hay búsqueda facetada más allá de los filtros simples ya mencionados.

## Stack tecnológico

| Pieza | Detalle |
|---|---|
| Framework | Astro 4, modo `output: 'hybrid'` + adapter `@astrojs/node` (`standalone`) |
| Islas interactivas | Ninguna hoy — `front` no tiene integración de React/Preact instalada (a diferencia de `admin`) |
| Estilos | Tailwind (clases utilitarias inline en los `.astro`) |
| Puerto dev | `3001` |
| Cliente de API | `src/lib/api.ts`, `fetch` nativo contra el backend |

## Siguiente lectura

- [[Frontend Getting Started]] para levantar `front` en local.
- [[Frontend Architecture]] para la estructura de páginas, cómo consume el backend y los gotchas de forma de respuesta que hay que conocer antes de tocar `src/lib/api.ts`.
- [[Tienda Buscar en el Catalogo]] y [[Tienda Ver un Producto]] en la sección Guías de Uso, para la perspectiva de un usuario final.
