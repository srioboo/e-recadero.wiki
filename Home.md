# E-Recadero — Documentación

E-Recadero es un monorepo con tres aplicaciones independientes:

- **`back`** — API de e-commerce en Spring Boot (Modulith).
- **`front`** — tienda pública, Astro.
- **`admin`** — panel de administración, Astro.

El desarrollo sigue el flujo [spec-kit](https://github.com/github/spec-kit): cada funcionalidad vive en `specs/<NNN-nombre>/` dentro del repo (`spec.md`, `plan.md`, `tasks.md`, `data-model.md`, `contracts/`). Esta wiki resume y organiza esa documentación para que sea más fácil de navegar; en caso de duda, los `contracts/`, `tasks.md` (qué está hecho de verdad, no la prosa de `spec.md`) y el código real de cada spec son la fuente de verdad.

Esta wiki tiene dos secciones: documentación técnica de arquitectura/código (para quien desarrolla) y guías de uso de la aplicación (para quien la opera o la usa).

---

## 1. Arquitectura y Código

### Backend (`back/`)

- [[Backend Overview]] — qué hace el backend, stack tecnológico, estructura del proyecto.
- [[Backend Getting Started]] — cómo levantar el entorno local y comandos de Gradle más usados.
- [[Backend Architecture]] — Spring Modulith: módulos, límites, dependencias entre módulos y comunicación por eventos.
- [[Backend Security]] — autenticación JWT y control de acceso por roles (RBAC).
- [[Backend API Reference]] — referencia de endpoints REST por módulo.

### Frontend (`front/`) — tienda pública

- [[Frontend Overview]] — qué hace `front` hoy y qué le falta (sin carrito/checkout todavía).
- [[Frontend Getting Started]] — cómo levantarlo en local.
- [[Frontend Architecture]] — estructura de páginas, cómo decide entre una plantilla del page builder y el layout por defecto, y los gotchas de forma de datos conocidos entre `front` y el backend real.

### Admin (`admin/`) — panel de gestión

- [[Admin Overview]] — qué módulos están implementados (Catalog, Orders, Promotions, Users, SEO, Templates) y qué falta.
- [[Admin Getting Started]] — cómo levantarlo en local, incluyendo cómo probar acciones de escritura sin pantalla de login.
- [[Admin Architecture]] — patrón `.astro` + script vs. isla React, las tres formas de paginación del backend y el mapeo de errores por módulo.

---

## 2. Guías de Uso

Documentación orientada a quien usa la aplicación, no a quien la desarrolla.

### Tienda (`front`)

- [[Tienda Buscar en el Catalogo]] — buscar, filtrar y navegar por categorías.
- [[Tienda Ver un Producto]] — ficha de producto y sus limitaciones (sin carrito funcional todavía).

### Administración (`admin`)

- [[Admin Gestion de Catalogo]] — categorías, productos, variantes e inventario.
- [[Admin Gestion de Pedidos]] — listado, detalle, cambios de estado y envíos.
- [[Admin Gestion de Promociones]] — promociones, reglas de alcance y cupones.
- [[Admin Gestion de Usuarios]] — roles, estados de cuenta y la guarda de último ADMIN.
- [[Admin SEO]] — metadatos SEO de producto/categoría.
- [[Admin Plantillas]] — editor de plantillas (page builder) para landing pages y páginas de categoría/producto.
