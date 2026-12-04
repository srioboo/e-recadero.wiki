# Backend Overview

El backend de E-Recadero (`back/`) es una API REST de e-commerce construida con **Spring Boot 3.4.3** sobre **Java 21**, organizada como un **monolito modular (Spring Modulith)**: una única aplicación desplegable, pero con el código dividido en módulos de dominio con límites explícitos, como paso intermedio hacia una futura extracción a microservicios si hiciera falta.

Grupo Maven/Gradle: `org.sirantar` · Paquete base: `org.sirantar.recadero`.

> Nota: el README y algunos documentos de spec usan por error `org.sirantar.e_recadero` — ese paquete no existe. El paquete real es `org.sirantar.recadero`.

## Qué hace

Cubre el dominio completo de una tienda online:

- **Catálogo** de productos, variantes, categorías e inventario.
- **Usuarios**, autenticación y perfiles.
- **Carrito** de compra.
- **Pedidos**, envíos, pagos y devoluciones.
- **Promociones** y cupones.
- **Plantillas** (page builder) para landing pages, páginas de categoría y de producto.

Los seis módulos están implementados y activos (ver [[Backend Architecture]] para el detalle de cada uno).

## Stack tecnológico

| Pieza | Tecnología |
|---|---|
| Lenguaje / runtime | Java 21 |
| Framework | Spring Boot 3.4.3 |
| Modularización | Spring Modulith 1.1.5 |
| Persistencia | Spring Data JPA + Hibernate, PostgreSQL 16 |
| Migraciones | Flyway (esquema por módulo) |
| Caché | Redis 7 |
| Eventos / mensajería | Spring Cloud Stream + Kafka (para eventos que cruzan el proceso; la comunicación entre módulos dentro del monolito usa `ApplicationEventPublisher`, no Kafka) |
| Seguridad | Spring Security + JWT (`io.jsonwebtoken`), OAuth2 Resource Server |
| Documentación de API | springdoc-openapi (Swagger UI) |
| Mapeo objeto↔DTO | MapStruct + Lombok |
| Build | Gradle (Kotlin DSL) |
| Calidad | Checkstyle, SpotBugs, JaCoCo (cobertura) |
| Tests | JUnit 5, Mockito, AssertJ, Testcontainers (Postgres/Kafka reales en tests de integración) |

## Estructura del proyecto

```
back/
├── build.gradle.kts
├── settings.gradle.kts
├── compose.yaml                          # Postgres, Redis, Kafka, Zookeeper para desarrollo
├── src/main/java/org/sirantar/recadero/
│   ├── catalog/        # Productos, categorías, variantes, inventario
│   ├── users/          # Cuentas, autenticación, direcciones
│   ├── cart/           # Carrito de compra
│   ├── orders/         # Pedidos, envíos, pagos, devoluciones
│   ├── promotions/     # Promociones y cupones
│   ├── templates/      # Page builder / plantillas
│   ├── shared/         # Infraestructura transversal (seguridad, config, DTOs, excepciones)
│   └── RecaderoApplication.java
├── src/main/resources/
│   ├── application.yml, application-{dev,prod,test}.yml
│   └── db/migration/   # Migraciones Flyway (V1…V15)
└── src/test/java/...
```

Cada módulo de dominio sigue siempre el mismo layout interno:

```
<módulo>/
├── api/                 # Controladores REST
├── domain/              # Entidades JPA y enums
├── repository/          # Repositorios Spring Data
├── service/             # Lógica de negocio + DTOs de servicio
│   └── dto/
├── events/              # Eventos de dominio + publisher
└── package-info.java    # @ApplicationModule (declara dependencias permitidas)
```

## Puerto y contexto

La aplicación escucha en `localhost:8080` con `context-path: /api/v1`. Todas las rutas descritas en [[Backend API Reference]] cuelgan de ese prefijo (p. ej. `GET /categories` es en realidad `GET http://localhost:8080/api/v1/categories`).

## Siguiente lectura

- [[Backend Getting Started]] para levantar el entorno.
- [[Backend Architecture]] para entender los módulos y cómo se comunican.
