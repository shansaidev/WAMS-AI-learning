# WAMS Week 1 — Implementation Specification
## 23–29 May 2026 · Fresh Start · Both Java + Python Projects

> **Purpose:** This document is your engineering blueprint for Week 1.
> You start both the Java WAMS platform and the Python AI layer from absolute zero.
> Every file, every class, every table, every status check is listed here.
> Follow this alongside the Study Plan. Theory from Sasmita → implement here immediately.

---

## Document Conventions

```
✅ DONE         — implemented and verified
🔨 IN PROGRESS  — started, not yet verified
🔴 NOT STARTED  — not touched yet
⚠️  BLOCKED      — waiting on dependency
```

---

## Week 1 Deliverables — High Level

| # | Deliverable | Type | Target Day | Status |
|---|-------------|------|------------|--------|
| D1 | WAMS Java monorepo scaffold (Spring Boot 3.5 + Java 25) | Java | Sat 23 May | 🔴 |
| D2 | PostgreSQL schema: customers, devices, warranties, claims | SQL | Sat 23 May | 🔴 |
| D3 | Java ClaimsService: domain model + repository layer | Java | Sun–Mon | 🔴 |
| D4 | Java REST API: POST /claims, GET /claims/{id} | Java | Tue | 🔴 |
| D5 | Python wams-rag-service: FastAPI scaffold + health | Python | Thu | 🔴 |
| D6 | Python wams-rag-service: warranty RAG chain working | Python | Thu | 🔴 |
| D7 | Neo4j Aura: WAMS knowledge graph 20 nodes | Graph DB | Fri | 🔴 |
| D8 | docker-compose: Java + Python + PostgreSQL + ChromaDB | DevOps | Fri | 🔴 |

---

## C4 Architecture Diagrams

### C4 Level 1 — System Context

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        C4 Level 1: System Context                       │
└─────────────────────────────────────────────────────────────────────────┘

         ┌──────────────┐           ┌──────────────┐
         │   Customer   │           │  Field Tech  │
         │  (End User)  │           │  (Engineer)  │
         └──────┬───────┘           └──────┬───────┘
                │ files claim              │ updates job
                ▼                          ▼
      ┌─────────────────────────────────────────────────┐
      │                                                 │
      │            WAMS Platform                        │
      │   (Warranty & AMC Management System)            │
      │                                                 │
      │  • Warranty registration & eligibility         │
      │  • Claim processing & approval                 │
      │  • AMC subscription management                 │
      │  • Service provider dispatch                   │
      │  • AI-powered decision assistance              │
      │                                                 │
      └─────────────┬────────────────┬─────────────────┘
                    │                │
          ┌─────────▼──────┐  ┌──────▼──────────┐
          │  Payment       │  │  Notification   │
          │  Gateway       │  │  Service        │
          │  (Razorpay)    │  │  (SMS/Email)    │
          └────────────────┘  └─────────────────┘

         ┌──────────────┐           ┌──────────────┐
         │   OEM Brand  │           │  Ops Admin   │
         │  (Samsung,   │           │  (Internal   │
         │   LG, Voltas)│           │   Team)      │
         └──────────────┘           └──────────────┘
```

---

### C4 Level 2 — Container Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      C4 Level 2: Container Diagram                          │
│                    WAMS Platform — Week 1 Scope (bold)                      │
└─────────────────────────────────────────────────────────────────────────────┘

  CUSTOMER                    ┌─────────────────────────────────────────────────┐
  BROWSER ──────────────────► │  API Gateway  [Java / Spring Cloud Gateway]     │
                              │  Port: 8080                                     │
                              └──────┬──────────────────┬───────────────────────┘
                                     │                  │
           ┌─────────────────────────▼──┐    ┌──────────▼──────────────────────┐
           │  ★ Claims Service           │    │  Customer Service               │
           │  [Java 25 / Spring Boot 3.5]│    │  [Java 25 / Spring Boot 3.5]   │
           │  Port: 8081                │    │  Port: 8082                     │
           │                            │    │  (scaffold only Week 1)         │
           │  • POST /api/claims        │    └──────────────────────────────────┘
           │  • GET  /api/claims/{id}   │
           │  • PUT  /api/claims/{id}/  │    ┌─────────────────────────────────┐
           │         status             │    │  Provider Service               │
           │                            │    │  [Java 25 / Spring Boot 3.5]   │
           └──────┬─────────────────────┘    │  Port: 8083                     │
                  │                          │  (scaffold only Week 1)         │
                  │ JDBC                     └─────────────────────────────────┘
                  ▼
     ┌────────────────────────┐    ┌─────────────────────────────────────────┐
     │  ★ PostgreSQL 16        │    │  ★ wams-rag-service                     │
     │  Port: 5432             │    │  [Python 3.12 / FastAPI]               │
     │                         │    │  Port: 8001                             │
     │  wams_db:               │    │                                         │
     │  • customers            │    │  • POST /query (warranty RAG)           │
     │  • devices              │    │  • POST /debug/retrieve                 │
     │  • warranties           │◄───│  • GET  /health                        │
     │  • warranty_clauses     │    │                                         │
     │  • claims               │    │  LangChain LCEL chain                   │
     │  • claim_audit_log      │    │  ChromaDB vector store                  │
     │  • service_providers    │    └───────────────────┬─────────────────────┘
     └────────────────────────┘                         │
                                                         ▼
                              ┌─────────────────────────────────────────────┐
                              │  ★ ChromaDB                                  │
                              │  Port: 8000 (embedded in wams-rag-service)  │
                              │  Stores: warranty clause embeddings          │
                              └─────────────────────────────────────────────┘

                              ┌─────────────────────────────────────────────┐
                              │  ★ Neo4j Aura (cloud)                        │
                              │  WAMS Knowledge Graph                        │
                              │  Nodes: Customer, Device, Warranty,          │
                              │         WarrantyClause, ServiceProvider      │
                              └─────────────────────────────────────────────┘

  ★ = Week 1 deliverable     (greyed services = scaffold only this week)
```

---

### C4 Level 3 — Component: Claims Service

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  C4 Level 3: ClaimsService Components                       │
└─────────────────────────────────────────────────────────────────────────────┘

  REST Client (Java / curl / Postman)
        │
        ▼
  ┌─────────────────────────────────────────────────────────────────────────┐
  │                         ClaimsService  [:8081]                          │
  │                                                                         │
  │  ┌─────────────────┐    ┌─────────────────┐    ┌──────────────────┐   │
  │  │  ClaimController │    │  ClaimService   │    │  ClaimRepository │   │
  │  │  (@RestController│───►│  (@Service)     │───►│  (JpaRepository) │   │
  │  │  /api/claims)   │    │                 │    │                  │   │
  │  └─────────────────┘    │  • createClaim  │    │  • save()        │   │
  │                          │  • getClaim     │    │  • findById()    │   │
  │  ┌─────────────────┐    │  • updateStatus │    │  • findByStatus  │   │
  │  │  ClaimValidator  │    │  • validateClaim│    └──────────────────┘   │
  │  │  (@Component)   │◄───│                 │                            │
  │  │                 │    └────────┬────────┘           │                │
  │  │  • warrantyCheck│             │                     │ JDBC           │
  │  │  • fraudCheck   │             │ REST                ▼                │
  │  └─────────────────┘             │         ┌──────────────────────┐    │
  │                                  │         │  PostgreSQL wams_db   │    │
  │  ┌─────────────────┐             │         │  (claims table)      │    │
  │  │  AiGateway      │◄────────────┘         └──────────────────────┘    │
  │  │  (@Component)   │                                                    │
  │  │                 │  HTTP POST                                          │
  │  │  calls wams-rag │─────────────────────────────►wams-rag-service      │
  │  │  service        │                                  [:8001]           │
  │  └─────────────────┘                                                    │
  │                                                                         │
  │  ┌─────────────────────────────────────────────────────────────────┐   │
  │  │  Domain Model                                                   │   │
  │  │  Claim · ClaimStatus · ClaimType · Device · Customer            │   │
  │  └─────────────────────────────────────────────────────────────────┘   │
  └─────────────────────────────────────────────────────────────────────────┘
```

---

### C4 Level 3 — Component: wams-rag-service

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  C4 Level 3: wams-rag-service Components                    │
└─────────────────────────────────────────────────────────────────────────────┘

  Java ClaimsService (REST client)
        │  POST /query
        ▼
  ┌─────────────────────────────────────────────────────────────────────────┐
  │                      wams-rag-service  [:8001]                          │
  │                                                                         │
  │  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐  │
  │  │  FastAPI Router   │    │  RagChain        │    │  VectorStore     │  │
  │  │                  │───►│  (LCEL pipeline) │───►│  (ChromaDB)      │  │
  │  │  POST /query     │    │                  │    │                  │  │
  │  │  POST /debug/    │    │  • retriever     │    │  • similarity    │  │
  │  │       retrieve   │    │  • prompt_tmpl   │    │    search k=4    │  │
  │  │  GET  /health    │    │  • llm (Claude)  │    │  • persist to    │  │
  │  └──────────────────┘    │  • output_parser │    │    ./data/chroma │  │
  │                          └────────┬─────────┘    └──────────────────┘  │
  │  ┌──────────────────┐             │                                     │
  │  │  Pydantic Models │             │ HTTPS                               │
  │  │                  │             ▼                                     │
  │  │  WarrantyQuery   │    ┌──────────────────┐                          │
  │  │  Request         │    │  Anthropic API   │                          │
  │  │                  │    │  claude-sonnet-4 │                          │
  │  │  WarrantyQuery   │    └──────────────────┘                          │
  │  │  Response        │                                                   │
  │  │                  │    ┌──────────────────┐                          │
  │  │  {eligible,      │    │  DocumentLoader  │                          │
  │  │   clause_ref,    │    │  (startup)       │                          │
  │  │   confidence,    │    │                  │                          │
  │  │   source_snippet}│    │  PyPDFLoader +   │                          │
  │  └──────────────────┘    │  TextSplitter    │                          │
  │                          └──────────────────┘                          │
  └─────────────────────────────────────────────────────────────────────────┘
```

---

### C4 Level 4 — Key Classes and Models

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        C4 Level 4: Class Design                             │
└─────────────────────────────────────────────────────────────────────────────┘

JAVA — Domain Model

  ┌──────────────────────────────┐
  │  Claim  (@Entity)            │
  ├──────────────────────────────┤
  │ - id: UUID                   │         ┌──────────────────────┐
  │ - claimNumber: String        │         │  ClaimStatus (enum)  │
  │ - customerId: UUID           │         ├──────────────────────┤
  │ - deviceSerialNumber: String │         │  SUBMITTED           │
  │ - claimType: ClaimType       │────────►│  UNDER_REVIEW        │
  │ - status: ClaimStatus        │         │  ELIGIBLE            │
  │ - issueDescription: String   │         │  INELIGIBLE          │
  │ - claimAmountInr: BigDecimal │         │  APPROVED            │
  │ - fraudScore: Double         │         │  REJECTED            │
  │ - eligibleFlag: Boolean      │         │  PENDING_HUMAN       │
  │ - evidenceDocUrl: String     │         └──────────────────────┘
  │ - createdAt: Instant         │
  │ - updatedAt: Instant         │         ┌──────────────────────┐
  │ - processedBy: String        │         │  ClaimType (enum)    │
  └──────────────────────────────┘         ├──────────────────────┤
                                           │  WARRANTY_REPAIR     │
  ┌──────────────────────────────┐         │  WARRANTY_REPLACEMENT│
  │  Device  (@Entity)           │         │  AMC_SERVICE         │
  ├──────────────────────────────┤         │  SPARE_PARTS         │
  │ - serialNumber: String (PK)  │         └──────────────────────┘
  │ - model: String              │
  │ - brand: Brand (enum)        │  ┌──────────────────────────────┐
  │ - category: Category (enum)  │  │  Customer  (@Entity)         │
  │ - purchaseDate: LocalDate    │  ├──────────────────────────────┤
  │ - customerId: UUID           │  │ - id: UUID                   │
  │ - warrantyId: UUID           │  │ - name: String               │
  └──────────────────────────────┘  │ - phone: String              │
                                    │ - email: String              │
  ┌──────────────────────────────┐  │ - preferredLanguage: String  │
  │  Warranty  (@Entity)         │  │ - region: String             │
  ├──────────────────────────────┤  │ - state: String              │
  │ - id: UUID                   │  └──────────────────────────────┘
  │ - deviceSerialNumber: String │
  │ - warrantyType: String       │  ┌──────────────────────────────┐
  │ - startDate: LocalDate       │  │  ClaimAuditLog  (@Entity)    │
  │ - endDate: LocalDate         │  ├──────────────────────────────┤
  │ - compressorEndDate: LocalDate│  │ - id: UUID                   │
  │ - motorEndDate: LocalDate    │  │ - claimId: UUID              │
  │ - status: String             │  │ - action: String             │
  │ - documentsUrl: String       │  │ - performedBy: String        │
  └──────────────────────────────┘  │ - previousStatus: String     │
                                    │ - newStatus: String          │
                                    │ - notes: String              │
                                    │ - timestamp: Instant         │
                                    └──────────────────────────────┘

PYTHON — Pydantic Models

  ┌──────────────────────────────┐   ┌──────────────────────────────┐
  │  WarrantyQueryRequest        │   │  WarrantyQueryResponse       │
  │  (BaseModel)                 │   │  (BaseModel)                 │
  ├──────────────────────────────┤   ├──────────────────────────────┤
  │ + query: str                 │   │ + answer: str                │
  │ + product_category: str|None │   │ + eligible: bool|None        │
  │ + region: str|None           │   │ + clause_ref: str            │
  │ + language: str = "en"       │   │ + warranty_doc_page: int|None│
  └──────────────────────────────┘   │ + confidence: float (0–1)    │
                                     │ + source_snippet: str        │
  ┌──────────────────────────────┐   │ + requires_human_review: bool│
  │  ClaimEligibilityRequest     │   └──────────────────────────────┘
  │  (BaseModel) — Week 2+       │
  ├──────────────────────────────┤
  │ + claim_id: str              │
  │ + product: str               │
  │ + purchase_date: str         │
  │ + issue: str                 │
  │ + region: str                │
  └──────────────────────────────┘
```

---

## Project 1 — Java WAMS Platform

### Repository Structure

```
wams-platform/                          ← git root
├── .github/
│   └── workflows/
│       └── ci.yml                      ← GitHub Actions (Week 4)
├── docker-compose.yml                  ← all services + DBs
├── docker-compose-dev.yml              ← dev overrides
├── .env.example
├── README.md
│
├── wams-claims-service/                ← ★ Week 1 primary Java service
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/com/wams/claims/
│       │   │   ├── WamsClaimsApplication.java
│       │   │   ├── domain/
│       │   │   │   ├── model/
│       │   │   │   │   ├── Claim.java
│       │   │   │   │   ├── ClaimStatus.java
│       │   │   │   │   ├── ClaimType.java
│       │   │   │   │   ├── Customer.java
│       │   │   │   │   ├── Device.java
│       │   │   │   │   ├── Warranty.java
│       │   │   │   │   └── ClaimAuditLog.java
│       │   │   │   └── repository/
│       │   │   │       ├── ClaimRepository.java
│       │   │   │       ├── CustomerRepository.java
│       │   │   │       ├── DeviceRepository.java
│       │   │   │       └── WarrantyRepository.java
│       │   │   ├── application/
│       │   │   │   ├── service/
│       │   │   │   │   ├── ClaimService.java
│       │   │   │   │   └── ClaimValidator.java
│       │   │   │   └── dto/
│       │   │   │       ├── CreateClaimRequest.java
│       │   │   │       ├── ClaimResponse.java
│       │   │   │       └── ClaimStatusUpdateRequest.java
│       │   │   ├── infrastructure/
│       │   │   │   ├── ai/
│       │   │   │   │   └── AiGateway.java      ← calls wams-rag-service
│       │   │   │   └── config/
│       │   │   │       ├── JpaConfig.java
│       │   │   │       └── WebClientConfig.java
│       │   │   └── api/
│       │   │       ├── ClaimController.java
│       │   │       └── GlobalExceptionHandler.java
│       │   └── resources/
│       │       ├── application.yml
│       │       ├── application-dev.yml
│       │       └── db/migration/
│       │           ├── V1__create_customers.sql
│       │           ├── V2__create_devices.sql
│       │           ├── V3__create_warranties.sql
│       │           ├── V4__create_claims.sql
│       │           └── V5__create_audit_log.sql
│       └── test/
│           └── java/com/wams/claims/
│               ├── domain/
│               │   └── ClaimValidatorTest.java
│               └── api/
│                   └── ClaimControllerTest.java
│
├── wams-customer-service/              ← scaffold only Week 1
│   ├── Dockerfile
│   └── pom.xml
│
├── wams-provider-service/              ← scaffold only Week 1
│   ├── Dockerfile
│   └── pom.xml
│
└── wams-api-gateway/                   ← scaffold only Week 1
    ├── Dockerfile
    └── pom.xml
```

---

### pom.xml — Claims Service

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.0</version>
    </parent>

    <groupId>com.wams</groupId>
    <artifactId>wams-claims-service</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>25</java.version>
        <spring-cloud.version>2025.0.0</spring-cloud.version>
    </properties>

    <dependencies>
        <!-- Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Data -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>

        <!-- Flyway migrations -->
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
        </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-database-postgresql</artifactId>
        </dependency>

        <!-- Validation -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <!-- WebClient (to call Python AI services) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webflux</artifactId>
        </dependency>

        <!-- Resilience4j -->
        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-spring-boot3</artifactId>
            <version>2.2.0</version>
        </dependency>

        <!-- Actuator -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <!-- Micrometer Prometheus -->
        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-registry-prometheus</artifactId>
        </dependency>

        <!-- Lombok -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>

        <!-- Test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>postgresql</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>io.rest-assured</groupId>
            <artifactId>rest-assured</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

---

### PostgreSQL Schema — Flyway Migrations

**V1__create_customers.sql**
```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE customers (
    id                  UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name                VARCHAR(200)    NOT NULL,
    phone               VARCHAR(15)     NOT NULL UNIQUE,
    email               VARCHAR(255),
    preferred_language  VARCHAR(20)     NOT NULL DEFAULT 'en',
    region              VARCHAR(100)    NOT NULL,
    state               VARCHAR(100)    NOT NULL,
    pin_code            VARCHAR(10),
    address_line1       VARCHAR(500),
    address_line2       VARCHAR(500),
    created_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Index for common queries
CREATE INDEX idx_customers_phone  ON customers(phone);
CREATE INDEX idx_customers_state  ON customers(state);
CREATE INDEX idx_customers_region ON customers(region);

-- Test data — 5 real WAMS customers
INSERT INTO customers (id, name, phone, email, preferred_language, region, state, pin_code)
VALUES
    ('11111111-1111-1111-1111-111111111101', 'Rajesh Kumar',   '9876500001', 'rajesh@test.com',  'ta', 'Chennai',    'Tamil Nadu',   '600001'),
    ('11111111-1111-1111-1111-111111111102', 'Priya Sharma',   '9876500002', 'priya@test.com',   'kn', 'Bangalore',  'Karnataka',    '560001'),
    ('11111111-1111-1111-1111-111111111103', 'Suresh Nair',    '9876500003', 'suresh@test.com',  'mr', 'Mumbai',     'Maharashtra',  '400001'),
    ('11111111-1111-1111-1111-111111111104', 'Anitha Reddy',   '9876500004', 'anitha@test.com',  'te', 'Hyderabad',  'Telangana',    '500001'),
    ('11111111-1111-1111-1111-111111111105', 'Mohammed Ali',   '9876500005', 'mali@test.com',    'ta', 'Chennai',    'Tamil Nadu',   '600002');

COMMENT ON TABLE customers IS 'WAMS registered customers who own warranted products';
```

**V2__create_devices.sql**
```sql
CREATE TYPE device_category AS ENUM ('AC', 'WM', 'REF', 'TV', 'MW', 'DW');
CREATE TYPE device_brand    AS ENUM ('SAMSUNG', 'LG', 'VOLTAS', 'DAIKIN', 'WHIRLPOOL',
                                     'GODREJ', 'HAIER', 'HITACHI', 'LLOYD', 'BLUE_STAR');

CREATE TABLE devices (
    serial_number       VARCHAR(50)     PRIMARY KEY,
    model               VARCHAR(200)    NOT NULL,
    brand               device_brand    NOT NULL,
    category            device_category NOT NULL,
    purchase_date       DATE            NOT NULL,
    purchase_invoice_no VARCHAR(100),
    purchase_price_inr  DECIMAL(10,2),
    customer_id         UUID            NOT NULL REFERENCES customers(id),
    dealer_name         VARCHAR(200),
    dealer_city         VARCHAR(100),
    created_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_devices_customer   ON devices(customer_id);
CREATE INDEX idx_devices_brand_cat  ON devices(brand, category);

-- Test data
INSERT INTO devices (serial_number, model, brand, category, purchase_date,
                     purchase_price_inr, customer_id, dealer_name, dealer_city)
VALUES
    ('SA2024KA001', 'Samsung AR18BYNZABE 1.5T Split AC',
     'SAMSUNG', 'AC', '2024-10-15', 42000.00,
     '11111111-1111-1111-1111-111111111101', 'Vijay Sales', 'Chennai'),

    ('LG2025MH001', 'LG FHM1408BDL 8kg Front Load WM',
     'LG', 'WM', '2025-01-20', 38000.00,
     '11111111-1111-1111-1111-111111111102', 'Reliance Digital', 'Bangalore'),

    ('VL2023TN001', 'Voltas 185 DZA 1.5T Window AC',
     'VOLTAS', 'AC', '2023-06-01', 28000.00,
     '11111111-1111-1111-1111-111111111103', 'Croma', 'Mumbai'),

    ('DK2024AP001', 'Daikin FTKF50TV 1.5T Split AC',
     'DAIKIN', 'AC', '2024-03-10', 45000.00,
     '11111111-1111-1111-1111-111111111104', 'Pai International', 'Hyderabad'),

    ('WP2025TN001', 'Whirlpool 360 BF Premier 7.5kg WM',
     'WHIRLPOOL', 'WM', '2025-02-28', 22000.00,
     '11111111-1111-1111-1111-111111111105', 'Vijay Sales', 'Chennai');
```

**V3__create_warranties.sql**
```sql
CREATE TABLE warranties (
    id                  UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    device_serial       VARCHAR(50)     NOT NULL UNIQUE REFERENCES devices(serial_number),
    warranty_type       VARCHAR(50)     NOT NULL DEFAULT 'MANUFACTURER',

    -- Standard period (parts + labour)
    start_date          DATE            NOT NULL,
    end_date            DATE            NOT NULL,

    -- Extended coverage periods per component
    compressor_end_date DATE,           -- AC compressor: 5 years
    motor_end_date      DATE,           -- WM motor: 2 years
    gas_end_date        DATE,           -- refrigerant: 1 year

    status              VARCHAR(20)     NOT NULL DEFAULT 'ACTIVE',
    oem_reference       VARCHAR(100),
    terms_document_url  VARCHAR(500),
    created_at          TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_warranties_device ON warranties(device_serial);
CREATE INDEX idx_warranties_status ON warranties(status);

-- Generate warranties from device purchase dates
INSERT INTO warranties
    (device_serial, start_date, end_date, compressor_end_date, motor_end_date, gas_end_date)
SELECT
    serial_number,
    purchase_date                           AS start_date,
    purchase_date + INTERVAL '1 year'       AS end_date,
    CASE WHEN category = 'AC'
         THEN purchase_date + INTERVAL '5 years' END AS compressor_end_date,
    CASE WHEN category = 'WM'
         THEN purchase_date + INTERVAL '2 years' END AS motor_end_date,
    purchase_date + INTERVAL '1 year'       AS gas_end_date
FROM devices;

COMMENT ON COLUMN warranties.compressor_end_date IS 'AC compressor: 5yr Samsung/LG, check brand rules';
COMMENT ON COLUMN warranties.motor_end_date       IS 'WM motor: typically 2yr';
```

**V4__create_claims.sql**
```sql
CREATE TYPE claim_status AS ENUM (
    'SUBMITTED', 'UNDER_REVIEW', 'ELIGIBLE', 'INELIGIBLE',
    'APPROVED', 'REJECTED', 'PENDING_HUMAN', 'CANCELLED'
);

CREATE TYPE claim_type AS ENUM (
    'WARRANTY_REPAIR', 'WARRANTY_REPLACEMENT', 'AMC_SERVICE', 'SPARE_PARTS'
);

CREATE TABLE claims (
    id                      UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    claim_number            VARCHAR(30)     NOT NULL UNIQUE,
    customer_id             UUID            NOT NULL REFERENCES customers(id),
    device_serial           VARCHAR(50)     NOT NULL REFERENCES devices(serial_number),
    claim_type              claim_type      NOT NULL DEFAULT 'WARRANTY_REPAIR',
    status                  claim_status    NOT NULL DEFAULT 'SUBMITTED',

    -- Problem details
    issue_description       TEXT            NOT NULL,
    issue_category          VARCHAR(50),    -- COMPRESSOR, MOTOR, PCB, GAS, PHYSICAL_DAMAGE

    -- Financial
    claim_amount_inr        DECIMAL(10,2),
    approved_amount_inr     DECIMAL(10,2),

    -- AI decision fields
    fraud_score             DECIMAL(4,3),   -- 0.000 to 1.000
    eligible_flag           BOOLEAN,
    ai_eligibility_reason   TEXT,
    ai_clause_ref           VARCHAR(50),    -- e.g. "Clause 2.1"
    ai_confidence           DECIMAL(4,3),
    requires_human_review   BOOLEAN         NOT NULL DEFAULT FALSE,

    -- Evidence
    evidence_doc_url        VARCHAR(500),
    invoice_doc_url         VARCHAR(500),

    -- Processing
    assigned_provider_id    UUID,
    processed_by            VARCHAR(100),
    processing_notes        TEXT,

    created_at              TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    resolved_at             TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_claims_customer  ON claims(customer_id);
CREATE INDEX idx_claims_device    ON claims(device_serial);
CREATE INDEX idx_claims_status    ON claims(status);
CREATE INDEX idx_claims_created   ON claims(created_at DESC);
CREATE INDEX idx_claims_number    ON claims(claim_number);

-- Auto-generate claim number
CREATE SEQUENCE claim_seq START 1000;
CREATE OR REPLACE FUNCTION generate_claim_number()
RETURNS TRIGGER AS $$
BEGIN
    NEW.claim_number := 'CLM-' || TO_CHAR(NOW(), 'YYYY') || '-' ||
                        LPAD(NEXTVAL('claim_seq')::TEXT, 5, '0');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_claim_number
    BEFORE INSERT ON claims
    FOR EACH ROW
    WHEN (NEW.claim_number IS NULL OR NEW.claim_number = '')
    EXECUTE FUNCTION generate_claim_number();

-- Auto-update updated_at
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN NEW.updated_at = NOW(); RETURN NEW; END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_claims_updated_at
    BEFORE UPDATE ON claims
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Test claims
INSERT INTO claims (customer_id, device_serial, claim_type, status,
                    issue_description, issue_category)
VALUES
    ('11111111-1111-1111-1111-111111111101', 'SA2024KA001',
     'WARRANTY_REPAIR', 'SUBMITTED',
     'Compressor not cooling. Room temperature not dropping below 28°C even after 3 hours.',
     'COMPRESSOR'),
    ('11111111-1111-1111-1111-111111111102', 'LG2025MH001',
     'WARRANTY_REPAIR', 'SUBMITTED',
     'Loud grinding noise from drum during spin cycle. Started 2 days ago.',
     'MOTOR');
```

**V5__create_audit_log.sql**
```sql
CREATE TABLE claim_audit_log (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    claim_id        UUID            NOT NULL REFERENCES claims(id),
    action          VARCHAR(100)    NOT NULL,
    performed_by    VARCHAR(100)    NOT NULL,  -- system, user_id, or agent_id
    previous_status claim_status,
    new_status      claim_status,
    notes           TEXT,
    metadata        JSONB,          -- flexible: AI trace_id, fraud_score, etc.
    timestamp       TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_claim     ON claim_audit_log(claim_id);
CREATE INDEX idx_audit_timestamp ON claim_audit_log(timestamp DESC);

COMMENT ON TABLE claim_audit_log IS
    'Immutable audit log — never UPDATE or DELETE rows. Insert only.';
COMMENT ON COLUMN claim_audit_log.metadata IS
    'JSONB for AI metadata: {langfuse_trace_id, ai_model, fraud_score, clause_ref}';
```

---

### Java Implementation — Key Classes

**WamsClaimsApplication.java**
```java
package com.wams.claims;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class WamsClaimsApplication {
    public static void main(String[] args) {
        SpringApplication.run(WamsClaimsApplication.class, args);
    }
}
```

**Claim.java** (domain entity)
```java
package com.wams.claims.domain.model;

import jakarta.persistence.*;
import lombok.Builder;
import lombok.Data;
import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "claims")
@Data
@Builder
public class Claim {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(name = "claim_number", unique = true)
    private String claimNumber;

    @Column(name = "customer_id", nullable = false)
    private UUID customerId;

    @Column(name = "device_serial", nullable = false)
    private String deviceSerial;

    @Enumerated(EnumType.STRING)
    @Column(name = "claim_type", nullable = false)
    private ClaimType claimType;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false)
    @Builder.Default
    private ClaimStatus status = ClaimStatus.SUBMITTED;

    @Column(name = "issue_description", nullable = false)
    private String issueDescription;

    @Column(name = "issue_category")
    private String issueCategory;

    @Column(name = "claim_amount_inr", precision = 10, scale = 2)
    private BigDecimal claimAmountInr;

    @Column(name = "fraud_score", precision = 4, scale = 3)
    private Double fraudScore;

    @Column(name = "eligible_flag")
    private Boolean eligibleFlag;

    @Column(name = "ai_eligibility_reason")
    private String aiEligibilityReason;

    @Column(name = "ai_clause_ref")
    private String aiClauseRef;

    @Column(name = "ai_confidence", precision = 4, scale = 3)
    private Double aiConfidence;

    @Column(name = "requires_human_review", nullable = false)
    @Builder.Default
    private boolean requiresHumanReview = false;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @Column(name = "updated_at", nullable = false)
    private Instant updatedAt;

    @PrePersist
    void onCreate() {
        createdAt = Instant.now();
        updatedAt = Instant.now();
    }

    @PreUpdate
    void onUpdate() {
        updatedAt = Instant.now();
    }
}
```

**CreateClaimRequest.java** (DTO — input validation)
```java
package com.wams.claims.application.dto;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;
import java.util.UUID;

public record CreateClaimRequest(

    @NotNull(message = "Customer ID is required")
    UUID customerId,

    @NotBlank(message = "Device serial number is required")
    @Size(max = 50)
    String deviceSerialNumber,

    @NotNull(message = "Claim type is required")
    String claimType,

    @NotBlank(message = "Issue description is required")
    @Size(min = 20, max = 2000, message = "Description must be 20–2000 characters")
    String issueDescription,

    @Size(max = 50)
    String issueCategory,

    @DecimalMin(value = "0.0", message = "Claim amount cannot be negative")
    @DecimalMax(value = "500000.0", message = "Claim amount exceeds maximum ₹5,00,000")
    BigDecimal claimAmountInr
) {}
```

**ClaimResponse.java** (DTO — output)
```java
package com.wams.claims.application.dto;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

public record ClaimResponse(
    UUID id,
    String claimNumber,
    UUID customerId,
    String deviceSerialNumber,
    String claimType,
    String status,
    String issueDescription,
    BigDecimal claimAmountInr,
    Boolean eligibleFlag,
    String aiEligibilityReason,
    String aiClauseRef,
    Double aiConfidence,
    boolean requiresHumanReview,
    Instant createdAt,
    Instant updatedAt
) {}
```

**ClaimService.java** (application layer)
```java
package com.wams.claims.application.service;

import com.wams.claims.api.dto.*;
import com.wams.claims.domain.model.*;
import com.wams.claims.domain.repository.*;
import com.wams.claims.infrastructure.ai.AiGateway;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Service
@RequiredArgsConstructor
@Slf4j
public class ClaimService {

    private final ClaimRepository claimRepository;
    private final DeviceRepository deviceRepository;
    private final WarrantyRepository warrantyRepository;
    private final ClaimValidator claimValidator;
    private final AiGateway aiGateway;

    @Transactional
    public ClaimResponse createClaim(CreateClaimRequest request) {
        log.info("Creating claim for device: {}", request.deviceSerialNumber());

        // 1. Validate device exists and belongs to customer
        Device device = deviceRepository.findBySerialNumber(request.deviceSerialNumber())
            .orElseThrow(() -> new DeviceNotFoundException(request.deviceSerialNumber()));

        if (!device.getCustomerId().equals(request.customerId())) {
            throw new DeviceOwnershipException("Device does not belong to this customer");
        }

        // 2. Check warranty exists
        Warranty warranty = warrantyRepository.findByDeviceSerial(request.deviceSerialNumber())
            .orElseThrow(() -> new WarrantyNotFoundException(request.deviceSerialNumber()));

        // 3. Build claim
        Claim claim = Claim.builder()
            .customerId(request.customerId())
            .deviceSerial(request.deviceSerialNumber())
            .claimType(ClaimType.valueOf(request.claimType()))
            .issueDescription(request.issueDescription())
            .issueCategory(request.issueCategory())
            .claimAmountInr(request.claimAmountInr())
            .build();

        // 4. AI eligibility check (async, non-blocking)
        aiGateway.checkEligibilityAsync(claim, device, warranty)
            .subscribe(
                aiResult -> updateClaimWithAiResult(claim.getId(), aiResult),
                error -> log.error("AI gateway error for claim {}: {}", claim.getId(), error.getMessage())
            );

        // 5. Save and return
        Claim saved = claimRepository.save(claim);
        log.info("Claim created: {}", saved.getClaimNumber());
        return toResponse(saved);
    }

    @Transactional(readOnly = true)
    public ClaimResponse getClaim(UUID claimId) {
        return claimRepository.findById(claimId)
            .map(this::toResponse)
            .orElseThrow(() -> new ClaimNotFoundException(claimId));
    }

    @Transactional
    public ClaimResponse updateStatus(UUID claimId, ClaimStatusUpdateRequest request) {
        Claim claim = claimRepository.findById(claimId)
            .orElseThrow(() -> new ClaimNotFoundException(claimId));
        ClaimStatus previousStatus = claim.getStatus();
        claim.setStatus(ClaimStatus.valueOf(request.newStatus()));
        claim.setProcessingNotes(request.notes());
        Claim updated = claimRepository.save(claim);
        log.info("Claim {} status: {} → {}", updated.getClaimNumber(), previousStatus, updated.getStatus());
        return toResponse(updated);
    }

    private ClaimResponse toResponse(Claim c) {
        return new ClaimResponse(
            c.getId(), c.getClaimNumber(), c.getCustomerId(),
            c.getDeviceSerial(), c.getClaimType().name(),
            c.getStatus().name(), c.getIssueDescription(),
            c.getClaimAmountInr(), c.getEligibleFlag(),
            c.getAiEligibilityReason(), c.getAiClauseRef(),
            c.getAiConfidence(), c.isRequiresHumanReview(),
            c.getCreatedAt(), c.getUpdatedAt()
        );
    }

    @Transactional
    void updateClaimWithAiResult(UUID claimId, AiEligibilityResult result) {
        claimRepository.findById(claimId).ifPresent(claim -> {
            claim.setEligibleFlag(result.eligible());
            claim.setAiEligibilityReason(result.reason());
            claim.setAiClauseRef(result.clauseRef());
            claim.setAiConfidence(result.confidence());
            claim.setRequiresHumanReview(result.requiresHumanReview());
            claim.setStatus(result.requiresHumanReview()
                ? ClaimStatus.PENDING_HUMAN
                : (result.eligible() ? ClaimStatus.ELIGIBLE : ClaimStatus.INELIGIBLE));
            claimRepository.save(claim);
        });
    }
}
```

**AiGateway.java** (infrastructure — calls Python)
```java
package com.wams.claims.infrastructure.ai;

import com.wams.claims.domain.model.*;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;
import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;

@Component
@RequiredArgsConstructor
@Slf4j
public class AiGateway {

    private final WebClient webClient;

    @Value("${wams.ai.rag-service.url:http://wams-rag-service:8001}")
    private String ragServiceUrl;

    @CircuitBreaker(name = "rag-service", fallbackMethod = "eligibilityFallback")
    public Mono<AiEligibilityResult> checkEligibilityAsync(
            Claim claim, Device device, Warranty warranty) {

        String query = buildQuery(claim, device, warranty);

        return webClient.post()
            .uri(ragServiceUrl + "/query")
            .bodyValue(new RagQueryRequest(query, device.getCategory().name(), null))
            .retrieve()
            .bodyToMono(RagQueryResponse.class)
            .map(r -> new AiEligibilityResult(
                r.eligible(), r.answer(), r.clauseRef(),
                r.confidence(), r.requiresHumanReview()))
            .doOnNext(r -> log.info("AI result for claim {}: eligible={}, confidence={}",
                claim.getClaimNumber(), r.eligible(), r.confidence()));
    }

    Mono<AiEligibilityResult> eligibilityFallback(
            Claim claim, Device device, Warranty warranty, Throwable ex) {
        log.warn("RAG service unavailable for claim {}. Using fallback.", claim.getId());
        // Fallback: require human review, do not reject automatically
        return Mono.just(new AiEligibilityResult(
            null, "AI service unavailable. Routed for manual review.", "MANUAL", 0.0, true));
    }

    private String buildQuery(Claim claim, Device device, Warranty warranty) {
        long monthsSincePurchase = java.time.temporal.ChronoUnit.MONTHS.between(
            device.getPurchaseDate(), java.time.LocalDate.now());
        return String.format(
            "Is %s %s issue covered under warranty? Purchase date: %s (%d months ago). Issue: %s",
            device.getBrand(), device.getCategory(),
            device.getPurchaseDate(), monthsSincePurchase,
            claim.getIssueDescription()
        );
    }
}
```

**ClaimController.java**
```java
package com.wams.claims.api;

import com.wams.claims.application.dto.*;
import com.wams.claims.application.service.ClaimService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/claims")
@RequiredArgsConstructor
public class ClaimController {

    private final ClaimService claimService;

    @PostMapping
    public ResponseEntity<ClaimResponse> createClaim(
            @Valid @RequestBody CreateClaimRequest request) {
        return ResponseEntity.status(201).body(claimService.createClaim(request));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ClaimResponse> getClaim(@PathVariable UUID id) {
        return ResponseEntity.ok(claimService.getClaim(id));
    }

    @PatchMapping("/{id}/status")
    public ResponseEntity<ClaimResponse> updateStatus(
            @PathVariable UUID id,
            @Valid @RequestBody ClaimStatusUpdateRequest request) {
        return ResponseEntity.ok(claimService.updateStatus(id, request));
    }

    @GetMapping("/health")
    public ResponseEntity<String> health() {
        return ResponseEntity.ok("WAMS Claims Service OK");
    }
}
```

**application.yml**
```yaml
spring:
  application:
    name: wams-claims-service
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:5432/${DB_NAME:wams_db}
    username: ${DB_USER:wams}
    password: ${DB_PASS:wams_secret}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
  jpa:
    hibernate:
      ddl-auto: validate          # Flyway owns DDL — never let Hibernate touch it
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true

server:
  port: 8081

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  endpoint:
    health:
      show-details: always

resilience4j:
  circuitbreaker:
    instances:
      rag-service:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3

wams:
  ai:
    rag-service:
      url: ${AI_RAG_SERVICE_URL:http://wams-rag-service:8001}

logging:
  level:
    com.wams: DEBUG
    org.hibernate.SQL: WARN
```

---

## Project 2 — Python AI Services

### Repository Structure

```
wams-ai-services/                       ← git root (separate repo from Java)
├── docker-compose.yml
├── .env.example
├── README.md
│
├── wams-rag-service/                   ← ★ Week 1 primary Python service
│   ├── Dockerfile
│   ├── pyproject.toml
│   ├── .env
│   ├── main.py                         ← FastAPI entrypoint
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes.py                   ← /query /debug/retrieve /health
│   ├── rag/
│   │   ├── __init__.py
│   │   ├── loader.py                   ← PDF + synthetic doc loader
│   │   ├── embedder.py                 ← ChromaDB vector store
│   │   └── chain.py                    ← LCEL pipeline
│   ├── models/
│   │   ├── __init__.py
│   │   └── schemas.py                  ← Pydantic request/response models
│   ├── config/
│   │   └── settings.py                 ← pydantic-settings config
│   ├── data/
│   │   ├── warranty_docs/              ← put real PDFs here
│   │   └── chroma_db/                  ← auto-created at startup
│   └── tests/
│       ├── test_rag_chain.py
│       └── test_api.py
│
├── wams-agent-service/                 ← skeleton only Week 1
│   ├── Dockerfile
│   ├── pyproject.toml
│   └── main.py                         ← /health only for now
│
├── wams-graphrag-service/              ← skeleton only Week 1
│   ├── Dockerfile
│   ├── pyproject.toml
│   └── main.py
│
├── wams-mcp-server/                    ← skeleton only Week 1
│   ├── Dockerfile
│   ├── pyproject.toml
│   └── main.py
│
└── shared/
    ├── wams_test_data.py               ← shared test claims + products
    └── warranty_sample_text.py         ← synthetic warranty text for dev
```

---

### pyproject.toml — wams-rag-service

```toml
[project]
name = "wams-rag-service"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.34.0",
    "pydantic>=2.10.0",
    "pydantic-settings>=2.7.0",
    "anthropic>=0.49.0",
    "langchain>=0.3.0",
    "langchain-anthropic>=0.3.0",
    "langchain-community>=0.3.0",
    "langchain-chroma>=0.2.0",
    "chromadb>=0.6.0",
    "sentence-transformers>=3.4.0",
    "pypdf>=5.0.0",
    "httpx>=0.28.0",
    "python-dotenv>=1.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.3.0",
    "pytest-asyncio>=0.25.0",
    "httpx>=0.28.0",
]

[tool.uv]
dev-dependencies = [
    "pytest>=8.3.0",
    "pytest-asyncio>=0.25.0",
]
```

---

### Python Implementation — All Files

**config/settings.py**
```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

    # Anthropic
    anthropic_api_key: str
    anthropic_model: str = "claude-sonnet-4-20250514"
    anthropic_fallback_model: str = "claude-haiku-4-5-20251001"

    # ChromaDB
    chroma_persist_dir: str = "data/chroma_db"
    chroma_collection_name: str = "wams_warranty_clauses"

    # Embedding
    embedding_model: str = "sentence-transformers/all-MiniLM-L6-v2"

    # RAG
    retriever_k: int = 4
    chunk_size: int = 500
    chunk_overlap: int = 50

    # App
    app_port: int = 8001
    log_level: str = "INFO"

settings = Settings()
```

**models/schemas.py**
```python
from pydantic import BaseModel, Field
from typing import Optional

class WarrantyQueryRequest(BaseModel):
    query: str = Field(
        min_length=10,
        max_length=1000,
        description="Customer warranty question in English or transliterated regional language",
        examples=["Is Samsung AC compressor covered after 19 months in Tamil Nadu?"]
    )
    product_category: Optional[str] = Field(
        default=None,
        description="AC | WM | REF | TV — helps narrow retrieval",
        pattern="^(AC|WM|REF|TV|MW|DW)?$"
    )
    region: Optional[str] = Field(
        default=None,
        description="Indian state or city for regional coverage check",
        examples=["Tamil Nadu", "Karnataka", "Maharashtra"]
    )
    language: str = Field(
        default="en",
        description="Response language preference: en | ta | kn | te | ml | hi"
    )

class WarrantyQueryResponse(BaseModel):
    answer: str = Field(description="Plain language answer to the warranty question")
    eligible: Optional[bool] = Field(
        default=None,
        description="True=covered, False=not covered, None=cannot determine"
    )
    clause_ref: str = Field(
        description="Warranty clause supporting this decision e.g. Clause 2.1"
    )
    warranty_doc_page: Optional[int] = Field(
        default=None,
        description="Page number in source warranty document"
    )
    confidence: float = Field(
        ge=0.0, le=1.0,
        description="RAG retrieval + LLM answer confidence score"
    )
    source_snippet: str = Field(
        description="Exact text from warranty document supporting the answer"
    )
    requires_human_review: bool = Field(
        default=False,
        description="True if confidence < 0.6 or ambiguous situation detected"
    )

class DebugRetrieveResponse(BaseModel):
    chunks: list[dict]
    query: str
    total_retrieved: int

class HealthResponse(BaseModel):
    status: str
    service: str
    version: str
    vector_store_count: int
```

**rag/loader.py**
```python
from langchain_community.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.schema import Document
from pathlib import Path
from config.settings import settings
import logging

logger = logging.getLogger(__name__)

# Synthetic warranty data for dev (use real PDFs in production)
SAMSUNG_WARRANTY = """
SAMSUNG HOME APPLIANCES LIMITED WARRANTY — INDIA

Clause 1: Scope
This warranty covers defects in materials and workmanship under normal domestic use in India.
Valid only with original purchase invoice from authorized Samsung dealer.

Clause 2: Warranty Periods
2.1 Air Conditioners
  Compressor: Five (5) years from original purchase date.
  PCB (Printed Circuit Board): One (1) year from purchase date.
  Electrical components and wiring: One (1) year from purchase date.
  Gas / Refrigerant: One (1) year from purchase date. Considered consumable thereafter.
2.2 Washing Machines
  Motor (direct drive): Two (2) years from purchase date.
  Parts and labour: One (1) year from purchase date.
  Drum: Three (3) years from purchase date.
2.3 Refrigerators
  Compressor: Ten (10) years from purchase date.
  Parts and labour: One (1) year from purchase date.

Clause 3: Exclusions — NOT covered under warranty
3.1 Physical damage caused by accident, misuse, abuse, or negligence.
3.2 Damage caused by operation outside permitted electrical range (voltage fluctuations)
    without use of an approved voltage stabilizer.
3.3 Consumable items including gas and refrigerant after their warranty periods.
3.4 Service performed by unauthorized service centres or technicians.
3.5 Damage caused by natural disasters: flood, earthquake, lightning, fire.
3.6 Cosmetic damage: scratches, dents, broken plastic not affecting function.
3.7 Product with tampered or missing serial number.

Clause 4: Regional Applicability
4.1 This warranty is valid only for products purchased from authorized Samsung dealers in India.
4.2 Warranty service is available across all 28 states and 8 union territories of India.
4.3 Dedicated service networks in: Tamil Nadu, Karnataka, Maharashtra, Andhra Pradesh,
    Telangana, Kerala, Gujarat, Rajasthan, Delhi NCR, West Bengal, Punjab, Uttar Pradesh.

Clause 5: Claim Process
5.1 Customer must present original purchase invoice at time of claim.
5.2 Serial number on product must match invoice.
5.3 Claim must be filed within warranty period. Claims filed after expiry are not accepted.
5.4 Samsung reserves right to repair or replace at its discretion.
5.5 Repaired product warranty: 90 days on repaired parts or remainder of original warranty.
"""

VOLTAS_WARRANTY = """
VOLTAS LIMITED WARRANTY TERMS — INDIA

1. Coverage Period
   Window AC / Split AC Compressor: Five (5) years.
   All Other Parts: One (1) year.
   Labour: One (1) year.

2. Exclusions
   2a. Damage due to improper installation not done by Voltas authorized technician.
   2b. Use of non-ISI marked electrical accessories.
   2c. Damage due to pests (rats, insects) inside unit.
   2d. Refrigerant gas loss not due to manufacturing defect.

3. Regional Coverage
   Voltas service available across India. Metropolitan service within 24 hours.
   Non-metro: 48-72 hours response time.
"""

LG_WARRANTY = """
LG ELECTRONICS INDIA WARRANTY POLICY

Washing Machines:
  Direct Drive Motor: Ten (10) years from purchase date.
  All other parts: Two (2) years from purchase date.
  Labour: One (1) year from purchase date.

Air Conditioners:
  Compressor: Ten (10) years from purchase date.
  Parts: Two (2) years from purchase date.
  Labour: One (1) year from purchase date.

Exclusions:
  Physical damage, misuse, voltage damage without stabilizer,
  pest damage, unauthorized repairs, serial number tampering.
"""

ALL_WARRANTY_DOCS = {
    "samsung_warranty.txt": SAMSUNG_WARRANTY,
    "voltas_warranty.txt":  VOLTAS_WARRANTY,
    "lg_warranty.txt":      LG_WARRANTY,
}

def load_documents() -> list[Document]:
    """Load warranty docs from PDFs if present, else use synthetic data."""
    docs_dir = Path("data/warranty_docs")
    all_docs: list[Document] = []

    splitter = RecursiveCharacterTextSplitter(
        chunk_size=settings.chunk_size,
        chunk_overlap=settings.chunk_overlap,
        separators=["\n\n", "\n", ". ", " "],
    )

    # Try real PDFs first
    if docs_dir.exists() and any(docs_dir.glob("*.pdf")):
        for pdf_path in docs_dir.glob("*.pdf"):
            loader = PyPDFLoader(str(pdf_path))
            pages = loader.load()
            chunks = splitter.split_documents(pages)
            for chunk in chunks:
                chunk.metadata["source_file"] = pdf_path.name
                chunk.metadata["brand"] = pdf_path.stem.split("_")[0].upper()
            all_docs.extend(chunks)
            logger.info(f"Loaded {len(chunks)} chunks from {pdf_path.name}")
    else:
        logger.info("No PDFs found — using synthetic warranty data for development")
        for filename, text in ALL_WARRANTY_DOCS.items():
            brand = filename.split("_")[0].upper()
            chunks = splitter.create_documents(
                texts=[text],
                metadatas=[{"source_file": filename, "brand": brand, "page": 1}]
            )
            all_docs.extend(chunks)
            logger.info(f"Loaded {len(chunks)} synthetic chunks from {filename}")

    logger.info(f"Total warranty chunks loaded: {len(all_docs)}")
    return all_docs
```

**rag/embedder.py**
```python
from langchain_chroma import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain.schema import Document
from config.settings import settings
from pathlib import Path
import logging

logger = logging.getLogger(__name__)

def get_embeddings():
    return HuggingFaceEmbeddings(
        model_name=settings.embedding_model,
        model_kwargs={"device": "cpu"},
        encode_kwargs={"normalize_embeddings": True},
    )

def build_vector_store(documents: list[Document]) -> Chroma:
    logger.info(f"Building ChromaDB with {len(documents)} chunks...")
    store = Chroma.from_documents(
        documents=documents,
        embedding=get_embeddings(),
        persist_directory=settings.chroma_persist_dir,
        collection_name=settings.chroma_collection_name,
    )
    logger.info(f"ChromaDB ready: {store._collection.count()} vectors stored")
    return store

def load_vector_store() -> Chroma:
    return Chroma(
        persist_directory=settings.chroma_persist_dir,
        collection_name=settings.chroma_collection_name,
        embedding_function=get_embeddings(),
    )

def get_or_build_store(documents: list[Document]) -> Chroma:
    if Path(settings.chroma_persist_dir).exists():
        store = load_vector_store()
        if store._collection.count() > 0:
            logger.info(f"Loaded existing ChromaDB: {store._collection.count()} vectors")
            return store
    return build_vector_store(documents)
```

**rag/chain.py**
```python
from langchain_anthropic import ChatAnthropic
from langchain.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough, RunnableLambda
from langchain_chroma import Chroma
from config.settings import settings
import json, logging

logger = logging.getLogger(__name__)

SYSTEM_PROMPT = """You are a WAMS (Warranty and AMC Management System) warranty eligibility expert.
Your role is to answer warranty questions accurately using ONLY the warranty documents provided.

RULES:
1. Base your answer ONLY on the warranty clauses shown. Never invent coverage.
2. If the documents do not cover the question, say so clearly — do not guess.
3. Always cite the specific clause number (e.g. "Clause 2.1").
4. Set requires_human_review=true when confidence < 0.6 or situation is ambiguous.
5. Be empathetic — customers may be stressed about their appliance.

WARRANTY DOCUMENTS:
{context}

Respond ONLY in this exact JSON format (no markdown, no explanation outside JSON):
{{
  "answer": "clear plain-language answer",
  "eligible": true or false or null,
  "clause_ref": "e.g. Clause 2.1 or Clause 3.2",
  "warranty_doc_page": null,
  "confidence": 0.85,
  "source_snippet": "exact quote from the warranty text above",
  "requires_human_review": false
}}"""

def format_retrieved_docs(docs) -> str:
    return "\n\n---\n\n".join(
        f"[Source: {d.metadata.get('source_file','unknown')} | "
        f"Brand: {d.metadata.get('brand','?')} | "
        f"Page: {d.metadata.get('page','?')}]\n{d.page_content}"
        for d in docs
    )

def build_rag_chain(vector_store: Chroma):
    retriever = vector_store.as_retriever(
        search_type="similarity",
        search_kwargs={"k": settings.retriever_k},
    )

    prompt = ChatPromptTemplate.from_messages([
        ("system", SYSTEM_PROMPT),
        ("human", "{question}"),
    ])

    llm = ChatAnthropic(
        model=settings.anthropic_model,
        max_tokens=1024,
        temperature=0.0,          # deterministic for warranty decisions
    )

    chain = (
        {
            "context":  retriever | RunnableLambda(format_retrieved_docs),
            "question": RunnablePassthrough(),
        }
        | prompt
        | llm
        | StrOutputParser()
    )

    return chain, retriever
```

**main.py**
```python
from fastapi import FastAPI, HTTPException
from contextlib import asynccontextmanager
from models.schemas import (
    WarrantyQueryRequest, WarrantyQueryResponse,
    DebugRetrieveResponse, HealthResponse,
)
from rag.loader import load_documents
from rag.embedder import get_or_build_store
from rag.chain import build_rag_chain
from config.settings import settings
import json, logging

logging.basicConfig(level=settings.log_level)
logger = logging.getLogger(__name__)

vector_store = None
rag_chain    = None
retriever    = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global vector_store, rag_chain, retriever
    logger.info("Starting WAMS RAG Service...")
    docs         = load_documents()
    vector_store = get_or_build_store(docs)
    rag_chain, retriever = build_rag_chain(vector_store)
    logger.info("WAMS RAG Service ready")
    yield
    logger.info("WAMS RAG Service shutting down")

app = FastAPI(
    title="WAMS RAG Service",
    description="Warranty clause retrieval and eligibility reasoning for WAMS",
    version="1.0.0",
    lifespan=lifespan,
)

@app.get("/health", response_model=HealthResponse)
def health():
    count = vector_store._collection.count() if vector_store else 0
    return HealthResponse(
        status="ok",
        service="wams-rag-service",
        version="1.0.0",
        vector_store_count=count,
    )

@app.post("/query", response_model=WarrantyQueryResponse)
async def query_warranty(request: WarrantyQueryRequest):
    if rag_chain is None:
        raise HTTPException(status_code=503, detail="RAG chain not initialised")
    try:
        raw = rag_chain.invoke(request.query)
        parsed = json.loads(raw)
        return WarrantyQueryResponse(**parsed)
    except json.JSONDecodeError as e:
        logger.error(f"JSON parse error: {e} | raw: {raw[:200]}")
        raise HTTPException(status_code=500, detail="LLM returned invalid JSON")
    except Exception as e:
        logger.error(f"Query error: {e}")
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/debug/retrieve", response_model=DebugRetrieveResponse)
async def debug_retrieve(request: WarrantyQueryRequest):
    if retriever is None:
        raise HTTPException(status_code=503, detail="Retriever not initialised")
    docs = retriever.invoke(request.query)
    return DebugRetrieveResponse(
        query=request.query,
        total_retrieved=len(docs),
        chunks=[{"content": d.page_content, "metadata": d.metadata} for d in docs],
    )
```

**Dockerfile — wams-rag-service**
```dockerfile
FROM python:3.12-slim

WORKDIR /app

# System deps for sentence-transformers
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential curl && \
    rm -rf /var/lib/apt/lists/*

# Install uv
RUN pip install uv --no-cache-dir

# Copy dependency files
COPY pyproject.toml .
RUN uv sync --no-dev

# Copy source
COPY . .

# Pre-download embedding model at build time (avoids runtime download)
RUN uv run python -c "from sentence_transformers import SentenceTransformer; \
    SentenceTransformer('sentence-transformers/all-MiniLM-L6-v2')"

EXPOSE 8001
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
    CMD curl -f http://localhost:8001/health || exit 1

CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8001"]
```

---

## docker-compose.yml — Full Stack

```yaml
version: "3.9"

services:

  # ── PostgreSQL ────────────────────────────────────────────────────────────
  postgres:
    image: postgres:16-alpine
    container_name: wams-postgres
    environment:
      POSTGRES_DB:       wams_db
      POSTGRES_USER:     wams
      POSTGRES_PASSWORD: wams_secret
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U wams -d wams_db"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ── Java Claims Service ───────────────────────────────────────────────────
  wams-claims-service:
    build:
      context: ./wams-platform/wams-claims-service
      dockerfile: Dockerfile
    container_name: wams-claims-service
    ports:
      - "8081:8081"
    environment:
      DB_HOST:            postgres
      DB_NAME:            wams_db
      DB_USER:            wams
      DB_PASS:            wams_secret
      AI_RAG_SERVICE_URL: http://wams-rag-service:8001
      SPRING_PROFILES_ACTIVE: dev
    depends_on:
      postgres:
        condition: service_healthy
      wams-rag-service:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8081/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 5

  # ── Python RAG Service ────────────────────────────────────────────────────
  wams-rag-service:
    build:
      context: ./wams-ai-services/wams-rag-service
      dockerfile: Dockerfile
    container_name: wams-rag-service
    ports:
      - "8001:8001"
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
    volumes:
      - rag_chroma_data:/app/data/chroma_db
      - ./wams-ai-services/wams-rag-service/data/warranty_docs:/app/data/warranty_docs:ro
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8001/health"]
      interval: 30s
      timeout: 10s
      retries: 5

  # ── Skeleton services (Week 1 — health endpoint only) ────────────────────
  wams-agent-service:
    build:
      context: ./wams-ai-services/wams-agent-service
    container_name: wams-agent-service
    ports:
      - "8002:8002"
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}

  wams-graphrag-service:
    build:
      context: ./wams-ai-services/wams-graphrag-service
    container_name: wams-graphrag-service
    ports:
      - "8003:8003"
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      NEO4J_URI:         ${NEO4J_URI}
      NEO4J_USER:        ${NEO4J_USER}
      NEO4J_PASSWORD:    ${NEO4J_PASSWORD}

  wams-mcp-server:
    build:
      context: ./wams-ai-services/wams-mcp-server
    container_name: wams-mcp-server
    ports:
      - "8004:8004"

volumes:
  postgres_data:
  rag_chroma_data:
```

**.env.example**
```bash
# Anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Neo4j Aura (free tier)
NEO4J_URI=neo4j+s://xxxxxxxx.databases.neo4j.io
NEO4J_USER=neo4j
NEO4J_PASSWORD=your_password_here

# Java DB (matches docker-compose defaults)
DB_HOST=localhost
DB_NAME=wams_db
DB_USER=wams
DB_PASS=wams_secret
```

---

## Tests

### Java Unit Tests

**ClaimValidatorTest.java**
```java
package com.wams.claims.domain;

import com.wams.claims.application.dto.CreateClaimRequest;
import com.wams.claims.application.service.ClaimValidator;
import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import java.util.UUID;
import static org.assertj.core.api.Assertions.*;

class ClaimValidatorTest {

    ClaimValidator validator = new ClaimValidator();

    @Test
    void acceptsValidClaimRequest() {
        var request = new CreateClaimRequest(
            UUID.randomUUID(), "SA2024KA001",
            "WARRANTY_REPAIR",
            "Compressor not cooling after normal use, room stays at 30°C",
            "COMPRESSOR", BigDecimal.valueOf(15000)
        );
        assertThatNoException().isThrownBy(() -> validator.validate(request));
    }

    @Test
    void rejectsNegativeClaimAmount() {
        var request = new CreateClaimRequest(
            UUID.randomUUID(), "SA2024KA001",
            "WARRANTY_REPAIR",
            "Compressor issue description with enough chars to be valid",
            "COMPRESSOR", BigDecimal.valueOf(-500)
        );
        assertThatThrownBy(() -> validator.validate(request))
            .hasMessageContaining("amount");
    }

    @Test
    void rejectsShortIssueDescription() {
        var request = new CreateClaimRequest(
            UUID.randomUUID(), "SA2024KA001",
            "WARRANTY_REPAIR", "Too short",
            "COMPRESSOR", null
        );
        assertThatThrownBy(() -> validator.validate(request))
            .hasMessageContaining("Description");
    }
}
```

**ClaimControllerTest.java** (integration test with Testcontainers)
```java
package com.wams.claims.api;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.web.servlet.MockMvc;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
class ClaimControllerTest {

    @Autowired MockMvc mvc;

    @Test
    void healthEndpointReturns200() throws Exception {
        mvc.perform(get("/api/v1/claims/health"))
           .andExpect(status().isOk())
           .andExpect(content().string("WAMS Claims Service OK"));
    }

    @Test
    void createClaimReturns201() throws Exception {
        String body = """
            {
              "customerId":          "11111111-1111-1111-1111-111111111101",
              "deviceSerialNumber":  "SA2024KA001",
              "claimType":           "WARRANTY_REPAIR",
              "issueDescription":    "Compressor not cooling. Room temperature stays at 30 degrees even after 3 hours of operation.",
              "issueCategory":       "COMPRESSOR",
              "claimAmountInr":      15000.00
            }
            """;
        mvc.perform(post("/api/v1/claims")
                .contentType("application/json")
                .content(body))
           .andExpect(status().isCreated())
           .andExpect(jsonPath("$.claimNumber").isNotEmpty())
           .andExpect(jsonPath("$.status").value("SUBMITTED"));
    }
}
```

### Python Tests

**tests/test_rag_chain.py**
```python
import pytest

# 10 WAMS test cases with expected outcomes
WAMS_TEST_QUERIES = [
    {
        "query": "Is my Samsung AC compressor covered after 19 months?",
        "expected_eligible": True,
        "expected_clause_contains": "2.1",
        "description": "Compressor within 5-year window"
    },
    {
        "query": "Is gas leakage covered in my Samsung AC after 14 months?",
        "expected_eligible": False,
        "expected_clause_contains": "3.3",
        "description": "Gas is consumable after 1 year"
    },
    {
        "query": "My AC was damaged by a power surge. Is it covered?",
        "expected_eligible": False,
        "expected_clause_contains": "3.2",
        "description": "Voltage damage excluded"
    },
    {
        "query": "LG washing machine motor failure after 18 months",
        "expected_eligible": True,
        "expected_clause_contains": None,
        "description": "LG WM motor covered 10 years"
    },
    {
        "query": "Samsung washing machine motor failed after 18 months",
        "expected_eligible": False,
        "expected_clause_contains": "2.2",
        "description": "Samsung WM motor only 2 years — 18 months still covered"
    },
    {
        "query": "Is my product covered in Tamil Nadu?",
        "expected_eligible": True,
        "expected_clause_contains": "4",
        "description": "Regional coverage valid across India"
    },
    {
        "query": "Unauthorized technician repaired my AC. Can I still claim warranty?",
        "expected_eligible": False,
        "expected_clause_contains": "3.4",
        "description": "Unauthorized service voids warranty"
    },
    {
        "query": "My Samsung AC PCB failed after 8 months. Covered?",
        "expected_eligible": True,
        "expected_clause_contains": "2.1",
        "description": "PCB within 1-year window"
    },
    {
        "query": "My Samsung AC PCB failed after 18 months. Covered?",
        "expected_eligible": False,
        "expected_clause_contains": "2.1",
        "description": "PCB only 1 year, 18 months is out"
    },
    {
        "query": "My Samsung AC was damaged in a flood. Is it covered?",
        "expected_eligible": False,
        "expected_clause_contains": "3.5",
        "description": "Natural disaster excluded"
    },
]

def test_query_count():
    """Ensure test suite has correct number of cases"""
    assert len(WAMS_TEST_QUERIES) == 10

@pytest.mark.asyncio
async def test_health_endpoint(test_client):
    response = test_client.get("/health")
    assert response.status_code == 200
    data = response.json()
    assert data["status"] == "ok"
    assert data["vector_store_count"] > 0

@pytest.mark.asyncio
async def test_query_returns_valid_schema(test_client):
    response = test_client.post("/query", json={
        "query": "Is Samsung AC compressor covered after 19 months in Tamil Nadu?"
    })
    assert response.status_code == 200
    data = response.json()
    assert "answer" in data
    assert "eligible" in data
    assert "clause_ref" in data
    assert "confidence" in data
    assert 0.0 <= data["confidence"] <= 1.0
    assert "source_snippet" in data
    assert "requires_human_review" in data
```

---

## Week 1 Status Checklist

### Infrastructure Status

| Component | Setup | Running | Tested |
|-----------|-------|---------|--------|
| PostgreSQL 16 (Docker) | 🔴 | 🔴 | 🔴 |
| Flyway migrations V1–V5 | 🔴 | 🔴 | 🔴 |
| Test data seeded (5 customers, 5 devices) | 🔴 | 🔴 | 🔴 |
| ChromaDB (embedded in wams-rag-service) | 🔴 | 🔴 | 🔴 |
| Neo4j Aura free account | 🔴 | 🔴 | 🔴 |
| docker-compose up (all services) | 🔴 | 🔴 | 🔴 |

### Java wams-claims-service

| Item | File | Status |
|------|------|--------|
| Maven project created | pom.xml | 🔴 |
| Claim entity + enums | domain/model/ | 🔴 |
| Customer, Device, Warranty entities | domain/model/ | 🔴 |
| ClaimAuditLog entity | domain/model/ | 🔴 |
| All 4 repositories (JPA) | domain/repository/ | 🔴 |
| CreateClaimRequest DTO | application/dto/ | 🔴 |
| ClaimResponse DTO | application/dto/ | 🔴 |
| ClaimService | application/service/ | 🔴 |
| AiGateway (calls wams-rag) | infrastructure/ai/ | 🔴 |
| ClaimController | api/ | 🔴 |
| application.yml | resources/ | 🔴 |
| POST /api/v1/claims returns 201 | curl test | 🔴 |
| GET /api/v1/claims/{id} returns 200 | curl test | 🔴 |
| Actuator /health returns UP | curl test | 🔴 |
| ClaimValidatorTest passes | unit test | 🔴 |
| ClaimControllerTest passes | integration test | 🔴 |

### Python wams-rag-service

| Item | File | Status |
|------|------|--------|
| uv project initialised | pyproject.toml | 🔴 |
| Settings config | config/settings.py | 🔴 |
| Pydantic schemas | models/schemas.py | 🔴 |
| Document loader (synthetic data) | rag/loader.py | 🔴 |
| ChromaDB embedder | rag/embedder.py | 🔴 |
| LCEL chain | rag/chain.py | 🔴 |
| FastAPI app | main.py | 🔴 |
| GET /health → 200 + vector_store_count > 0 | curl test | 🔴 |
| POST /query → WarrantyQueryResponse JSON | curl test | 🔴 |
| POST /debug/retrieve → chunks returned | curl test | 🔴 |
| 8/10 WAMS test queries correct | pytest | 🔴 |
| Docker image builds | Dockerfile | 🔴 |
| Service reachable from Java AiGateway | integration | 🔴 |

### Neo4j Knowledge Graph

| Item | Status |
|------|--------|
| Neo4j Aura account created | 🔴 |
| Connection URI + credentials saved to .env | 🔴 |
| neo4j_seed_wams.py runs without error | 🔴 |
| 5 Customer nodes created | 🔴 |
| 5 Device nodes + OWNS relationships | 🔴 |
| 8 WarrantyClause nodes created | 🔴 |
| 5 ServiceProvider nodes created | 🔴 |
| Cypher: customer → device query returns data | 🔴 |
| Cypher: Tamil-speaking AC providers in Chennai | 🔴 |
| Neo4j Browser: graph visualised | 🔴 |

---

## API Contract — Week 1 Endpoints

### Java Claims Service (port 8081)

```
POST   /api/v1/claims              Create new claim
GET    /api/v1/claims/{id}         Get claim by UUID
PATCH  /api/v1/claims/{id}/status  Update claim status
GET    /api/v1/claims/health       Health check
GET    /actuator/health            Spring Boot health
GET    /actuator/prometheus        Metrics (Micrometer)
```

**POST /api/v1/claims — request**
```json
{
  "customerId":         "11111111-1111-1111-1111-111111111101",
  "deviceSerialNumber": "SA2024KA001",
  "claimType":          "WARRANTY_REPAIR",
  "issueDescription":   "Compressor not cooling. Room stays at 30°C after 3 hours.",
  "issueCategory":      "COMPRESSOR",
  "claimAmountInr":     15000.00
}
```

**POST /api/v1/claims — response 201**
```json
{
  "id":                   "uuid-here",
  "claimNumber":          "CLM-2026-01000",
  "customerId":           "11111111-1111-1111-1111-111111111101",
  "deviceSerialNumber":   "SA2024KA001",
  "claimType":            "WARRANTY_REPAIR",
  "status":               "SUBMITTED",
  "issueDescription":     "Compressor not cooling...",
  "claimAmountInr":       15000.00,
  "eligibleFlag":         null,
  "aiEligibilityReason":  null,
  "aiClauseRef":          null,
  "aiConfidence":         null,
  "requiresHumanReview":  false,
  "createdAt":            "2026-05-19T10:30:00Z",
  "updatedAt":            "2026-05-19T10:30:00Z"
}
```

> Note: AI fields (eligibleFlag, aiClauseRef etc.) are null immediately after creation. The AiGateway calls wams-rag-service asynchronously. Poll GET /api/v1/claims/{id} after ~3 seconds to see AI-filled fields.

### Python RAG Service (port 8001)

```
GET    /health                     Health + vector store count
POST   /query                      Warranty eligibility RAG query
POST   /debug/retrieve             Raw chunk retrieval (dev only)
```

**POST /query — request**
```json
{
  "query":            "Is Samsung AC compressor covered after 19 months in Tamil Nadu?",
  "product_category": "AC",
  "region":           "Tamil Nadu",
  "language":         "en"
}
```

**POST /query — response 200**
```json
{
  "answer":               "Yes, the compressor is covered. Samsung provides a 5-year compressor warranty. Your product is 19 months old, well within the 60-month coverage period.",
  "eligible":             true,
  "clause_ref":           "Clause 2.1",
  "warranty_doc_page":    1,
  "confidence":           0.94,
  "source_snippet":       "Compressor: Five (5) years from original purchase date.",
  "requires_human_review": false
}
```

---

## Manual Verification Steps — Run These in Order

```bash
# 1. Start all services
cp .env.example .env        # fill in ANTHROPIC_API_KEY
docker-compose up -d

# 2. Wait for PostgreSQL to be healthy
docker-compose ps

# 3. Verify Flyway ran all 5 migrations
docker exec wams-postgres psql -U wams -d wams_db \
  -c "SELECT version, description, success FROM flyway_schema_history ORDER BY version;"

# Expected: V1–V5 all with success=true

# 4. Verify test data
docker exec wams-postgres psql -U wams -d wams_db \
  -c "SELECT COUNT(*) FROM customers; SELECT COUNT(*) FROM devices; SELECT COUNT(*) FROM warranties;"

# Expected: 5, 5, 5

# 5. Test RAG service health
curl http://localhost:8001/health | jq .
# Expected: {"status":"ok","vector_store_count":>0}

# 6. Test warranty query
curl -X POST http://localhost:8001/query \
  -H "Content-Type: application/json" \
  -d '{"query":"Is my Samsung AC compressor covered after 19 months?","product_category":"AC"}' \
  | jq .
# Expected: eligible=true, clause_ref contains "2.1", confidence > 0.7

# 7. Test Java claims service
curl http://localhost:8081/actuator/health | jq .
# Expected: {"status":"UP"}

# 8. Create a test claim
curl -X POST http://localhost:8081/api/v1/claims \
  -H "Content-Type: application/json" \
  -d '{
    "customerId":"11111111-1111-1111-1111-111111111101",
    "deviceSerialNumber":"SA2024KA001",
    "claimType":"WARRANTY_REPAIR",
    "issueDescription":"Compressor not cooling. Room temperature stays at 30C even after 3 hours.",
    "issueCategory":"COMPRESSOR",
    "claimAmountInr":15000.00
  }' | jq .
# Expected: status=SUBMITTED, claimNumber=CLM-2026-xxxxx

# 9. Wait 5 seconds, then retrieve claim — AI fields should now be populated
export CLAIM_ID="<id from step 8>"
sleep 5
curl http://localhost:8081/api/v1/claims/$CLAIM_ID | jq .
# Expected: eligibleFlag=true, aiClauseRef="Clause 2.1", status=ELIGIBLE

# 10. Check claim in PostgreSQL
docker exec wams-postgres psql -U wams -d wams_db \
  -c "SELECT claim_number, status, eligible_flag, ai_clause_ref, ai_confidence FROM claims;"

# 11. Run Python tests
cd wams-ai-services/wams-rag-service
uv run pytest tests/ -v
# Target: all tests pass, 8/10 warranty accuracy queries correct

# 12. Verify Neo4j graph
python neo4j_seed_wams.py
# Expected: all 4 verification queries return data, no errors
```

---

## Week 2 — What Gets Added

| New Service / Feature | Week |
|-----------------------|------|
| wams-rag-service: query rewriting + CrossEncoder reranker | Week 2 |
| wams-rag-service: evidence citations with page numbers | Week 2 |
| wams-claims-service: GET /api/v1/claims (list + filter) | Week 2 |
| wams-claims-service: claim audit log written on every status change | Week 2 |
| PostgreSQL views: claims_summary_v, active_warranties_v | Week 2 |
| Neo4j: grow to 50 nodes, add WarrantyClause → Region relationships | Week 2 |
| wams-agent-service: first LangGraph node (validate_claim) added | Week 2 |

---

*Document: WAMS Week 1 Implementation Specification*
*Version: 1.0 · 23 May 2026 · Shanmugham*
*Next: WAMS_Week2_Implementation_Spec.md*
