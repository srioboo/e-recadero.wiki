# Admin Overview (`admin`)

`admin` es el panel de gestión interno de E-Recadero: lo usa el personal de la tienda, no los clientes. Es un proyecto **Astro** independiente de `front` (propio `package.json`/`astro.config.mjs`, sin paquete compartido — ver [[Admin Architecture]]).

## Qué hay implementado hoy

Resultado de `specs/003-templates-frontend-admin` (editor de plantillas) y `specs/004-admin-store-management` (todo lo demás):

| Módulo | Pantallas | Estado |
|---|---|---|
| **Templates** (page builder) | Listado, crear, editar (bloques + preview + SEO + mapeo de entidades), historial de versiones | Completo, con editor de bloques como isla React |
| **Catalog** | Categorías (listar/crear/editar/archivar), Productos (listar/crear/editar/archivar, variantes, stock), SEO de producto/categoría | Completo salvo gestión de imágenes y edición/borrado de variantes (ver [[Admin Gestion de Catalogo]]) |
| **Orders** | Listado con filtros, detalle completo, cambio de estado, alta de envío | Completo para lectura/transición de estado; cancelación/reembolso son un cambio de estado, no una operación de negocio completa (ver [[Admin Gestion de Pedidos]]) |
| **Promotions** | Listado, crear/editar, activar/pausar/archivar, reglas de alcance, generación y gestión de cupones | Completo |
| **Users & Roles** | Listado (solo filtro por estado), detalle, conceder/revocar rol, cambiar estado de cuenta | Completo, con guardas de seguridad reforzadas en el backend (último ADMIN) |

Las cinco historias de usuario de `004-admin-store-management` (US1–US5) más su fase de Polish están completas y commiteadas en la rama `004-admin-store-management`.

## Qué falta

- **No hay pantalla de login.** Toda acción de escritura requiere un JWT ya presente en `localStorage` (puesto ahí por algún otro medio) — no hay flujo de autenticación dentro de `admin` todavía. Esto afecta a Templates también, no es nuevo de esta feature.
- Gestión de imágenes de producto (el backend de Catalog no tiene esa capacidad).
- Edición/borrado de variantes de producto desde la UI (el servicio de backend existe, pero no está conectado a un endpoint de controlador — ver [[Admin Gestion de Catalogo]]).
- Búsqueda de usuarios por nombre/email (el backend solo filtra por estado).

## Stack tecnológico

| Pieza | Detalle |
|---|---|
| Framework | Astro 4, `output: 'hybrid'` + adapter `@astrojs/node` |
| Islas interactivas | React 19, vía `@astrojs/react` — reservado para el editor de bloques de Templates (`BlockEditor`/`BlockForm`); el resto de pantallas son `.astro` + `<script>` inline (ver [[Admin Architecture]]) |
| Puerto dev | `3000` |
| Cliente de API | `src/lib/api.ts` — funciones tipadas por módulo, con clases de error específicas para los conflictos que el backend sí distingue |

## Siguiente lectura

- [[Admin Getting Started]] para levantarlo en local.
- [[Admin Architecture]] para el patrón `.astro` + script vs. isla React, las tres formas de paginación del backend, y las convenciones de mapeo de errores.
- Sección **Guías de Uso → Administración** de esta wiki para los pasos concretos de cada tarea (crear una categoría, revocar un rol, generar cupones, etc.), con las limitaciones conocidas de cada una.
