# Backend API Reference

Base URL local: `http://localhost:8080/api/v1`. Todas las rutas de esta página son relativas a ese prefijo.

Para explorar la API interactivamente, usa Swagger UI (`/swagger-ui.html`) — ver [[Backend Getting Started]]. Esta página es un mapa de referencia rápida; el contrato formal y los esquemas de request/response de cada módulo están en `specs/002-backend-ecommerce/contracts/*-contract.md`.

Columna **Auth**: `público` (sin token), `autenticado` (cualquier usuario logueado), `ADMIN` (rol `ADMIN`).

> **Regla por defecto: todo requiere JWT.** `SecurityConfig` deniega por defecto (`anyRequest().authenticated()`) y solo abre como `público` una lista corta y explícita: `POST /auth/register|login|refresh-token|verify-email|forgot-password|reset-password`, `POST /webhooks/**`, `GET /tracking/**`, `POST /coupons/validate`, `GET /templates/*` (un único segmento — la plantilla publicada por slug), las lecturas de catálogo (`GET /categories/**`, `GET /products/**`, `GET /inventory/*` salvo `/inventory/low-stock`), más Actuator/Swagger/estáticos. Todo lo demás — incluidas todas las mutaciones de catálogo — exige JWT, y las de escritura además exigen el rol adecuado (`ADMIN` en catálogo).

---

## Users (`AuthController`, `UserProfileController`, `AddressController`, `AdminUserController`)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| POST | `/auth/register` | público | Registro de usuario |
| POST | `/auth/verify-email` | público | Confirma el email con el token recibido |
| POST | `/auth/login` | público | Login, devuelve access/refresh token |
| POST | `/auth/refresh-token` | público | Renueva el access token |
| POST | `/auth/logout` | autenticado | Invalida el refresh token |
| POST | `/auth/forgot-password` | público | Solicita reseteo de contraseña |
| POST | `/auth/reset-password` | público | Aplica la nueva contraseña con el token |
| GET | `/users/me` | autenticado | Perfil propio |
| PUT | `/users/me` | autenticado | Actualiza perfil propio |
| PUT | `/users/me/password` | autenticado | Cambia contraseña |
| DELETE | `/users/me` | autenticado | Desactiva la cuenta propia |
| GET | `/users/me/addresses` | autenticado | Lista direcciones propias |
| POST | `/users/me/addresses` | autenticado | Añade una dirección |
| PUT | `/users/me/addresses/{id}` | autenticado | Edita una dirección |
| DELETE | `/users/me/addresses/{id}` | autenticado | Elimina una dirección |
| PUT | `/users/me/addresses/{id}/set-primary` | autenticado | Marca una dirección como principal |
| GET | `/users/me/addresses/primary/{type}` | autenticado | Dirección principal por tipo (`BILLING`/`SHIPPING`) |
| GET | `/admin/users` | ADMIN | Lista todos los usuarios |
| GET | `/admin/users/{id}` | ADMIN | Detalle de un usuario |
| PATCH | `/admin/users/{id}/status` | ADMIN | Cambia estado (`ACTIVE`/`INACTIVE`/`SUSPENDED`) |
| POST | `/admin/users/{id}/roles` | ADMIN | Asigna un rol |
| DELETE | `/admin/users/{id}/roles/{roleName}` | ADMIN | Quita un rol |

> **Guarda de último ADMIN (añadida en `specs/004-admin-store-management`, US4)**: `DELETE /admin/users/{id}/roles/ADMIN` responde `409` con `error_code: LAST_ADMIN` si revocar ese rol dejaría el sistema sin ningún usuario `ADMIN`. Antes de esta feature, `UserRoleService.revokeRole` borraba la asignación sin ninguna comprobación — un gap real contra el propio FR-016/SC-005 de `specs/002-backend-ecommerce`. Implementado con un `UserRoleRepository.countByRoleName(String)` y el chequeo al inicio de `revokeRole`; es la única fuente de verdad (no hay equivalente "solo UI" en `admin` — ver [[Admin Gestion de Usuarios]]).
>
> **Bug conocido, bloqueante para probar este módulo en vivo**: a fecha de `004-admin-store-management`, `POST /auth/register` y `POST /auth/login` devuelven `500` para cualquier usuario. Causa: `UserProfile.notificationPreferences` está mapeado como `String` en JPA pero la columna real es `jsonb`; tanto el registro como el login intentan crear automáticamente una fila de perfil y fallan en ese insert. No es algo que ninguna feature reciente haya tocado — es preexistente y pendiente de arreglo en el módulo `users`.

## Catalog (`CategoryController`, `ProductController`, `InventoryController`)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/categories` | público | Lista categorías |
| GET | `/categories/{id}` | público | Detalle de categoría |
| POST | `/categories` | ADMIN | Crea categoría |
| PUT | `/categories/{id}` | ADMIN | Edita categoría |
| DELETE | `/categories/{id}` | ADMIN | Elimina categoría |
| GET | `/categories/{id}/children` | público | Subcategorías directas |
| POST | `/categories/{id}/move` | ADMIN | Mueve una categoría en la jerarquía |
| GET | `/products` | público | Lista/búsqueda de productos (filtros, paginación) |
| GET | `/products/{id}` | público | Detalle de producto |
| GET | `/products/{id}/availability` | público | Disponibilidad/stock del producto |
| GET | `/products/{id}/seo-meta` | público | Metadatos SEO del producto (título, descripción, OG, canonical, robots, JSON-LD) — con valores calculados por defecto si no se ha personalizado ninguno |
| PUT | `/products/{id}/seo-meta` | ADMIN | Edita los metadatos SEO del producto |
| GET | `/categories/{id}/seo-meta` | público | Metadatos SEO de la categoría, misma forma que el de producto |
| PUT | `/categories/{id}/seo-meta` | ADMIN | Edita los metadatos SEO de la categoría |
| POST | `/products` | ADMIN | Crea producto |
| PUT | `/products/{id}` | ADMIN | Edita producto |
| PATCH | `/products/{id}/status` | ADMIN | Cambia estado (`DRAFT`/`PUBLISHED`/`ARCHIVED`) |
| DELETE | `/products/{id}` | ADMIN | Elimina producto |
| POST | `/products/{id}/variants` | ADMIN | Crea variante |
| GET | `/products/{id}/variants` | público | Lista variantes |
| PATCH | `/products/{id}/price` | ADMIN | Cambia precio |
| GET | `/inventory/{variantId}` | público | Stock de una variante |
| POST | `/inventory/{variantId}/adjust` | ADMIN | Ajusta stock |
| GET | `/inventory/low-stock` | ADMIN | Variantes con stock bajo |

Todas las lecturas (`GET`) del catálogo son públicas — no requieren login, para que `front` pueda listar/buscar productos y categorías sin autenticar al visitante. Todas las mutaciones (crear/editar/borrar/mover/ajustar stock) exigen `ADMIN`, tanto en `CategoryController` como en `ProductController`/`InventoryController` (`@AdminOnly` en cada método de escritura).

> **Endpoints de SEO (`SeoMetaController`, añadidos en `specs/004-admin-store-management`)**: `ProductSeoMeta`/`CategorySeoMeta` son extensiones nuevas y aditivas del módulo `catalog` (tablas propias, 1:1 por `productId`/`categoryId`, sin id propio). El `GET` es público igual que el resto de lecturas de Catalog — necesario para que `front` pinte el `<head>` sin autenticar al visitante — y el `PUT` exige `ADMIN`. Nota de implementación: el patrón de `permitAll` de `SecurityConfig` para `/products/*` solo cubre un segmento de ruta tras `/products/`, así que `/products/{id}/seo-meta` (dos segmentos) necesitó su propio patrón explícito — si añades otro sub-recurso público de Catalog con más de un segmento, revisa esto primero en vez de asumir que hereda el `permitAll` existente.
>
> **`DELETE` de catálogo es en realidad un archivado**: ni `DELETE /categories/{id}` ni la baja de un producto borran la fila — archivan en cascada (una categoría archivada archiva también sus productos). No hay un modo que bloquee el borrado si tiene hijos/productos asociados.

## Cart (`CartController`)

Todas requieren autenticación (`@Authenticated` a nivel de clase, base `/cart`).

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/cart` | Carrito activo del usuario |
| POST | `/cart/items` | Añade un ítem |
| PUT | `/cart/items/{id}` | Cambia cantidad de un ítem |
| DELETE | `/cart/items/{id}` | Elimina un ítem |
| POST | `/cart/clear` | Vacía el carrito |
| POST | `/cart/apply-coupon` | Aplica un cupón |
| DELETE | `/cart/remove-coupon` | Quita el cupón aplicado |
| GET | `/cart/validate-coupon` | Valida un cupón sin aplicarlo |
| POST | `/cart/prepare-checkout` | Bloquea el carrito y prepara el checkout |
| POST | `/cart/confirm-checkout` | Confirma el checkout (crea el pedido) |
| GET | `/cart/history` | Carritos anteriores del usuario |
| POST | `/cart/recover/{oldCartId}` | Recupera un carrito abandonado |

## Orders (`OrderController`, `AdminOrderController`)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/orders` | autenticado | Historial de pedidos propios |
| GET | `/orders/{id}` | autenticado | Detalle de un pedido propio |
| PATCH | `/orders/{id}/cancel` | autenticado | Cancela un pedido |
| POST | `/orders/{id}/refund` | autenticado | Solicita reembolso |
| GET | `/orders/{id}/payment` | autenticado | Estado del pago |
| GET | `/orders/{id}/shipment` | autenticado | Estado del envío |
| POST | `/orders/{id}/return` | autenticado | Inicia una devolución |
| GET | `/orders/{id}/returns` | autenticado | Lista devoluciones del pedido |
| POST | `/orders/{id}/shipment/webhook` | autenticado | Webhook de actualización de envío de un proveedor externo |
| GET | `/tracking/{trackingNumber}` | público | Seguimiento de envío por número de tracking |
| GET | `/admin/orders` | ADMIN | Lista todos los pedidos |
| GET | `/admin/orders/{id}` | ADMIN | Detalle completo de cualquier pedido (añadido en `specs/004-admin-store-management`, ver nota abajo) |
| PATCH | `/admin/orders/{id}/status` | ADMIN | Cambia el estado de un pedido |
| POST | `/admin/orders/{id}/shipment` | ADMIN | Registra/actualiza el envío |

> `/orders/{id}/shipment/webhook` no cae bajo el `POST /webhooks/**` público de `SecurityConfig` (es una ruta distinta), así que hoy exige un JWT de usuario como cualquier otro endpoint — el propio código señala esto como pendiente: un webhook de un proveedor de envíos externo no puede autenticarse con el login de un cliente, necesita su propio mecanismo (firma/secreto compartido). No usarlo en producción tal cual sin revisar `OrderController` primero.

> **`GET /admin/orders/{id}` (añadido en `specs/004-admin-store-management`, US2)**: antes de esta feature, todo endpoint con detalle de pedido (`GET /orders/{id}`, `/payment`, `/shipment`, `cancel`, `refund`) estaba filtrado por propiedad (`OrderService.getOwnedOrder`) y devolvía `404` para un admin viendo el pedido de otro usuario — `AdminOrderController` solo tenía listado/cambio de estado/alta de envío, ninguno con el detalle completo. Se añadió esta lectura pura (`OrderService.getOrderForAdmin`, reusa el mapeador privado `toDetail()` ya usado por los otros dos call sites) para que la pantalla de detalle de pedido de `admin` pudiera existir. Sin cambios de validación ni de esquema.
>
> **Cancelación/reembolso vía `PATCH /admin/orders/{id}/status` es un cambio de estado, no una operación de negocio completa**: a diferencia de `PATCH /orders/{id}/cancel` y `POST /orders/{id}/refund` (los endpoints de cliente), forzar el estado a `CANCELLED`/`REFUNDED` como admin a través de este endpoint no libera inventario ni crea un registro de transacción de reembolso — es un flip de estado puro, reutilizando el mismo mapa de transiciones. Pendiente de endpoints admin-scoped equivalentes a los de cliente si se necesita el efecto completo.

**Estados de pedido** (`OrderStatus`): `PENDING → CONFIRMED → SHIPPED → DELIVERED`, o `CANCELLED`.
**Estados de pago** (`PaymentStatus`): `PENDING`, `AUTHORIZED`, `CAPTURED`, `FAILED`, `REFUNDED`.
**Estados de envío** (`ShipmentStatus`): `PENDING`, `IN_TRANSIT`, `OUT_FOR_DELIVERY`, `DELIVERED`.
**Estados de devolución** (`ReturnStatus`): `PENDING_APPROVAL`, `APPROVED`, `REJECTED`, `COMPLETED`.

## Promotions (`PromotionAdminController`, `CouponController`)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/promotions` | ADMIN | Lista promociones |
| POST | `/promotions` | ADMIN | Crea promoción |
| GET | `/promotions/{id}` | ADMIN | Detalle |
| PUT | `/promotions/{id}` | ADMIN | Edita |
| PATCH | `/promotions/{id}/status` | ADMIN | Cambia estado (`DRAFT`/`ACTIVE`/`PAUSED`/`EXPIRED`) |
| DELETE | `/promotions/{id}` | ADMIN | Elimina |
| POST | `/promotions/{id}/rules` | ADMIN | Añade una regla |
| DELETE | `/promotions/{id}/rules/{ruleId}` | ADMIN | Elimina una regla |
| POST | `/promotions/{id}/coupons` | ADMIN | Genera un cupón para la promoción |
| GET | `/promotions/{id}/coupons` | ADMIN | Lista cupones de la promoción |
| PUT | `/promotions/{id}/coupons/{couponId}` | ADMIN | Edita un cupón |
| GET | `/promotions/{id}/analytics` | ADMIN | Analítica de la promoción |
| GET | `/promotions/{id}/usage` | ADMIN | Historial de uso |
| POST | `/coupons/validate` | público | Valida un código de cupón |
| POST | `/coupons/{code}/apply` | autenticado | Aplica el cupón |

> `CouponController` existe por completitud del contrato para llamadores externos, pero **dentro del monolito `cart` y `orders` no lo llaman por HTTP**: invocan `CouponCodeService` directamente como bean de Spring (ver [[Backend Architecture]]).

**Tipos de promoción** (`PromotionType`): `PERCENTAGE_DISCOUNT`, `FIXED_DISCOUNT`, `FREE_SHIPPING`.
**Tipos de regla** (`RuleType`): `PRODUCT_INCLUDE`, `CATEGORY_INCLUDE`, `USER_SEGMENT`.

## Templates (`TemplateAdminController`, `TemplatePublicController`, `TemplateVersionController`)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/templates` | ADMIN | Lista plantillas |
| POST | `/templates` | ADMIN | Crea plantilla |
| GET | `/templates/{id}` | ADMIN | Detalle (vista admin) |
| PUT | `/templates/{id}` | ADMIN | Edita plantilla |
| DELETE | `/templates/{id}` | ADMIN | Elimina plantilla |
| POST | `/templates/{id}/blocks` | ADMIN | Añade un bloque |
| PUT | `/templates/{id}/blocks/{blockId}` | ADMIN | Edita un bloque |
| PATCH | `/templates/{id}/blocks/{blockId}/visibility` | ADMIN | Muestra/oculta un bloque |
| DELETE | `/templates/{id}/blocks/{blockId}` | ADMIN | Elimina un bloque |
| POST | `/templates/{id}/blocks/reorder` | ADMIN | Reordena los bloques |
| PUT | `/templates/{id}/meta` | ADMIN | Metadatos SEO |
| POST | `/templates/{id}/publish` | ADMIN | Publica la plantilla |
| POST | `/templates/{id}/unpublish` | ADMIN | Despublica |
| GET | `/templates/{id}/versions` | ADMIN | Historial de versiones |
| GET | `/templates/{id}/versions/{versionNumber}` | ADMIN | Detalle de una versión |
| POST | `/templates/{id}/revert/{versionNumber}` | ADMIN | Revierte a una versión anterior |
| GET | `/templates/{id}/entities` | ADMIN | Entidades (producto/categoría) mapeadas a la plantilla |
| POST | `/templates/{id}/map-entity` | ADMIN | Asocia la plantilla a una entidad |
| DELETE | `/templates/{id}/map-entity/{entityId}` | ADMIN | Quita la asociación |
| GET | `/templates/{slug}` | público | Plantilla publicada, por slug (lo que consume `front`) |
| GET | `/templates/preview/{id}` | ADMIN | Vista previa de una plantilla sin publicar |

**Tipos de plantilla** (`TemplateType`): `LANDING_PAGE`, `CATEGORY_PAGE`, `PRODUCT_PAGE`.
**Tipos de bloque** (`BlockType`): `HERO`, `PRODUCT_GRID`, `CATEGORY_LIST`, `FEATURED_PRODUCTS`, `RICH_TEXT`, `IMAGE_BANNER`, `TESTIMONIALS`, `CTA`, `HEADER`.

---

## Convenciones generales

- **Paginación**: los endpoints de listado devuelven una envoltura de paginación común (`shared.dto` — `PaginationResponse`), no arrays sueltos.
- **Errores**: formato consistente gestionado por el manejador global de excepciones de `shared/exception/` (código de error, mensaje, detalles) — nunca stacktrace en `prod` (`server.error.include-stacktrace: never`).
- **IDs**: pese a lo que sugieren los contratos originales (`*-contract.md`, que documentan `UUID` como tipo de id aspiracional), **todas** las entidades verificadas contra el código real (`catalog`, `orders`, `users`, `promotions`) usan `Long` autoincremental — no hay ningún `UUID` como clave primaria en el backend actual. Esto se confirmó explícitamente al adaptar `admin`/`front` al backend real en `specs/004-admin-store-management` (Decisión 6 de ese spec) — no asumas `UUID` en ningún cliente nuevo sin comprobar el entity/DTO real primero.
- **Versionado**: toda la API vive bajo `/api/v1` (context-path fijo en `server.servlet.context-path`).

Para los esquemas exactos de request/response de cada endpoint, la fuente de verdad es Swagger UI en caliente o `specs/002-backend-ecommerce/contracts/<módulo>-contract.md`.
