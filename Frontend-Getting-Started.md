# Frontend Getting Started (`front`)

## Requisitos

- Node.js ≥ 18
- El backend (`back/`) corriendo en `http://localhost:8080/api/v1` — ver [[Backend Getting Started]]. `front` necesita el backend arriba para renderizar cualquier página de catálogo (no hay datos mockeados).

## Arrancar en local

Desde `front/`:

```bash
npm install
npm run dev          # http://localhost:3001
```

Otros scripts:

```bash
npm run build        # build de producción
npm run preview      # sirve el build
npm run check        # tsc --noEmit
npm test             # vitest
npx vitest run <path>        # un solo archivo de test
npm run test:e2e     # playwright
```

## Variables de entorno

| Variable | Default si falta | Uso |
|---|---|---|
| `API_BASE_URL` | `http://localhost:8080/api/v1` | Base de las llamadas a Catalog (`fetchCategories`, `fetchProducts`, ...) |
| `PUBLIC_API_BASE_URL` | `http://localhost:8080/api` | Base de las llamadas a Templates (sin segmento `/v1`, ver `templates-contract.md`) |

Ambas tienen un valor por defecto razonable para desarrollo local, así que `front` arranca sin un `.env` si el backend está en el puerto estándar.

## Comprobar que funciona

1. Con el backend arriba y al menos una categoría/producto seedeado, abre `http://localhost:3001/catalog`.
2. Si ves "No products found" con el backend realmente teniendo productos, antes de sospechar de `front`, revisa [[Frontend Architecture]] — hay más de un bug conocido de forma de paginación/nombres de campo que puede producir exactamente ese síntoma.

## Siguiente lectura

- [[Frontend Architecture]] para entender `src/lib/api.ts`, las plantillas y los gotchas de forma de datos.
- [[Frontend Overview]] para el alcance funcional actual.
