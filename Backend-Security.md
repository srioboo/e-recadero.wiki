# Backend Security — JWT & RBAC

La seguridad vive centralizada en `shared/security/` y `shared/config/` (`SecurityConfig`, `JwtAuthenticationConverter`) — ningún módulo de dominio implementa su propia autenticación.

## Autenticación: JWT

La API usa tokens **JWT** (no sesiones). El flujo:

1. **Registro** — `POST /auth/register` crea el usuario y envía un email de verificación.
2. **Verificación de email** — `POST /auth/verify-email` consume el token enviado por email.
3. **Login** — `POST /auth/login` con `email`/`password` devuelve:
   ```json
   {
     "access_token": "eyJhbGciOiJIUzI1NiIs...",
     "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
     "expires_in": 900,
     "user": { "id": 1, "email": "jane@example.com", "username": "jane" }
   }
   ```
   - `access_token`: expira en **15 minutos** (900s).
   - `refresh_token`: expira en **7 días** (604800s).
4. **Llamadas autenticadas** — cabecera `Authorization: Bearer <access_token>`.
5. **Refresco** — `POST /auth/refresh-token` con el `refresh_token` devuelve un nuevo `access_token` (y normalmente un `refresh_token` rotado).
6. **Logout** — `POST /auth/logout` invalida el `refresh_token` en el servidor. Los `access_token` son JWT sin estado: simplemente expiran solos, no se pueden revocar antes de sus 15 minutos.

### Endpoints públicos (sin token)

- `POST /auth/register`, `/auth/login`, `/auth/refresh-token`, `/auth/verify-email`, `/auth/forgot-password`, `/auth/reset-password`
- `GET /tracking/**` (seguimiento de envío por número, sin login)
- `GET /templates/*` (una plantilla publicada, por slug)
- `POST /coupons/validate`
- Lecturas del catálogo: `GET /categories/**`, `GET /products/**`, `GET /inventory/*` (salvo `/inventory/low-stock`, que sigue exigiendo `ADMIN`) — navegar el catálogo no requiere login; solo sus mutaciones lo requieren. Esto incluye `GET /products/{id}/seo-meta` y `GET /categories/{id}/seo-meta` (añadidos en `specs/004-admin-store-management`): el patrón `permitAll` de `/products/*` solo cubre un segmento de ruta, así que estas rutas de dos segmentos necesitaron su propia entrada explícita en `SecurityConfig` — si se hubiera asumido que heredaban el patrón existente, habrían quedado bloqueadas pese a no tener `@AdminOnly` en el método `GET`.

Todo lo demás bajo `/api/v1/` requiere JWT válido (configurado en `SecurityConfig`, que deniega por defecto con `anyRequest().authenticated()` y solo abre la lista de arriba).

### Claims del token

```json
{
  "sub": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "roles": ["CUSTOMER"],
  "iat": 1715425200,
  "exp": 1715428800,
  "aud": "recadero-api"
}
```

`JwtAuthenticationConverter` convierte cada nombre de rol del claim `roles` en un `GrantedAuthority` con el prefijo `ROLE_` añadido (p. ej. `ADMIN` → `ROLE_ADMIN`), que es el prefijo que Spring Security espera por defecto para `hasRole('ADMIN')`/`@AdminOnly`. El comentario del `RBAC_GUIDE.md` sobre "prefijo vacío" describe una configuración alternativa que el código no aplica realmente — no la sigas al escribir tests u otros clientes que construyan un `GrantedAuthority` a mano (usa `ROLE_ADMIN`, no `ADMIN`).

### Configuración por entorno

| | dev/test | prod |
|---|---|---|
| `jwt.secret` | valor de ejemplo hardcodeado en `application.yml`/`application-test.yml` | **obligatorio** vía `JWT_SECRET`; si falta, la app no arranca (nunca hay fallback a un secreto de repo) |
| `jwt.issuer` | `http://localhost:8080` | `JWT_ISSUER` |
| CORS (`allowed-origins`) | `http://localhost:3000,http://localhost:3001` | **obligatorio** vía `ALLOWED_ORIGINS`; sin fallback a `localhost` — un valor no definido debe fallar de forma ruidosa, no aceptar cualquier origen |

## Autorización: RBAC

### Roles (`UserRole`)

| Rol | Nivel | Uso típico |
|---|---|---|
| `CUSTOMER` | Básico | Navegar catálogo, carrito, crear pedidos, ver su propio perfil/historial |
| `VENDOR` | Medio | Gestionar productos, variantes, inventario; ver analítica de ventas |
| `SUPPORT` | Medio | Atención al cliente: modificar pedidos, procesar reembolsos |
| `ANALYST` | Medio-alto | Solo lectura de analítica y métricas de negocio |
| `ADMIN` | Máximo | Acceso total: todos los módulos, usuarios y configuración |

No existe un login separado para administradores: `ADMIN` es simplemente un rol más sobre la misma cuenta de usuario. Todo lo que cuelga de `/api/v1/admin/**` exige el rol `ADMIN`, tanto a nivel de `SecurityConfig` (`.requestMatchers("/admin/**").hasRole("ADMIN")`) como de método (`@AdminOnly` en el controlador).

**Guarda de último ADMIN**: `DELETE /admin/users/{id}/roles/ADMIN` no permite dejar el sistema sin ningún `ADMIN` — responde `409`/`LAST_ADMIN` si ese usuario es el último que tiene el rol (`UserRoleService.revokeRole`, ver [[Backend API Reference]]). Es una comprobación del propio backend, no delegada a ningún cliente — un `admin` sin esta pantalla seguiría protegido igual.

### Cómo se protege un endpoint

Tres formas equivalentes, usadas indistintamente según el caso:

```java
@AdminOnly                                          // anotación de conveniencia
@PreAuthorize(PermissionConstants.IS_ADMIN)          // constante, evita strings mágicos
@PreAuthorize("securityExpressions.isAdmin()")       // función SpEL custom
```

Anotaciones disponibles en `shared/security/`: `@AdminOnly`, `@CustomerOnly`, `@Authenticated`.

Funciones SpEL custom (bean `securityExpressions`, registrado por `SecurityExpressionRoot`) para casos más finos que un simple rol:

- `isOwner(#userId)` — dueño del recurso, con excepción para admin.
- `isOwnerStrict(#userId)` — propiedad estricta, **sin** bypass de admin (para operaciones sensibles tipo borrar la cuenta propia).
- `isAdminOrOwner(#userId)` — admin ve cualquier recurso; el resto solo el suyo.
- `hasAnyRole(...)` / `hasAllRoles(...)` — combinaciones de rol.
- `getCurrentUserId()` — UUID del usuario autenticado.

El usuario autenticado se inyecta en los controladores con `@AuthenticationPrincipal SecurityUser user`, que expone `getUserId()`, `getEmail()`, `getRoles()`, `hasRole(...)`.

Guía completa con más patrones y ejemplos: `back/src/main/java/org/sirantar/recadero/shared/security/RBAC_GUIDE.md`.

## Endpoints admin por módulo

| Módulo | Rutas `@AdminOnly` |
|---|---|
| catalog | crear/editar/archivar producto, gestionar variantes y precio, ajustar inventario, ver stock bajo |
| users | `/admin/users/**` (listar, ver, cambiar estado, gestionar roles) |
| orders | `/admin/orders/**` (listar todos, cambiar estado, registrar envío) |
| promotions | `/promotions/**` (CRUD de promociones/reglas/cupones, analítica, uso) |
| templates | `/templates` (CRUD, publicar/despublicar, bloques, versiones) — salvo la vista pública por slug |

Ver el detalle completo de rutas en [[Backend API Reference]].
