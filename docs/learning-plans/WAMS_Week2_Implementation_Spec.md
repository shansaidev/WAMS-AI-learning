# WAMS Week 2 — Implementation Specification
## 30 May – 05 Jun 2026 · wams-rag-service + Neo4j Expansion

> **Purpose:** Engineering blueprint for Week 2.
> Week 1 gave you scaffolds. Week 2 makes `wams-rag-service` fully functional:
> real RAG chain, real embeddings, real ChromaDB, real Docker deployment.
> Every file, class, and SQL row is listed here.

---

## Document Conventions

```
✅ DONE         — implemented and verified
🔨 IN PROGRESS  — started, not yet verified
🔴 NOT STARTED  — not touched yet
⚠️  BLOCKED      — waiting on dependency
```

---

## Week 2 Deliverables — High Level

| # | Deliverable | Type | Target Day | Status |
|---|-------------|------|------------|--------|
| D1 | `wams-rag-service` full project structure | Python | Sat 30 May | 🔴 |
| D2 | Warranty PDF ingestion pipeline + ChromaDB populated | Python | Sun–Mon | 🔴 |
| D3 | LCEL RAG chain: retriever → prompt → LLM → parser | Python | Mon–Tue | 🔴 |
| D4 | FastAPI: `/query` returning `WarrantyQueryResponse` | Python | Tue | 🔴 |
| D5 | FastAPI: `/health` + `/debug/retrieve` endpoints | Python | Tue | 🔴 |
| D6 | Docker image for `wams-rag-service` | DevOps | Thu | 🔴 |
| D7 | All 10 WAMS test queries passing (≥ 8/10) | Test | Thu | 🔴 |
| D8 | Neo4j: expand from 20 → 50 nodes, 5 multi-hop queries | Graph DB | Fri | 🔴 |

---

## C4 Architecture Diagrams

### C4 Level 1 — System Context (unchanged from Week 1)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                      C4 Level 1: System Context                          │
└──────────────────────────────────────────────────────────────────────────┘

         ┌──────────────┐           ┌──────────────┐
         │   Customer   │           │  Field Tech  │
         └──────┬───────┘           └──────┬───────┘
                │ files claim              │ updates job
                ▼                          ▼
      ┌──────────────────────────────────────────────────┐
      │                 WAMS Platform                     │
      │   Warranty registration · Claim processing        │
      │   AMC management · AI-powered decisions           │
      └──────────┬───────────────────┬────────────────────┘
                 │                   │
       ┌─────────▼──────┐  ┌─────────▼──────────────┐
       │  Payment GW     │  │  Notification Service  │
       │  (Razorpay)     │  │  (SMS/Email)           │
       └─────────────────┘  └────────────────────────┘
```

---

### C4 Level 2 — Container Diagram (Week 2 focus: wams-rag-service)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│               C4 Level 2: Container Diagram — Week 2 Scope                   │
└──────────────────────────────────────────────────────────────────────────────┘

  CUSTOMER BROWSER ──────────────────►  API Gateway  [:8080]
                                              │
                         ┌────────────────────┴────────────────────────┐
                         │                                              │
            ┌────────────▼──────────────┐          ┌───────────────────▼──┐
            │  ★ Claims Service          │          │  Customer Service    │
            │  [Java 25 / Spring Boot]   │          │  [:8082] scaffold   │
            │  [:8081]                  │          └──────────────────────┘
            │                           │
            │  POST /api/claims         │          ┌──────────────────────┐
            │  GET  /api/claims/{id}    │          │  Provider Service    │
            │  PUT  /api/claims/{id}/   │          │  [:8083] scaffold   │
            │        status             │          └──────────────────────┘
            └───────────────┬───────────┘
                            │ REST POST /query
                            ▼
            ┌───────────────────────────────────────────────────────────┐
            │  ★★ wams-rag-service  [Python 3.12 / FastAPI]  [:8001]   │
            │                                                           │
            │   POST /query          ← warranty eligibility via RAG     │
            │   POST /debug/retrieve ← see raw retrieval results        │
            │   GET  /health         ← liveness probe                   │
            │                                                           │
            │   LCEL chain: retriever → prompt → Claude → parser        │
            └──────────────┬────────────────────┬────────────────────────┘
                           │                    │
            ┌──────────────▼──────┐  ┌──────────▼─────────────────────┐
            │  ★★ ChromaDB         │  │  Anthropic API                │
            │  (embedded in rag-  │  │  claude-sonnet-4-6            │
            │   service container) │  │  (HTTPS, external)            │
            │  warranty clauses   │  └────────────────────────────────┘
            │  embedded + stored  │
            └─────────────────────┘

            ┌─────────────────────────────────────────────────┐
            │  ★ PostgreSQL 16  [:5432]                        │
            │  wams_db: customers, devices, warranties,        │
            │           claims, claim_audit_log               │
            └─────────────────────────────────────────────────┘

            ┌─────────────────────────────────────────────────┐
            │  ★★ Neo4j Aura (cloud)                           │
            │  50+ nodes: Customer, Device, Warranty,          │
            │  WarrantyClause, ServiceProvider, Region         │
            │  Multi-hop Cypher queries                        │
            └─────────────────────────────────────────────────┘

  ★ = Week 1 deliverable     ★★ = Week 2 deliverable
```

---

### C4 Level 3 — Component: wams-rag-service (expanded)

```
┌───────────────────────────────────────────────────────────────────────────┐
│               C4 Level 3: wams-rag-service  [:8001]                       │
└───────────────────────────────────────────────────────────────────────────┘

  Java ClaimsService (REST)
        │  POST /query
        ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │                        FastAPI Router                               │
  │  POST /query → query_warranty(WarrantyQueryRequest)                 │
  │  POST /debug/retrieve → debug_retrieve(query, k)                    │
  │  GET  /health → health()                                            │
  └──────────────────────────────────┬──────────────────────────────────┘
                                     │
                                     ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │                     warranty_rag_chain (LCEL)                       │
  │                                                                     │
  │  ┌──────────────┐  ┌────────────────┐  ┌──────────┐  ┌─────────┐  │
  │  │  Retriever   │→ │  ChatPrompt    │→ │  Claude  │→ │ JSON    │  │
  │  │  (ChromaDB   │  │  Template      │  │  LLM     │  │ Output  │  │
  │  │   k=4 docs)  │  │  (system +     │  │  (sonnet)│  │ Parser  │  │
  │  │              │  │   human msgs)  │  │          │  │         │  │
  │  └──────────────┘  └────────────────┘  └──────────┘  └─────────┘  │
  │       │                                                    │        │
  │       ▼                                                    ▼        │
  │  ┌──────────────┐                              ┌──────────────────┐ │
  │  │  ChromaDB    │                              │ WarrantyDecision │ │
  │  │  vectorstore │                              │ (Pydantic)       │ │
  │  │  (HuggingFace│                              │ eligible, reason,│ │
  │  │   embeddings)│                              │ clause_ref,      │ │
  │  └──────────────┘                              │ confidence,      │ │
  │                                                │ suggested_action │ │
  │  ┌──────────────────────────────────┐          └──────────────────┘ │
  │  │  Pydantic Models                 │                               │
  │  │  WarrantyQueryRequest            │                               │
  │  │  WarrantyQueryResponse           │                               │
  │  └──────────────────────────────────┘                               │
  │                                                                     │
  │  ┌──────────────────────────────────┐                               │
  │  │  Settings (pydantic-settings)    │                               │
  │  │  ANTHROPIC_API_KEY               │                               │
  │  │  CHROMA_PERSIST_DIR              │                               │
  │  │  EMBEDDING_MODEL                 │                               │
  │  │  LLM_MODEL / MAX_TOKENS          │                               │
  │  └──────────────────────────────────┘                               │
  └─────────────────────────────────────────────────────────────────────┘
```

---

### C4 Level 3 — Component: ClaimsService (Week 2 additions)

```
New in Week 2: AiGateway calls wams-rag-service and stores audit trail

┌────────────────────────────────────────────────────────────────────────┐
│                   ClaimsService  [:8081]                               │
│                                                                        │
│  ┌────────────────┐   ┌───────────────┐   ┌────────────────────────┐  │
│  │ ClaimController│   │ ClaimService  │   │ ClaimAuditLogRepository│  │
│  │ @RestController│──►│ @Service      │──►│ JpaRepository          │  │
│  └────────────────┘   │               │   │ save(ClaimAuditLog)    │  │
│                        │  createClaim  │   └────────────────────────┘  │
│                        │  ★★ processWith                              │  │
│                        │     AiDecision│                               │  │
│                        └──────┬────────┘                               │
│                               │                                        │
│                    ┌──────────▼──────────────────────────────────┐    │
│                    │  ★★ AiGateway  @Component                   │    │
│                    │                                              │    │
│                    │  // new in Week 2                            │    │
│                    │  WarrantyDecisionResponse queryRag(Claim c)  │    │
│                    │    → POST http://localhost:8001/query        │    │
│                    │    → parse JSON response                     │    │
│                    │    → update claim.eligibleFlag               │    │
│                    │    → insert claim_audit_log row              │    │
│                    └──────────────────────────────────────────────┘    │
└────────────────────────────────────────────────────────────────────────┘
```

---

### C4 Level 4 — Key Classes and Files

```
┌────────────────────────────────────────────────────────────────────────┐
│                C4 Level 4: Week 2 Classes + Files                      │
└────────────────────────────────────────────────────────────────────────┘

PYTHON (wams-rag-service)
  app/
    main.py                  FastAPI app, lifespan hook
    rag_chain.py             LCEL pipeline (retriever|prompt|llm|parser)
    models.py                WarrantyQueryRequest, WarrantyQueryResponse
    config.py                Settings via pydantic-settings + .env
  scripts/
    ingest_warranty_docs.py  PyPDFLoader → splitter → embed → ChromaDB
  tests/
    test_10_queries.py       10 WAMS test cases via httpx

JAVA (wams-platform / claims-service)
  model/
    ClaimAuditLog.java       ★★ NEW — JPA entity for AI decision audit trail
  service/
    AiGateway.java           ★★ NEW — HTTP client to wams-rag-service
    ClaimService.java        ★★ UPDATED — calls AiGateway after claim creation
  dto/
    WarrantyDecisionRequest.java   ★★ NEW
    WarrantyDecisionResponse.java  ★★ NEW

SQL
  V2__claim_audit_log.sql    ★★ NEW — Flyway migration for audit log table

DEVOPS
  docker-compose.yml         ★★ UPDATED — adds wams-rag-service container
  wams-rag-service/
    Dockerfile               ★★ NEW
    .env.example             ★★ NEW
```

---

## Python Files — Full Content

### `wams-rag-service/app/config.py`

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    anthropic_api_key: str
    chroma_persist_dir: str = "./data/chroma"
    chroma_collection: str = "wams_warranty_clauses"
    embedding_model: str = "sentence-transformers/all-MiniLM-L6-v2"
    llm_model: str = "claude-sonnet-4-6"
    llm_max_tokens: int = 1024
    retriever_k: int = 4
    confidence_threshold_auto: float = 0.85
    confidence_threshold_review: float = 0.65

    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

settings = Settings()
```

### `wams-rag-service/app/models.py`

```python
from pydantic import BaseModel, Field
from typing import Literal

class WarrantyQueryRequest(BaseModel):
    product: str
    brand: str
    purchase_date: str       # ISO: YYYY-MM-DD
    claim_date: str          # ISO: YYYY-MM-DD
    issue: str
    region: str
    claim_id: str | None = None

    model_config = {
        "json_schema_extra": {
            "example": {
                "product": "1.5 Ton Split AC AR18BYNZABE",
                "brand": "Samsung",
                "purchase_date": "2024-10-15",
                "claim_date": "2026-05-30",
                "issue": "Compressor not cooling",
                "region": "Tamil Nadu",
                "claim_id": "CLM-2026-0042",
            }
        }
    }

class WarrantyQueryResponse(BaseModel):
    eligible: bool
    reason: str
    clause_ref: str
    confidence: float = Field(ge=0.0, le=1.0)
    suggested_action: Literal["APPROVE", "REJECT", "ESCALATE", "FRAUD_REVIEW"]
```

### `wams-rag-service/app/rag_chain.py`

```python
from langchain_anthropic import ChatAnthropic
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import JsonOutputParser
from app.config import settings
from app.models import WarrantyQueryResponse

SYSTEM_PROMPT = """You are a warranty eligibility expert for WAMS (Warranty and AMC Management System).
You assess claims ONLY using the warranty clauses provided in context.
Do NOT use general knowledge — if context lacks the answer, set confidence below 0.6 and action to ESCALATE.

Respond with valid JSON only:
{
  "eligible": <bool>,
  "reason": "<explanation citing specific clause>",
  "clause_ref": "<clause number/name>",
  "confidence": <0.0–1.0>,
  "suggested_action": "<APPROVE|REJECT|ESCALATE|FRAUD_REVIEW>"
}"""

HUMAN_TEMPLATE = """WARRANTY CLAUSES (retrieved from knowledge base):
{context}

CLAIM DETAILS:
Product: {product}
Brand: {brand}
Purchase date: {purchase_date}
Claim date: {claim_date}
Issue reported: {issue}
Region: {region}

Assess warranty eligibility."""

# ── Embeddings + vectorstore ────────────────────────────────────────────────
embeddings = HuggingFaceEmbeddings(model_name=settings.embedding_model)

vectorstore = Chroma(
    persist_directory=settings.chroma_persist_dir,
    embedding_function=embeddings,
    collection_name=settings.chroma_collection,
)

retriever = vectorstore.as_retriever(
    search_type="similarity",
    search_kwargs={"k": settings.retriever_k},
)

# ── LLM + prompt ────────────────────────────────────────────────────────────
llm = ChatAnthropic(
    model=settings.llm_model,
    max_tokens=settings.llm_max_tokens,
    api_key=settings.anthropic_api_key,
)

prompt = ChatPromptTemplate.from_messages([
    ("system", SYSTEM_PROMPT),
    ("human", HUMAN_TEMPLATE),
])

parser = JsonOutputParser(pydantic_object=WarrantyQueryResponse)

# ── Helper ────────────────────────────────────────────────────────────────
def format_docs(docs) -> str:
    return "\n\n".join(
        f"[{d.metadata.get('source','?')} p.{d.metadata.get('page','?')}]\n{d.page_content}"
        for d in docs
    )

def build_query(claim: dict) -> str:
    return f"{claim['brand']} {claim['product']} {claim['issue']} warranty India"

# ── LCEL chain ───────────────────────────────────────────────────────────
warranty_rag_chain = (
    {
        "context":       lambda x: format_docs(retriever.invoke(build_query(x))),
        "product":       lambda x: x["product"],
        "brand":         lambda x: x["brand"],
        "purchase_date": lambda x: x["purchase_date"],
        "claim_date":    lambda x: x["claim_date"],
        "issue":         lambda x: x["issue"],
        "region":        lambda x: x["region"],
    }
    | prompt
    | llm
    | parser
)
```

### `wams-rag-service/app/main.py`

```python
from fastapi import FastAPI, HTTPException
from contextlib import asynccontextmanager
from app.models import WarrantyQueryRequest, WarrantyQueryResponse
from app.rag_chain import warranty_rag_chain, retriever, format_docs
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("wams-rag")

@asynccontextmanager
async def lifespan(app: FastAPI):
    logger.info("wams-rag-service starting — verifying ChromaDB...")
    count = vectorstore._collection.count() if hasattr(vectorstore, "_collection") else "?"
    logger.info(f"ChromaDB ready — {count} chunks loaded")
    yield
    logger.info("wams-rag-service shutdown")

from app.rag_chain import vectorstore   # after import to avoid circular

app = FastAPI(
    title="WAMS RAG Service",
    description="Warranty eligibility via RAG + Claude",
    version="0.2.0",
    lifespan=lifespan,
)

@app.get("/health")
async def health():
    return {"status": "ok", "service": "wams-rag-service", "version": "0.2.0"}

@app.post("/query", response_model=WarrantyQueryResponse)
async def query_warranty(request: WarrantyQueryRequest):
    try:
        result = warranty_rag_chain.invoke(request.model_dump())
        logger.info(
            f"claim={request.claim_id} eligible={result['eligible']} "
            f"confidence={result['confidence']:.2f} action={result['suggested_action']}"
        )
        return WarrantyQueryResponse(**result)
    except Exception as e:
        logger.error(f"RAG chain error for claim={request.claim_id}: {e}")
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/debug/retrieve")
async def debug_retrieve(query: str, k: int = 4):
    """Debug: see raw retrieval results. Not exposed in production."""
    docs = retriever.invoke(query)
    return {
        "query": query,
        "retrieved_count": len(docs),
        "chunks": [
            {"content": d.page_content[:300], "metadata": d.metadata}
            for d in docs
        ]
    }
```

### `wams-rag-service/scripts/ingest_warranty_docs.py`

```python
"""
Run once to embed warranty PDFs into ChromaDB.
Re-run if you add new source documents.
"""
import sys
from pathlib import Path
from langchain_community.document_loaders import PyPDFLoader, TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings

DATA_DIR = Path(__file__).parent.parent / "data"
CHROMA_DIR = DATA_DIR / "chroma"

SOURCES = [
    (DATA_DIR / "samsung_warranty_india_2024.pdf", {"brand": "Samsung", "doc_type": "warranty"}),
    (DATA_DIR / "lg_warranty_india_2024.pdf",      {"brand": "LG",      "doc_type": "warranty"}),
    (DATA_DIR / "wams_warranty_clauses.txt",        {"brand": "WAMS",    "doc_type": "clauses"}),
]

def ingest():
    docs = []
    for path, meta in SOURCES:
        if not path.exists():
            print(f"  ⚠️  Skipping {path.name} — file not found")
            continue
        loader = PyPDFLoader(str(path)) if path.suffix == ".pdf" else TextLoader(str(path))
        pages = loader.load()
        for p in pages:
            p.metadata.update(meta)
            p.metadata["source"] = path.name
        docs.extend(pages)
        print(f"  Loaded {len(pages)} pages from {path.name}")

    if not docs:
        print("ERROR: No source documents found. Add PDFs to data/ directory.")
        sys.exit(1)

    splitter = RecursiveCharacterTextSplitter(
        chunk_size=500, chunk_overlap=50,
        separators=["\n\n", "\n", ". ", " "],
    )
    chunks = splitter.split_documents(docs)
    print(f"  Split into {len(chunks)} chunks")

    embeddings = HuggingFaceEmbeddings(
        model_name="sentence-transformers/all-MiniLM-L6-v2"
    )
    vectorstore = Chroma.from_documents(
        documents=chunks,
        embedding=embeddings,
        persist_directory=str(CHROMA_DIR),
        collection_name="wams_warranty_clauses",
    )
    vectorstore.persist()
    print(f"  ✅ ChromaDB populated: {len(chunks)} chunks at {CHROMA_DIR}")

if __name__ == "__main__":
    print("Ingesting WAMS warranty documents...")
    ingest()
```

---

## Java Files — Week 2 Additions

### `ClaimAuditLog.java` — new JPA entity

```java
package com.wams.claims.model;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "claim_audit_log")
public class ClaimAuditLog {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "claim_id", nullable = false)
    private Long claimId;

    @Column(name = "claim_number", nullable = false, length = 50)
    private String claimNumber;

    @Column(name = "ai_eligible")
    private Boolean aiEligible;

    @Column(name = "ai_reason", columnDefinition = "TEXT")
    private String aiReason;

    @Column(name = "ai_clause_ref", length = 200)
    private String aiClauseRef;

    @Column(name = "ai_confidence")
    private Double aiConfidence;

    @Column(name = "ai_suggested_action", length = 20)
    private String aiSuggestedAction;

    @Column(name = "audit_timestamp", nullable = false)
    private LocalDateTime auditTimestamp = LocalDateTime.now();

    @Column(name = "rag_service_version", length = 20)
    private String ragServiceVersion;

    // Constructors, getters, setters
    public ClaimAuditLog() {}

    public static ClaimAuditLog from(Long claimId, String claimNumber,
                                      WarrantyDecisionResponse decision) {
        ClaimAuditLog log = new ClaimAuditLog();
        log.claimId = claimId;
        log.claimNumber = claimNumber;
        log.aiEligible = decision.eligible();
        log.aiReason = decision.reason();
        log.aiClauseRef = decision.clauseRef();
        log.aiConfidence = decision.confidence();
        log.aiSuggestedAction = decision.suggestedAction();
        log.ragServiceVersion = "0.2.0";
        return log;
    }

    // Getters (omitted for brevity — generate with IDE or use Lombok @Getter)
}
```

### `WarrantyDecisionRequest.java` — DTO

```java
package com.wams.claims.dto;

import com.fasterxml.jackson.annotation.JsonProperty;

public record WarrantyDecisionRequest(
    String product,
    String brand,
    @JsonProperty("purchase_date") String purchaseDate,
    @JsonProperty("claim_date") String claimDate,
    String issue,
    String region,
    @JsonProperty("claim_id") String claimId
) {}
```

### `WarrantyDecisionResponse.java` — DTO

```java
package com.wams.claims.dto;

import com.fasterxml.jackson.annotation.JsonProperty;

public record WarrantyDecisionResponse(
    boolean eligible,
    String reason,
    @JsonProperty("clause_ref") String clauseRef,
    double confidence,
    @JsonProperty("suggested_action") String suggestedAction
) {}
```

### `AiGateway.java` — HTTP client to wams-rag-service

```java
package com.wams.claims.service;

import com.wams.claims.dto.WarrantyDecisionRequest;
import com.wams.claims.dto.WarrantyDecisionResponse;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Component
public class AiGateway {

    private final RestClient restClient;

    public AiGateway(
            @Value("${wams.rag-service.url:http://localhost:8001}") String ragServiceUrl) {
        this.restClient = RestClient.builder()
                .baseUrl(ragServiceUrl)
                .defaultHeader("Content-Type", MediaType.APPLICATION_JSON_VALUE)
                .build();
    }

    public WarrantyDecisionResponse queryWarrantyEligibility(WarrantyDecisionRequest request) {
        return restClient.post()
                .uri("/query")
                .contentType(MediaType.APPLICATION_JSON)
                .body(request)
                .retrieve()
                .body(WarrantyDecisionResponse.class);
    }

    public boolean isHealthy() {
        try {
            restClient.get().uri("/health").retrieve().toBodilessEntity();
            return true;
        } catch (Exception e) {
            return false;
        }
    }
}
```

### `ClaimService.java` — updated to call AiGateway

```java
package com.wams.claims.service;

import com.wams.claims.dto.WarrantyDecisionRequest;
import com.wams.claims.dto.WarrantyDecisionResponse;
import com.wams.claims.model.Claim;
import com.wams.claims.model.ClaimAuditLog;
import com.wams.claims.model.ClaimStatus;
import com.wams.claims.repository.ClaimAuditLogRepository;
import com.wams.claims.repository.ClaimRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

@Service
public class ClaimService {

    private static final Logger log = LoggerFactory.getLogger(ClaimService.class);

    private final ClaimRepository claimRepository;
    private final ClaimAuditLogRepository auditLogRepository;
    private final AiGateway aiGateway;

    public ClaimService(ClaimRepository claimRepository,
                        ClaimAuditLogRepository auditLogRepository,
                        AiGateway aiGateway) {
        this.claimRepository = claimRepository;
        this.auditLogRepository = auditLogRepository;
        this.aiGateway = aiGateway;
    }

    @Transactional
    public Claim createClaim(Claim claim) {
        claim.setStatus(ClaimStatus.AI_PROCESSING);
        Claim saved = claimRepository.save(claim);

        // ★★ NEW in Week 2: call RAG service for warranty eligibility
        try {
            WarrantyDecisionRequest ragRequest = toRagRequest(saved);
            WarrantyDecisionResponse decision = aiGateway.queryWarrantyEligibility(ragRequest);

            // Update claim with AI decision
            saved.setEligibleFlag(decision.eligible());
            saved.setStatus(mapActionToStatus(decision.suggestedAction()));
            saved.setFraudScore(decision.suggestedAction().equals("FRAUD_REVIEW") ? 0.78 : 0.0);
            claimRepository.save(saved);

            // Write audit trail
            ClaimAuditLog auditLog = ClaimAuditLog.from(saved.getId(), saved.getClaimNumber(), decision);
            auditLogRepository.save(auditLog);

            log.info("AI decision for claim {}: eligible={} confidence={}",
                     saved.getClaimNumber(), decision.eligible(), decision.confidence());

        } catch (Exception e) {
            // AI gateway failure → escalate, don't lose the claim
            log.error("AiGateway call failed for claim {}: {}", saved.getClaimNumber(), e.getMessage());
            saved.setStatus(ClaimStatus.ESCALATED);
            claimRepository.save(saved);
        }

        return saved;
    }

    private WarrantyDecisionRequest toRagRequest(Claim claim) {
        return new WarrantyDecisionRequest(
            claim.getDevice().getModel(),
            claim.getDevice().getBrand(),
            claim.getDevice().getPurchaseDate().format(DateTimeFormatter.ISO_LOCAL_DATE),
            LocalDate.now().format(DateTimeFormatter.ISO_LOCAL_DATE),
            claim.getIssueDescription(),
            claim.getDevice().getRegion(),
            claim.getClaimNumber()
        );
    }

    private ClaimStatus mapActionToStatus(String action) {
        return switch (action) {
            case "APPROVE"      -> ClaimStatus.APPROVED;
            case "REJECT"       -> ClaimStatus.REJECTED;
            case "FRAUD_REVIEW" -> ClaimStatus.FRAUD_REVIEW;
            default             -> ClaimStatus.ESCALATED;
        };
    }
}
```

---

## SQL Migrations

### `V2__claim_audit_log.sql` — Flyway migration

```sql
-- V2__claim_audit_log.sql
-- Stores AI warranty eligibility decisions for audit, compliance, and retraining

CREATE TABLE claim_audit_log (
    id                  BIGSERIAL PRIMARY KEY,
    claim_id            BIGINT       NOT NULL REFERENCES claims(id),
    claim_number        VARCHAR(50)  NOT NULL,
    ai_eligible         BOOLEAN,
    ai_reason           TEXT,
    ai_clause_ref       VARCHAR(200),
    ai_confidence       DECIMAL(4,3) CHECK (ai_confidence BETWEEN 0.000 AND 1.000),
    ai_suggested_action VARCHAR(20)  CHECK (ai_suggested_action IN
                            ('APPROVE','REJECT','ESCALATE','FRAUD_REVIEW')),
    audit_timestamp     TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    rag_service_version VARCHAR(20)
);

CREATE INDEX idx_audit_claim_id ON claim_audit_log(claim_id);
CREATE INDEX idx_audit_timestamp ON claim_audit_log(audit_timestamp DESC);
CREATE INDEX idx_audit_action ON claim_audit_log(ai_suggested_action);

COMMENT ON TABLE claim_audit_log IS
    'AI warranty eligibility decisions — immutable audit trail per claim';
COMMENT ON COLUMN claim_audit_log.ai_confidence IS
    '0.0–1.0; < 0.65 triggers ESCALATE regardless of eligible flag';
```

### `V3__devices_add_region.sql` — Flyway migration

```sql
-- V3__devices_add_region.sql
-- Add region column to devices for multi-state warranty lookup

ALTER TABLE devices ADD COLUMN IF NOT EXISTS region VARCHAR(100) DEFAULT 'Tamil Nadu';

UPDATE devices SET region = 'Tamil Nadu' WHERE region IS NULL;

ALTER TABLE devices ALTER COLUMN region SET NOT NULL;

COMMENT ON COLUMN devices.region IS 'State/region for warranty jurisdiction';
```

---

## Docker Setup

### `wams-rag-service/Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Install uv
RUN pip install uv

# Copy dependency files
COPY pyproject.toml uv.lock* ./

# Install dependencies (no dev extras)
RUN uv sync --no-dev

# Copy application code
COPY app/ ./app/
COPY scripts/ ./scripts/

# ChromaDB data volume mount point
VOLUME ["/app/data"]

ENV PYTHONPATH=/app
ENV PYTHONUNBUFFERED=1

EXPOSE 8001

CMD ["uv", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8001"]
```

### `wams-rag-service/.env.example`

```bash
ANTHROPIC_API_KEY=sk-ant-your-key-here
CHROMA_PERSIST_DIR=./data/chroma
CHROMA_COLLECTION=wams_warranty_clauses
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
LLM_MODEL=claude-sonnet-4-6
LLM_MAX_TOKENS=1024
RETRIEVER_K=4
```

### `docker-compose.yml` — updated with wams-rag-service

```yaml
version: "3.9"

services:

  postgres:
    image: postgres:16-alpine
    container_name: wams-postgres
    environment:
      POSTGRES_DB: wams_db
      POSTGRES_USER: wams
      POSTGRES_PASSWORD: wams_local_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U wams -d wams_db"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ── Week 2 addition ─────────────────────────────────────────────────
  wams-rag-service:
    build:
      context: ../wams-ai-services/wams-rag-service
      dockerfile: Dockerfile
    container_name: wams-rag-service
    ports:
      - "8001:8001"
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
    volumes:
      - rag_chroma_data:/app/data/chroma
    depends_on:
      - postgres
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8001/health || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 3
    restart: unless-stopped
  # ────────────────────────────────────────────────────────────────────

  claims-service:
    build:
      context: ../wams-platform/claims-service
    container_name: wams-claims
    ports:
      - "8081:8081"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/wams_db
      SPRING_DATASOURCE_USERNAME: wams
      SPRING_DATASOURCE_PASSWORD: wams_local_dev
      WAMS_RAG_SERVICE_URL: http://wams-rag-service:8001
    depends_on:
      postgres:
        condition: service_healthy
      wams-rag-service:
        condition: service_healthy

volumes:
  postgres_data:
  rag_chroma_data:
```

---

## Curl Verification Commands

```bash
# ── wams-rag-service ─────────────────────────────────────────────────────────

# 1. Health check
curl -s http://localhost:8001/health | python -m json.tool
# Expected: {"status": "ok", "service": "wams-rag-service", "version": "0.2.0"}

# 2. Warranty query — Samsung compressor (should APPROVE)
curl -s -X POST http://localhost:8001/query \
  -H "Content-Type: application/json" \
  -d '{
    "product": "1.5 Ton Split AC AR18BYNZABE",
    "brand": "Samsung",
    "purchase_date": "2024-10-15",
    "claim_date": "2026-05-30",
    "issue": "Compressor not cooling",
    "region": "Tamil Nadu",
    "claim_id": "CLM-2026-0042"
  }' | python -m json.tool

# Expected:
# {
#   "eligible": true,
#   "reason": "...",
#   "clause_ref": "3.1 Compressor Coverage",
#   "confidence": 0.92,
#   "suggested_action": "APPROVE"
# }

# 3. Warranty query — expired gas coverage (should REJECT)
curl -s -X POST http://localhost:8001/query \
  -H "Content-Type: application/json" \
  -d '{
    "product": "1.5T Window 185DZA",
    "brand": "Voltas",
    "purchase_date": "2023-06-01",
    "claim_date": "2026-05-30",
    "issue": "Gas leakage",
    "region": "Maharashtra",
    "claim_id": "CLM-2026-0043"
  }' | python -m json.tool

# Expected: {"eligible": false, "suggested_action": "REJECT"}

# 4. Debug retrieval — see what ChromaDB returns
curl -s "http://localhost:8001/debug/retrieve?query=Samsung+compressor+warranty&k=3" \
  | python -m json.tool

# ── PostgreSQL audit trail ───────────────────────────────────────────────────

# 5. Check audit log after claims go through
psql -U wams -d wams_db -c "SELECT claim_number, ai_eligible, ai_confidence, ai_suggested_action FROM claim_audit_log ORDER BY audit_timestamp DESC LIMIT 5;"

# ── Claims service (end-to-end) ──────────────────────────────────────────────

# 6. Submit a claim — should trigger AI decision automatically
curl -s -X POST http://localhost:8081/api/claims \
  -H "Content-Type: application/json" \
  -d '{
    "claimType": "WARRANTY",
    "issueDescription": "Compressor not cooling after 18 months",
    "deviceId": 1
  }' | python -m json.tool

# Expected: claim returned with status=APPROVED or ESCALATED (not PENDING)
# and eligibleFlag=true

# ── Docker ──────────────────────────────────────────────────────────────────

# 7. Verify all containers running
docker compose ps

# 8. View RAG service logs
docker compose logs wams-rag-service --tail=50

# ── Neo4j ───────────────────────────────────────────────────────────────────

# 9. Count all nodes (via Neo4j Browser or cypher-shell)
# MATCH (n) RETURN labels(n) AS type, count(n) AS count ORDER BY count DESC;
# Expected: WarrantyClause: 20, ServiceProvider: 10, ...total >= 50

# 10. Multi-hop query — find best provider for a Samsung claim in Tamil Nadu
# MATCH (d:Device {brand:"Samsung"})<-[:CERTIFIED_FOR]-(sp:ServiceProvider)
#       -[:OPERATES_IN]->(r:Region {name:"Tamil Nadu"})
# RETURN sp.name, sp.rating ORDER BY sp.rating DESC LIMIT 1;
```

---

## Week 2 Status Checklist

### Python — wams-rag-service

| Item | Status |
|------|--------|
| Project structure created (`app/`, `scripts/`, `tests/`, `data/`) | 🔴 |
| `pyproject.toml` with all dependencies (langchain, chromadb, etc.) | 🔴 |
| `.env` with `ANTHROPIC_API_KEY` set | 🔴 |
| `config.py` — Settings loading from .env | 🔴 |
| `models.py` — `WarrantyQueryRequest` + `WarrantyQueryResponse` | 🔴 |
| `rag_chain.py` — embeddings, vectorstore, LCEL chain | 🔴 |
| `main.py` — FastAPI with lifespan, /health, /query, /debug/retrieve | 🔴 |
| `ingest_warranty_docs.py` — ran, ChromaDB populated | 🔴 |
| `GET /health` returns `{"status": "ok"}` | 🔴 |
| `POST /query` returns valid `WarrantyQueryResponse` JSON | 🔴 |
| `POST /debug/retrieve` returns chunks with metadata | 🔴 |
| All 10 test cases: ≥ 8/10 passing | 🔴 |
| Dockerfile — image builds cleanly | 🔴 |
| docker-compose — container starts, health check green | 🔴 |

### Java — ClaimsService updates

| Item | Status |
|------|--------|
| `WarrantyDecisionRequest.java` record created | 🔴 |
| `WarrantyDecisionResponse.java` record created | 🔴 |
| `AiGateway.java` — `queryWarrantyEligibility()` implemented | 🔴 |
| `ClaimAuditLog.java` entity + `ClaimAuditLogRepository` | 🔴 |
| `ClaimService.java` — calls AiGateway after claim creation | 🔴 |
| `V2__claim_audit_log.sql` — Flyway migration runs cleanly | 🔴 |
| `V3__devices_add_region.sql` — column added | 🔴 |
| End-to-end: `POST /api/claims` → AI decision → audit log written | 🔴 |

### Neo4j

| Item | Status |
|------|--------|
| 20 WarrantyClause nodes created | 🔴 |
| 10 ServiceProvider nodes created | 🔴 |
| Relationships: COVERED_BY, OPERATES_IN, CERTIFIED_FOR | 🔴 |
| Total node count ≥ 50 | 🔴 |
| Q1: Provider for Samsung AC in Tamil Nadu — returns results | 🔴 |
| Q2: Customer → Device → WarrantyClause path | 🔴 |
| Q3: Claims hitting EXCLUSION clauses | 🔴 |
| Q4: Highest-rated provider by brand + region | 🔴 |
| Q5: 3-hop path query returning data | 🔴 |

---

*Version: 1.0 · 30 May 2026 · Shanmugham*
