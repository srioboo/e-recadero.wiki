# Backend Architecture — Spring Modulith

El backend es **un único proceso Spring Boot** (no microservicios), pero el código está organizado en **módulos de dominio** con límites verificados automáticamente por [Spring Modulith](https://spring.io/projects/spring-modulith). La idea: aislar el dominio como si fueran servicios separados, sin pagar el coste operativo de una red distribuida, y dejar abierta la puerta a extraer un módulo a su propio servicio el día que haga falta.

## Los 6 módulos

| Módulo | Responsabilidad |
|---|---|
| `catalog` | Categorías, productos, variantes, atributos, inventario |
| `users` | Registro, autenticación, perfiles, direcciones, roles |
| `cart` | Carrito de compra, cupones aplicados, checkout |
| `orders` | Pedidos, pagos, envíos, devoluciones |
| `promotions` | Promociones, reglas, cupones, analítica de uso |
| `templates` | Page builder: plantillas, bloques, versiones, metadatos SEO |

Más el paquete `shared`, que **no es un módulo de dominio**: contiene infraestructura transversal (seguridad, configuración, DTOs genéricos, manejo global de excepciones) que cualquier módulo puede usar.

Cada módulo se declara como `@ApplicationModule` en su `package-info.java`, indicando explícitamente qué paquetes de qué otros módulos puede usar (`allowedDependencies`). Cualquier import que no esté en esa lista rompe la compilación de los tests (`*ApplicationModuleTest`), no solo un lint.

## Grafo de dependencias entre módulos

```
catalog     → shared::security, shared::exception
users       → shared::dto, shared::exception, shared::security
cart        → shared::dto, shared::exception, shared::security
            → catalog::repository, catalog::domain, catalog::service
orders      → shared::dto, shared::exception, shared::security
            → catalog::repository, catalog::domain, catalog::service
            → users::repository, users::domain
            → cart::events
promotions  → shared::dto, shared::exception, shared::security
            → catalog::repository, catalog::domain
            → orders::events, orders::repository
            → cart::service
templates   → shared::dto, shared::exception, shared::security
            → catalog::repository, catalog::domain
```

Puntos clave:

- **`catalog` y `users` son las bases**: no dependen de ningún otro módulo de dominio, solo de `shared` (`catalog` ganó la dependencia a `shared::exception` en `specs/004-admin-store-management` al añadir la extensión SEO — `SeoMetaService` usa `BusinessLogicException`; el `ModularityTests.modulesAreConsistent()` del proyecto, que es más estricto que el test de existencia de recursos por módulo, lo detectó como violación real hasta que se declaró en `package-info.java`).
- **`cart` depende de `catalog`** (necesita precios/stock de producto) pero no de `orders` ni `users` directamente.
- **`orders` depende de `cart`, `catalog` y `users`** — un pedido nace de un checkout de carrito, y necesita saber quién es el usuario y qué está comprando.
- **`promotions` depende de `orders` y `cart`** — valida y aplica cupones tanto en el carrito como sobre pedidos ya creados, y escucha eventos de `orders` para registrar el uso de una promoción.
- **`templates` solo depende de `catalog`** (para asociar plantillas a productos/categorías) — es el módulo más aislado junto a `users`.
- No hay ciclos: el grafo es un DAG.

Cada módulo expone solo ciertos subpaquetes como `@NamedInterface` (p. ej. `catalog.domain`, `catalog.repository`, `catalog.service`, `cart.events`, `orders.events`, `orders.repository`, `users.domain`, `users.repository`, `shared.dto`, `shared.exception`, `shared.security`). Todo lo que no está marcado así (por ejemplo `api/` o `service/dto` internos) es privado al módulo y no se puede importar desde fuera.

## Cómo se comunican los módulos

Dos mecanismos, según si la relación es sincrónica o no:

1. **Acceso directo a un `@NamedInterface` de otro módulo**, dentro del mismo proceso — por ejemplo `cart` llamando a `catalog::service` para comprobar disponibilidad de un producto antes de añadirlo al carrito. Esto es una llamada Java normal (mismo JVM), no HTTP: es rápido, pero acopla el arranque de ambos módulos.
2. **Eventos de dominio** publicados vía `ApplicationEventPublisher`, para relaciones desacopladas donde el emisor no necesita saber quién reacciona. Cada módulo con eventos tiene su propio `*EventPublisher` en `<módulo>/events/`.

Lo que **nunca** ocurre: acceso directo a repositorios o entidades JPA de otro módulo saltándose su capa de servicio, ni queries cruzando el esquema de otro módulo (ver más abajo). Eso es justo lo que los `*ApplicationModuleTest` verifican en cada build.

### Eventos de dominio publicados por módulo

| Módulo | Eventos |
|---|---|
| `catalog` | `ProductPublishedEvent`, `ProductArchivedEvent`, `ProductPriceChangedEvent`, `InventoryUpdatedEvent` |
| `users` | `UserRegisteredEvent`, `UserEmailVerifiedEvent`, `UserProfileUpdatedEvent` |
| `cart` | `CartItemAddedEvent`, `CartAbandonedEvent`, `CheckoutStartedEvent`, `CheckoutCompletedEvent` |
| `orders` | `OrderConfirmedEvent`, `OrderShippedEvent`, `OrderDeliveredEvent`, `OrderRefundedEvent` |
| `promotions` | `PromotionActivatedEvent`, `PromotionExpiredEvent`, `CouponUsedEvent` |
| `templates` | `TemplatePublishedEvent`, `TemplateArchivedEvent` |

Ejemplo típico: al confirmarse un pedido, `orders` publica `OrderConfirmedEvent`; otros módulos (o listeners dentro del propio módulo, p. ej. notificaciones) reaccionan sin que `orders` conozca sus detalles.

> Nota sobre Kafka: la dependencia a Spring Cloud Stream/Kafka está en el proyecto para eventos que necesiten salir del proceso (integraciones externas, futura extracción a microservicios), pero la comunicación **entre módulos dentro del monolito** usa `ApplicationEventPublisher` en memoria, no tópicos Kafka.

## Persistencia: un esquema de Postgres por módulo

Cada módulo tiene su propio esquema de base de datos (p. ej. `catalog.*`, `users.*`, `cart.*`, `orders.*`, `promotions.*`, `templates.*`), creado y versionado con **Flyway** (`back/src/main/resources/db/migration/`, un `V*__create_<módulo>_schema.sql` por módulo, más migraciones posteriores de ajuste). Esto refuerza a nivel de base de datos la misma regla que Spring Modulith impone a nivel de código: ningún módulo hace queries directas contra las tablas de otro.

## Capas dentro de cada módulo

```
<módulo>/
├── api/        # Controladores REST (Spring MVC)
├── domain/     # Entidades JPA + enums de estado
├── repository/ # Spring Data JPA repositories
├── service/    # Lógica de negocio + DTOs de servicio (service/dto/)
├── events/     # Eventos de dominio + *EventPublisher
└── package-info.java   # @ApplicationModule
```

`api/` nunca accede a `repository/` directamente: siempre pasa por `service/`.

## Seguridad y errores (transversal)

Vive en `shared/`, no en cada módulo:

- `shared/security/` — JWT, RBAC, anotaciones `@AdminOnly`/`@CustomerOnly`/`@Authenticated` (detalle en [[Backend Security]]).
- `shared/exception/` — manejador global de excepciones, formato de error consistente.
- `shared/dto/` — DTOs genéricos (p. ej. paginación, respuestas de error).
- `shared/config/` — `SecurityConfig`, `PersistenceConfig`, `OpenApiConfig`, `JacksonConfig`, `WebMvcConfig`, `LoggingConfig`.

## Referencia cruzada con los specs

Esta página resume la arquitectura ya implementada. El detalle formal (contratos OpenAPI, modelo de datos completo, decisiones de diseño) vive en el propio repo:

- `specs/002-backend-ecommerce/spec.md` — especificación funcional original.
- `specs/002-backend-ecommerce/data-model.md` — modelo de datos completo.
- `specs/002-backend-ecommerce/contracts/*.md` — contrato de API por módulo (fuente de verdad antes de tocar un controlador).
- `specs/002-backend-ecommerce/tasks.md` — checklist de tareas `T0xx`, estado real de qué está hecho.
