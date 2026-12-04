# Cómo usar el editor de plantillas (page builder)

Guía para personal con rol `ADMIN`. Esta es la funcionalidad más antigua del panel (`specs/003-templates-frontend-admin`), anterior a Catalog/Orders/Promotions/Users — es la única pantalla de `admin` con una isla React (el editor de bloques), el resto del panel usa el patrón `.astro` + script más simple (ver [[Admin Architecture]]).

## Qué es una plantilla

Una página construida por bloques (hero, grid de productos, texto enriquecido, banner de imagen, testimonios, CTA, cabecera, lista de categorías) que se puede publicar y asociar a una categoría, un producto, o servir como landing page independiente. `front` la renderiza en vez de su layout por defecto cuando encuentra una plantilla publicada mapeada a la entidad que está a punto de mostrar — ver [[Frontend Architecture]].

## Crear una plantilla

**Templates** en el menú lateral → **+ New template** (`/templates/new`). Campos: **Name**, **Type** (Landing Page, Category Page, Product Page, Custom), **Slug**.

**Importante para plantillas de categoría/producto**: el propio formulario lo recuerda con una nota — el slug debe coincidir *exactamente* con el slug de esa categoría o el ID de ese producto, porque `front` busca la plantilla por ese slug. Si el slug ya está en uso, verás el error *"Slug '...' is already in use. Choose a different slug."* sin poder guardar hasta cambiarlo.

Al crear, se te lleva directamente a la edición (`/templates/{id}/edit`).

## Editar: bloques, preview, SEO y mapeo

La pantalla de edición tiene cuatro secciones:

1. **Content blocks** — el editor de bloques (isla React: `BlockEditor`). Añade, reordena y edita el contenido de cada bloque según su tipo.
2. **Preview** — vista previa de cómo se renderizará la plantilla.
3. **SEO metadata** — título, descripción y demás metadatos `<head>` de esta plantilla (distinto del panel SEO de Catalog — ver más abajo).
4. **Entity mapping** — a qué categoría(s)/producto(s)/landing page está asociada esta plantilla.

### Publicar / despublicar

Arriba de todo verás el estado actual (`DRAFT`/`PUBLISHED`/`ARCHIVED`) y la versión (`v{n}`, más `(published v{n})` si hay una versión publicada distinta de la que estás editando).

- En `DRAFT`: botón **Publish**, con un campo opcional de **nota de cambio**.
- Si publicas una plantilla sin ningún bloque de contenido, se te pedirá confirmación explícita: *"This template has no content blocks — publish anyway?"* con un botón **Publish anyway** — no se bloquea, solo se avisa.
- Una vez publicada: botón **Unpublish**, que la revierte a `DRAFT` (*"Template unpublished. It reverted to draft."*).

### Historial de versiones

Enlace **Version history →** desde la edición (`/templates/{id}/versions`). Lista cada versión publicada con su fecha y nota de cambio (si la tiene), y un botón **Revert to this version** por cada una, con un campo para explicar por qué se revierte.

### Asociar una plantilla a una categoría/producto/landing page

En el panel **Entity mapping**: selecciona el tipo (**Category**, **Product**, **Landing page**), introduce el ID de la entidad, y pulsa **Assign**. Si esa entidad ya tenía otra plantilla asignada, se te pide confirmación explícita (*"...If it already uses a different template, that mapping will be replaced."*) antes de sobrescribir la asociación anterior.

Para quitar una asociación, botón **Remove** junto a la entrada correspondiente — con aviso de que la página volverá a su layout por defecto (*"...The page will fall back to its default layout."*).

## Relación con el SEO de Catalog

Si una categoría o producto tiene **ambas** cosas — una plantilla publicada mapeada y metadatos SEO propios editados en `/catalog/.../edit` (ver [[Admin SEO]]) — **la metadata de la plantilla gana**. El SEO de Catalog solo se usa cuando no hay ninguna plantilla mapeada a esa entidad.

## Siguiente paso

[[Admin SEO]] para la alternativa más simple cuando no necesitas una plantilla completa, solo ajustar título/descripción/OG de un producto o categoría concretos.
