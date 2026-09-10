# Backend API Reference

Base URL local: `http://localhost:8080/api/v1`. Todas las rutas de esta página son relativas a ese prefijo.

Para explorar la API interactivamente, usa Swagger UI (`/swagger-ui.html`) — ver [[Backend Getting Started]]. Esta página es un mapa de referencia rápida; el contrato formal y los esquemas de request/response de cada módulo están en `specs/002-backend-ecommerce/contracts/*-contract.md`.

Columna **Auth**: `público` (sin token), `autenticado` (cualquier usuario logueado), `ADMIN` (rol `ADMIN`).

> **Regla por defecto: todo requiere JWT.** `SecurityConfig` deniega por defecto (`anyRequest().authenticated()`) y solo abre como `público` una lista corta y explícita: `POST /auth/register|login|refresh-token|verify-email|forgot-password|reset-password`, `POST /webhooks/**`, `GET /tracking/**`, `POST /coupons/validate`, `GET /templates/*` (un único segmento — la plantilla publicada por slug), más Actuator/Swagger/estáticos. **Esto incluye el catálogo**: `GET /categories` y `GET /products` no están en esa lista, así que hoy requieren un usuario autenticado igual que cualquier otro endpoint — no son públicos, a pesar de ser lecturas de catálogo. Ten esto en cuenta si `front` necesita navegar el catálogo sin login.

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

## Catalog (`CategoryController`, `ProductController`, `InventoryController`)

| Método | Ruta | Auth | Descripción |
|---|---|---|---|
| GET | `/categories` | autenticado | Lista categorías |
| GET | `/categories/{id}` | autenticado | Detalle de categoría |
| POST | `/categories` | autenticado | Crea categoría |
| PUT | `/categories/{id}` | autenticado | Edita categoría |
| DELETE | `/categories/{id}` | autenticado | Elimina categoría |
| GET | `/categories/{id}/children` | autenticado | Subcategorías directas |
| POST | `/categories/{id}/move` | autenticado | Mueve una categoría en la jerarquía |
| GET | `/products` | autenticado | Lista/búsqueda de productos (filtros, paginación) |
| GET | `/products/{id}` | autenticado | Detalle de producto |
| GET | `/products/{id}/availability` | autenticado | Disponibilidad/stock del producto |
| POST | `/products` | ADMIN | Crea producto |
| PUT | `/products/{id}` | ADMIN | Edita producto |
| PATCH | `/products/{id}/status` | ADMIN | Cambia estado (`DRAFT`/`PUBLISHED`/`ARCHIVED`) |
| DELETE | `/products/{id}` | ADMIN | Elimina producto |
| POST | `/products/{id}/variants` | ADMIN | Crea variante |
| GET | `/products/{id}/variants` | autenticado | Lista variantes |
| PATCH | `/products/{id}/price` | ADMIN | Cambia precio |
| GET | `/inventory/{variantId}` | autenticado | Stock de una variante |
| POST | `/inventory/{variantId}/adjust` | ADMIN | Ajusta stock |
| GET | `/inventory/low-stock` | ADMIN | Variantes con stock bajo |

> `CategoryController` no lleva `@AdminOnly` ni `@PreAuthorize` propios — las rutas de escritura (`POST`/`PUT`/`DELETE`/`move`) solo están protegidas por la regla genérica de `SecurityConfig` (JWT válido), **sin restricción de rol**. Cualquier usuario autenticado, incluido un `CUSTOMER`, puede hoy crear/editar/mover/borrar categorías. A diferencia de `ProductController`, que sí exige `ADMIN` explícitamente en sus mutaciones. Si esto no es intencional, es lo primero a corregir antes de exponer el módulo.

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
| PATCH | `/admin/orders/{id}/status` | ADMIN | Cambia el estado de un pedido |
| POST | `/admin/orders/{id}/shipment` | ADMIN | Registra/actualiza el envío |

> `/orders/{id}/shipment/webhook` no cae bajo el `POST /webhooks/**` público de `SecurityConfig` (es una ruta distinta), así que hoy exige un JWT de usuario como cualquier otro endpoint — el propio código señala esto como pendiente: un webhook de un proveedor de envíos externo no puede autenticarse con el login de un cliente, necesita su propio mecanismo (firma/secreto compartido). No usarlo en producción tal cual sin revisar `OrderController` primero.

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
- **IDs**: la mayoría de entidades usan `UUID`, no enteros autoincrementales (excepción notable: el objeto `user` embebido en la respuesta de login usa un `id` numérico de ejemplo en la documentación — comprobar el contrato real de `users-contract.md`).
- **Versionado**: toda la API vive bajo `/api/v1` (context-path fijo en `server.servlet.context-path`).

Para los esquemas exactos de request/response de cada endpoint, la fuente de verdad es Swagger UI en caliente o `specs/002-backend-ecommerce/contracts/<módulo>-contract.md`.
