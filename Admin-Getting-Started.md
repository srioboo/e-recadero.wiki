# Admin Getting Started (`admin`)

## Requisitos

- Node.js ≥ 18
- El backend (`back/`) corriendo en `http://localhost:8080/api/v1` — ver [[Backend Getting Started]].

## Arrancar en local

Desde `admin/`:

```bash
npm install
npm run dev          # http://localhost:3000
```

Otros scripts:

```bash
npm run build        # build de producción
npm run preview       # sirve el build
npm run check         # tsc --noEmit
npm test              # vitest (80 tests a fecha de 004-admin-store-management)
npx vitest run <path>         # un solo archivo de test
npm run test:e2e      # playwright (requiere el mock-backend de tests/e2e/support — no el backend real)
```

## Sin login todavía: cómo probar acciones de escritura

`admin` no tiene pantalla de login. El cliente de API (`src/lib/api.ts`, vía `src/lib/storage.ts`) lee el access token de `localStorage`, pero nada en la UI lo coloca ahí. Para probar cualquier acción que requiera `ADMIN` (crear/editar categoría, cambiar estado de un pedido, etc.) en local:

1. Obtén un `access_token` válido con rol `ADMIN` llamando directamente a `POST /auth/login` del backend (ver [[Backend Security]]).
2. Pégalo en `localStorage` desde la consola del navegador en `http://localhost:3000`:
   ```js
   localStorage.setItem('access_token', '<tu-token>');
   ```

> **Nota conocida**: a fecha de `004-admin-store-management`, `POST /auth/register` y `POST /auth/login` devuelven `500` para cualquier usuario — hay un bug real en el módulo `users` (columna `notification_preferences` mapeada como `string` en JPA cuando la columna real es `jsonb`; ver [[Backend Architecture]]/`research.md` Decisión 8 de esa feature). Hasta que se corrija, no hay forma de obtener un JWT real a través del flujo normal de login; las pantallas de Orders/Promotions/Users de `admin` solo se pudieron verificar en vivo hasta el punto de confirmar que devuelven `401` sin token y manejan el error con gracia, no que el round-trip de datos reales funcione.

## Lo que sí se puede verificar sin login

Las lecturas de Catalog son públicas (igual que en `front`), así que `/catalog/categories` y `/catalog/products` renderizan datos reales del backend sin necesidad de ningún token.

## Siguiente lectura

- [[Admin Overview]] para el alcance funcional.
- [[Admin Architecture]] para la estructura de pantallas y las convenciones de la capa de API.
