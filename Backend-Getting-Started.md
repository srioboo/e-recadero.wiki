# Backend — Getting Started

## Requisitos

- **Java 21** ([Adoptium](https://adoptium.net/))
- **Docker** + Docker Compose (para Postgres, Redis y Kafka en local)
- Git

No hace falta instalar Gradle: el repo incluye el wrapper (`./gradlew`).

## 1. Levantar la infraestructura

Desde `back/`:

```bash
docker compose up -d
docker compose ps      # comprobar que postgres, redis, kafka y zookeeper están healthy
```

`compose.yaml` levanta:

| Servicio | Puerto | Credenciales (dev) |
|---|---|---|
| PostgreSQL 16 | `5432` | db `recadero`, user `recadero`, pass `recadero123` |
| Redis 7 | `6379` | pass `redis123` |
| Kafka | `9092` (host) / `29092` (interno) | — |
| Zookeeper | `2181` | — |

Estas credenciales están hardcodeadas en `compose.yaml` y en `application.yml`/`application-dev.yml` — son solo para desarrollo local, nunca se usan en producción (ver más abajo).

## 2. Arrancar la aplicación

```bash
./gradlew bootRun
```

Por defecto se activa el perfil `dev` (`spring.profiles.active: dev` en `application.yml`), que:

- Conecta contra el Postgres/Redis/Kafka locales de Docker Compose.
- Ejecuta las migraciones Flyway automáticamente al arrancar.
- Activa logging `DEBUG` para `org.sirantar.recadero`, Hibernate SQL, Spring Security y Spring Web.
- Habilita DevTools (restart/reload en caliente).

La API queda disponible en `http://localhost:8080/api/v1/`.

## 3. Explorar la API

- Swagger UI: `http://localhost:8080/api/v1/swagger-ui.html`
- OpenAPI JSON completo: `http://localhost:8080/api/v1/v3/api-docs`
- OpenAPI JSON por módulo: `http://localhost:8080/api/v1/v3/api-docs/{group}`, donde `{group}` es uno de `catalog`, `users`, `cart`, `orders`, `promotions`, `templates`, `admin`.

No se mantiene una colección de Postman a mano: se puede importar directamente la URL del OpenAPI JSON desde Postman (**Import → Link**) y se regenera siempre sincronizada con el código.

Ver [[Backend Security]] para el flujo de login/JWT necesario para llamar a los endpoints protegidos.

## Comandos de Gradle más usados

```bash
./gradlew bootRun                         # arrancar la app (localhost:8080, /api/v1)
./gradlew build                           # build completo con tests
./gradlew test                            # todos los tests
./gradlew test --tests "ClassName"        # una clase de test
./gradlew test --tests "ClassName.methodName"
./gradlew test --tests "*catalog*"        # tests de un módulo
./gradlew test --tests "*ApplicationModuleTest"   # tests que verifican los límites entre módulos
./gradlew checkstyle spotbugs             # análisis estático
./gradlew jacocoTestReport                # informe de cobertura (build/reports/jacoco)
./gradlew qualityGate                     # check + cobertura en un solo gate
./gradlew flywayInfo                      # estado de las migraciones
./gradlew flywayMigrate                   # aplicar migraciones pendientes manualmente
```

Los tests de integración no dependen de que Docker Compose esté levantado: usan **Testcontainers**, que arranca sus propias instancias efímeras de Postgres/Kafka.

## Perfiles de Spring

| Perfil | Cuándo se usa | Particularidades |
|---|---|---|
| `dev` (por defecto) | Desarrollo local | Credenciales fijas, logging verboso, `show-sql: true`, DevTools |
| `test` | `./gradlew test` | Datasource sobreescrito en tiempo de ejecución por Testcontainers |
| `prod` | Despliegue | **Todo** viene de variables de entorno (`DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD`, `REDIS_HOST`, `REDIS_PASSWORD`, `KAFKA_BROKERS`, `ALLOWED_ORIGINS`, `JWT_ISSUER`, `JWT_SECRET`, …); si falta alguna, la app **falla al arrancar** en vez de usar un valor por defecto inseguro (a propósito: evita firmar JWT con el secreto de ejemplo del repo o aceptar CORS de cualquier origen) |

## Problemas comunes

| Síntoma | Causa / solución |
|---|---|
| Puerto 8080 ocupado | `lsof -i :8080`, matar el proceso o cambiar `server.port` |
| `Connection refused` a Postgres | `docker compose ps` — si no está `healthy`, `docker compose up -d postgres` y revisar `docker compose logs postgres` |
| Falla una migración Flyway | Revisar el SQL en `src/main/resources/db/migration/`. En dev, `docker compose down -v` reinicia el volumen de datos desde cero |
| Error de visibilidad entre módulos al compilar/testear | Un módulo intenta acceder a un paquete no expuesto de otro. Revisar `allowedDependencies` en el `package-info.java` del módulo — ver [[Backend Architecture]] |
