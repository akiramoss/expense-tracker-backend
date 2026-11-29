# Expense Tracker API

Backend REST para gastos personales y compartidos (estilo Splitwise): usuarios con JWT, gastos,
grupos, división de gastos entre usuarios y cálculo de balances netos por grupo. Proyecto de portfolio.

## Stack
- Java 21, Spring Boot 3.3.5, Maven (wrapper `./mvnw`), Lombok
- Spring Web, Spring Data JPA, Spring Security, Bean Validation
- MySQL 8 (Docker); H2 disponible como dependencia
- JWT con jjwt 0.12.5; Swagger/OpenAPI con springdoc 2.5
- Tests: JUnit 5 + Mockito (spring-boot-starter-test)

## Estructura (paquete `com.akiramoss.expense_tracker`, por capas)
- `controller/` -> `AuthController`, `ExpenseController`, `ExpenseGroupController`, `BalanceController`
- `service/` -> lógica de negocio (`ExpenseService`, `ExpenseShareService`, `BalanceService`,
  `ExpenseGroupService`, `AuthService`, `UserService`)
- `repository/` -> Spring Data JPA
- `model/` -> entidades `User`, `Expense`, `ExpenseGroup`, `ExpenseShare`
- `dto/` -> `*RequestDTO`, `*ResponseDTO`, `BalanceDTO`, `ApiResponse<T>` {status, message, data}
- `mapper/ExpenseMapper` -> entidad <-> DTO
- `enums/` -> `ExpenseCategory`, `ExpenseType`, `PaymentMethod`
- `exception/` -> excepciones de dominio + `GlobalExceptionHandler` (`@RestControllerAdvice`, responde `ApiResponse<String>`)
- `config/` -> `SecurityConfig`, `JwtService`, `OpenAPIConfig`

## API (base `/api`)
- Auth: `POST /api/auth/register`, `POST /api/auth/login`
- Gastos: `POST /api/expenses`, `GET /api/expenses`, `GET /api/expenses/category`,
  `GET /api/expenses/user/{userId}`, `GET /api/expenses/group/{groupId}`, `POST /api/expenses/split`
- Grupos: `POST /api/groups`, `GET /api/groups`
- Balances: `GET /api/balances/group/{groupId}/net`
- Swagger UI: `/swagger-ui/index.html`

## Comandos
- Compilar y tests: `./mvnw clean verify`  (Windows: `.\mvnw clean verify`)
- Solo tests: `./mvnw test`  ·  un test: `./mvnw test -Dtest=BalanceServiceTest`
- Base de datos: `docker-compose up -d mysql` (MySQL en el puerto 3307 del host, base `expense_db`)
- Arrancar: `./mvnw spring-boot:run`
- Todo en Docker: `./mvnw clean package -DskipTests && docker-compose up --build`

## Entorno
- `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`
  (por defecto apuntan al MySQL local de Docker).
- `server.port=8081` en `application.properties`.

## Convenciones
- Arquitectura en capas controller -> service -> repository. Inyección por constructor con
  `@RequiredArgsConstructor` (Lombok); nunca `@Autowired` en campos.
- Importes con `BigDecimal`, nunca `double`.
- La API recibe y devuelve DTOs, nunca entidades; conversión en `mapper/`.
- Respuestas de error vía `GlobalExceptionHandler` con `ApiResponse`; lanzar excepciones de dominio
  en vez de construir errores en el controlador.
- Tests unitarios de servicios con Mockito, sin base de datos real.

## Problemas conocidos (no arreglar sin una rama y un plan)
- `JwtService` tiene el secreto JWT escrito en el código: debe venir de una variable de entorno
  (rama `critical/`).
- `SecurityConfig` usa `anyRequest().permitAll()`: ningún endpoint está protegido todavía.
- Puerto inconsistente: la app escucha en 8081, pero el README y `docker-compose.yml` (8080:8080)
  asumen 8080.
- `ddl-auto=update`: sin migraciones versionadas; valorar Flyway en un ADR.
- `ExpenseTrackerApplicationTests.contextLoads` arranca el contexto completo y necesita MySQL en marcha.

## Flujo de trabajo
- Funcionalidad nueva -> skill `feature-planning` (`docs/specs/`, `docs/architecture/`, `docs/adr/`)
  antes de escribir código.
- Una rama por cambio (`feature/`, `refactor/`, `critical/`, `docs/`) desde `master`; Conventional Commits.
- Antes de decir "hecho": `./mvnw clean verify` en verde; revisión con `code-reviewer`, y
  `security-reviewer` en cualquier cambio de auth/JWT/seguridad.
