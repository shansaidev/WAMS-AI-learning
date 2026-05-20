# WAMS Platform — Java Backend
## Warranty & AMC Management System · Spring Boot 3.5 · Java 25

### Project
Multi-module Maven monorepo. Each module is an independent Spring Boot microservice.
Active service this week: `wams-claims-service` (port 8081).

### Module map
```
wams-platform/
├── wams-claims-service/    port 8081  — warranty claims lifecycle
├── wams-customer-service/  port 8082  — customer registration & profiles
├── wams-provider-service/  port 8083  — service provider management
└── wams-api-gateway/       port 8080  — Spring Cloud Gateway
```

### Build & run
```bash
# Build single service (always run from service root, not monorepo root)
cd wams-claims-service && mvn clean package -DskipTests

# Run locally
mvn spring-boot:run -Dspring-boot.run.profiles=dev

# Run all services via Docker
docker-compose up -d

# Tests
mvn test                          # unit tests only
mvn verify                        # unit + integration (Testcontainers spins up PostgreSQL)
mvn test -Dtest=ClaimServiceTest  # single test class
```

### Architecture rules — always follow these
- **Layered package structure per service:** `domain` → `application` → `infrastructure` → `api`
- `domain/model/` contains JPA entities and enums only — no Spring annotations except `@Entity`
- `application/service/` contains `@Service` beans — no HTTP or JPA imports here
- `application/dto/` uses Java records for all request/response objects
- `infrastructure/` owns all external calls: DB config, WebClient (AI gateway), messaging
- `api/` contains only `@RestController` — no business logic, delegates to service layer
- Never import from `api` layer into `application` or `domain` layers

### Technology decisions — never change without discussion
- **Java 25 virtual threads** — enabled via `spring.threads.virtual.enabled=true`. Use for all I/O.
- **Flyway** owns all DDL. Never set `spring.jpa.hibernate.ddl-auto` to anything other than `validate`.
- **HikariCP** — pool size 20, idle 5. Do not change without load testing justification.
- **Resilience4j** circuit breaker wraps every call to Python AI services.
- **WebClient** (not RestTemplate) for all HTTP client calls to Python services.
- **Spring Data JPA** with `@Repository` interfaces only — no custom JDBC unless query is unreachable via JPQL.
- **Records** for all DTOs. No Lombok on DTOs. Lombok `@Data @Builder` allowed on JPA entities only.
- **Bean Validation** on all request DTOs. Annotations on record components.

### Database
- PostgreSQL 16 via Docker (`localhost:5432`, db: `wams_db`, user: `wams`, pass: `wams_secret`)
- Schema owned by Flyway migrations in `src/main/resources/db/migration/`
- Naming convention: `snake_case` tables and columns, `V{n}__{description}.sql` files
- Python AI services have **read-only access** via PostgreSQL views only — never grant INSERT/UPDATE to Python

### Python AI services — how to call them
```java
// Always use AiGateway — never call Python services directly from controller or service
// Circuit breaker name matches application.yml resilience4j config
@CircuitBreaker(name = "rag-service", fallbackMethod = "eligibilityFallback")
public Mono<AiEligibilityResult> checkEligibilityAsync(...) { ... }

// Fallback always returns requires_human_review=true, never hard-rejects
// Python service URLs from env: AI_RAG_SERVICE_URL, AI_AGENT_SERVICE_URL
```

### Coding conventions
- **Naming:** `PascalCase` classes, `camelCase` methods/fields, `UPPER_SNAKE_CASE` constants, `snake_case` DB
- **Packages:** `com.wams.{service-name}.{layer}` e.g. `com.wams.claims.domain.model`
- **Exception handling:** domain exceptions in `domain/exception/`, caught in `GlobalExceptionHandler` only
- **Logging:** `@Slf4j` (Lombok). DEBUG in dev, WARN in prod for Hibernate SQL
- **Transactions:** `@Transactional` on service methods. `readOnly=true` on all query methods.
- **Audit log:** every claim status change writes a row to `claim_audit_log`. Never update existing rows.
- **No System.out.println** — always use `log.info/debug/warn/error`

### Test conventions
- Unit tests: `src/test/java/...` with `@ExtendWith(MockitoExtension.class)`
- Integration tests: suffix `IT` e.g. `ClaimControllerIT` — uses `@SpringBootTest` + Testcontainers PostgreSQL
- Test data: use fixed UUIDs from `TestData.java` constants — never random UUIDs in tests
- Assertion library: AssertJ (`assertThat(...)`) — never JUnit `assertEquals`

### WAMS domain language — use these exact terms
| Use | Never use |
|-----|-----------|
| `claim` | ticket, request, case |
| `device` | product, appliance, item |
| `warranty` | guarantee, cover |
| `serviceProvider` | vendor, technician, partner |
| `fraudScore` | risk score, anomaly score |
| `eligibleFlag` | approved, valid |
| `claimNumber` | claim ID, reference |

### Current week focus (Week 1 — 19 May 2026)
Implementing: `wams-claims-service` — POST /api/v1/claims, GET /api/v1/claims/{id}, PATCH status.
AI integration: AiGateway calls wams-rag-service async after claim creation.
Do not implement provider dispatch or payment integration this week.

### Docs to reference
- `@docs/WAMS_Week1_Implementation_Spec.md` — full spec for current week
- `@docs/WAMS_Week1_Learning_Plan.md` — theory context
