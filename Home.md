# E-Recadero — Documentación

E-Recadero es un monorepo con tres aplicaciones independientes:

- **`back`** — API de e-commerce en Spring Boot (Modulith). ✅ Documentado en esta wiki.
- **`front`** — tienda pública, Astro. 🚧 Pendiente de documentar.
- **`admin`** — panel de administración, Astro. 🚧 Pendiente de documentar.

El desarrollo sigue el flujo [spec-kit](https://github.com/github/spec-kit): cada funcionalidad vive en `specs/<NNN-nombre>/` dentro del repo (`spec.md`, `plan.md`, `tasks.md`, `data-model.md`, `contracts/`). Esta wiki resume y organiza esa documentación para que sea más fácil de navegar; en caso de duda, los `contracts/` y `tasks.md` de cada spec son la fuente de verdad.

## Backend

- [[Backend Overview]] — qué hace el backend, stack tecnológico, estructura del proyecto.
- [[Backend Getting Started]] — cómo levantar el entorno local y comandos de Gradle más usados.
- [[Backend Architecture]] — Spring Modulith: módulos, límites, dependencias entre módulos y comunicación por eventos.
- [[Backend Security]] — autenticación JWT y control de acceso por roles (RBAC).
- [[Backend API Reference]] — referencia de endpoints REST por módulo.

## Frontend

Pendiente — se documentará en una siguiente iteración.
