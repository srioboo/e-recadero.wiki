# Cómo editar el SEO de un producto o categoría

Guía para personal con rol `ADMIN`. Funcionalidad añadida en `specs/004-admin-store-management` (US5), sobre el módulo Catalog existente.

## Dónde se edita

El panel **SEO metadata** aparece dentro de la propia pantalla de edición de un producto (`/catalog/products/{id}/edit`) o de una categoría (`/catalog/categories/{id}/edit`) — no es una pantalla independiente. Para editar el SEO de un producto o categoría, primero entra a editarlo normalmente (ver [[Admin Gestion de Catalogo]]) y baja hasta esa sección.

## Campos

- **Meta title**
- **Meta description**
- **OG title**
- **OG description**
- **OG image URL**
- **Canonical URL**
- **Robots directive**
- **Structured data (JSON-LD)** — un campo de texto libre que debe contener JSON válido; si no lo es, el guardado se bloquea en el propio navegador con el mensaje *"Structured data must be valid JSON."* antes de llamar siquiera al backend.

Pulsa **Save SEO metadata** para guardar.

## Valores por defecto automáticos

Si un producto o categoría no tiene todavía metadatos SEO propios, el panel muestra el aviso *"No custom SEO metadata has been set — showing auto-generated defaults below."* y los campos aparecen rellenos con valores calculados automáticamente por el backend (p. ej. el título por defecto es el nombre del producto/categoría). Esto no es un placeholder visual: es exactamente lo que `front` renderiza hoy en el `<head>` de esa página si no la editas.

**Para volver a un campo a su valor automático**, simplemente bórralo y guarda — un campo vacío al guardar revierte a su default calculado, según la nota en el propio formulario (*"Clearing a field and saving reverts it to its auto-generated default."*). No hay un botón explícito "restaurar default" aparte de eso.

## Qué pasa si hay una plantilla (page builder) mapeada a esa misma entidad

Si la categoría o producto tiene además una plantilla publicada del page builder mapeada con el mismo slug/ID (ver [[Admin Plantillas]]), **la metadata de la plantilla tiene prioridad sobre esta pantalla** al renderizar la página pública en `front` — los metadatos SEO que edites aquí solo se usan cuando no hay ninguna plantilla mapeada. Si editas el SEO de un producto y no ves el cambio reflejado en `front`, comprueba primero si tiene una plantilla mapeada.

## Siguiente paso

[[Admin Gestion de Catalogo]] para el resto de campos del producto o categoría; [[Admin Plantillas]] si en cambio necesitas controlar el SEO vía una plantilla del page builder.
