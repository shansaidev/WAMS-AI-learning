# WAMS Week 5 — Implementation Specification
## 22–28 Jun 2026 · wams-graphrag-service + wams-mcp-server

> **Purpose:** Engineering blueprint for Week 5.
> Two new Python services launch: `wams-graphrag-service` (hybrid Neo4j + ChromaDB retrieval)
> and `wams-mcp-server` (4 read-only WAMS tools via MCP protocol).

---

## Document Conventions

```
✅ DONE         — implemented and verified
🔨 IN PROGRESS  — started, not yet verified
🔴 NOT STARTED  — not touched yet
⚠️  BLOCKED      — waiting on dependency
```

---

## Week 5 Deliverables — High Level

| # | Deliverable | Type | Target Day | Status |
|---|-------------|------|------------|--------|
| D1 | `wams-graphrag-service` project scaffold | Python | Mon 22 Jun | 🔴 |
| D2 | `GraphRetriever` — async Neo4j driver, 3 Cypher query methods | Python | Tue–Wed | 🔴 |
| D3 | `VectorRetriever` — ChromaDB reuse from wams-rag-service | Python | Tue 23 Jun | 🔴 |
| D4 | `HybridMerger` — parallel retrieve, merge, rerank, LLM generate | Python | Wed 24 Jun | 🔴 |
| D5 | FastAPI: `/find-warranty-coverage` + `/find-service-provider` + `/health` | Python | Wed 24 Jun | 🔴 |
| D6 | `GraphRAGResponse` schema with `reasoning_path` | Python | Wed 24 Jun | 🔴 |
| D7 | Docker image + docker-compose entry for wams-graphrag-service | DevOps | Sat 27 Jun | 🔴 |
| D8 | All 10 WAMS GraphRAG test queries passing | Test | Sat 27 Jun | 🔴 |
| D9 | `wams-mcp-server` project scaffold | Python | Thu 25 Jun | 🔴 |
| D10 | All 4 MCP tools registered with correct input schemas | Python | Fri–Sun | 🔴 |
| D11 | `wams_mcp_audit_log` PostgreSQL table + write after every tool call | SQL + Python | Fri 26 Jun | 🔴 |
| D12 | MCP server tested from Claude Code (all 4 tools callable) | Test | Sun 28 Jun | 🔴 |

---

## C4 Level 2 — Container Diagram (Week 5 — 2 new services)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           C4 Level 2: Containers (Week 5)                    │
└──────────────────────────────────────────────────────────────────────────────┘

  Java Layer
   └── ClaimsService :8081 ──→ wams-agent-service :8002

  Python AI Layer
   ├── wams-rag-service     :8001  [Agentic RAG — Week 4 version]
   ├── wams-agent-service   :8002  [LangGraph claim workflow — Week 3]
   ├── wams-graphrag-service :8003  [NEW: hybrid Neo4j + vector retrieval]
   └── wams-mcp-server      :8004  [NEW: 4 read-only WAMS tools via MCP]

  External Clients
   └── Claude Code ──MCP protocol──→ wams-mcp-server :8004

  Data Layer
   ├── PostgreSQL     :5432  [WAMS business data + audit logs]
   ├── ChromaDB       :local [shared by wams-rag-service + wams-graphrag-service]
   └── Neo4j Aura     :cloud [100 nodes — used by wams-graphrag-service]
```

---

## C4 Level 3 — Component Diagram: wams-graphrag-service

```
┌────────────────────────────────────────────────────────────────────────────┐
│  wams-graphrag-service  (FastAPI + Neo4j + ChromaDB)                        │
│                                                                              │
│  API Layer (main.py)                                                         │
│   POST /find-warranty-coverage   → hybrid retrieval pipeline                 │
│   POST /find-service-provider    → graph traversal only                      │
│   GET  /health                                                               │
│                                                                              │
│  Retrieval Layer                                                             │
│   vector_retriever.py   → ChromaDB similarity_search (k=6)                  │
│   graph_retriever.py    → Neo4j async driver, 3 Cypher methods               │
│     ·find_providers_for_customer(customer_id)                                │
│     ·get_warranty_clauses_for_device(serial_number)                          │
│     ·get_claim_decision_path(claim_id)                                       │
│   hybrid_merger.py      → asyncio.gather both → rerank → LLM generate       │
│                                                                              │
│  Models                                                                      │
│   schemas.py → GraphRAGResponse (answer, clause_ref, reasoning_path)        │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## C4 Level 3 — Component Diagram: wams-mcp-server

```
┌────────────────────────────────────────────────────────────────────────────┐
│  wams-mcp-server  (MCP Python SDK + FastAPI)                                │
│                                                                              │
│  MCP Layer (server.py)                                                       │
│   list_tools()   → exposes 4 tool schemas                                   │
│   call_tool()    → routes to tool handler + writes audit log                │
│                                                                              │
│  Tool Handlers                                                               │
│   get_warranty_status(serial_number)                                         │
│     → SELECT from devices + warranties + warranty_clauses (read-only)        │
│   find_service_providers(city, skill, language)                              │
│     → SELECT from service_providers_v (read-only view)                      │
│   get_amc_details(customer_id)                                               │
│     → SELECT from amc_contracts (read-only)                                  │
│   check_claim_history(customer_id)                                           │
│     → SELECT from claims_summary_v (read-only view)                         │
│                                                                              │
│  Security                                                                    │
│   audit_log → wams_mcp_audit_log (PostgreSQL) — every call logged           │
│   allowlist → skill parameter: only ["AC","WM","REF","Elec"]                │
│   read-only → all queries SELECT only, no INSERT/UPDATE/DELETE               │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## C4 Level 4 — Code: Complete File Listing

### `wams-graphrag-service/models/schemas.py`

```python
from pydantic import BaseModel, Field
from typing import Optional

class GraphPath(BaseModel):
    nodes: list[str] = Field(description="Entity names in traversal order")
    relationships: list[str] = Field(description="Relationship types between nodes")
    cypher_summary: str = Field(description="Human-readable description of Cypher used")

class ServiceProviderResult(BaseModel):
    name: str
    city: str
    rating: float
    certified_brands: list[str]

class GraphRAGResponse(BaseModel):
    answer: str
    eligible: Optional[bool] = None
    clause_ref: str = Field(min_length=3)
    confidence: float = Field(ge=0.0, le=1.0)
    source_snippet: str = Field(min_length=5)
    reasoning_path: Optional[GraphPath] = None
    providers: list[ServiceProviderResult] = Field(default_factory=list)
    retrieval_methods_used: list[str] = Field(default_factory=list)

class FindWarrantyCoverageRequest(BaseModel):
    query: str
    serial_number: Optional[str] = None
    customer_id: Optional[str] = None

class FindServiceProviderRequest(BaseModel):
    customer_id: Optional[str] = None
    city: Optional[str] = None
    skill: Optional[str] = None
    language: Optional[str] = None
```

### `wams-graphrag-service/retrieval/graph_retriever.py`

```python
from neo4j import AsyncGraphDatabase
from typing import Optional
import logging

logger = logging.getLogger(__name__)

class GraphRetriever:
    def __init__(self, uri: str, user: str, password: str):
        self._driver = AsyncGraphDatabase.driver(uri, auth=(user, password))

    async def close(self):
        await self._driver.close()

    async def find_providers_for_customer(self, customer_id: str) -> list[dict]:
        async with self._driver.session() as s:
            result = await s.run("""
                MATCH (c:Customer {id: $cid})-[:OWNS]->(d:Device)
                MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name: c.region})
                WHERE d.category IN sp.skills AND c.language IN sp.languages
                RETURN sp.name, sp.city, sp.rating, sp.certified_brands,
                       c.name as customer_name, d.model, d.category,
                       c.region as customer_region
                ORDER BY sp.rating DESC LIMIT 3
            """, cid=customer_id)
            return await result.data()

    async def get_warranty_clauses_for_device(self, serial_number: str) -> list[dict]:
        async with self._driver.session() as s:
            result = await s.run("""
                MATCH (d:Device {serial_number: $sn})-[:COVERED_BY]->(w:Warranty)
                      -[:GOVERNED_BY]->(wc:WarrantyClause)
                RETURN wc.clause_ref, wc.text, wc.coverage_type, wc.max_years,
                       w.status, w.end_date
            """, sn=serial_number)
            return await result.data()

    async def get_claim_decision_path(self, claim_id: str) -> Optional[dict]:
        async with self._driver.session() as s:
            result = await s.run("""
                MATCH (cl:Claim {id: $cid})-[r:DECIDED_BY]->(wc:WarrantyClause)
                OPTIONAL MATCH (wc)-[:APPLICABLE_IN]->(reg:Region)
                RETURN cl.status as decision, wc.clause_ref, wc.text,
                       reg.name as region, r.fraud_score, r.decided_at
            """, cid=claim_id)
            data = await result.data()
            return data[0] if data else None
```

### `wams-graphrag-service/retrieval/vector_retriever.py`

```python
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain.schema import Document

class VectorRetriever:
    def __init__(self, chroma_dir: str):
        embeddings = HuggingFaceEmbeddings(
            model_name="sentence-transformers/all-MiniLM-L6-v2"
        )
        self._store = Chroma(
            persist_directory=chroma_dir,
            embedding_function=embeddings,
        )

    async def retrieve(self, query: str, k: int = 6) -> list[Document]:
        # ChromaDB is sync — run in thread pool
        import asyncio
        loop = asyncio.get_event_loop()
        return await loop.run_in_executor(
            None,
            lambda: self._store.similarity_search(query, k=k)
        )
```

### `wams-graphrag-service/main.py`

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, HTTPException
from retrieval.vector_retriever import VectorRetriever
from retrieval.graph_retriever import GraphRetriever
from retrieval.hybrid_merger import hybrid_warranty_query, graph_provider_query
from models.schemas import (
    FindWarrantyCoverageRequest, GraphRAGResponse,
    FindServiceProviderRequest,
)
import os, logging

logger = logging.getLogger(__name__)

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.vector = VectorRetriever(chroma_dir="data/chroma_db")
    app.state.graph  = GraphRetriever(
        uri      = os.getenv("NEO4J_URI"),
        user     = os.getenv("NEO4J_USER"),
        password = os.getenv("NEO4J_PASSWORD"),
    )
    logger.info("wams-graphrag-service ready")
    yield
    await app.state.graph.close()

app = FastAPI(title="wams-graphrag-service", version="1.0.0", lifespan=lifespan)

@app.get("/health")
def health(): return {"status": "ok", "service": "wams-graphrag-service"}

@app.post("/find-warranty-coverage", response_model=GraphRAGResponse)
async def find_warranty_coverage(req: FindWarrantyCoverageRequest):
    try:
        result = await hybrid_warranty_query(
            query         = req.query,
            serial_number = req.serial_number,
            customer_id   = req.customer_id,
            vector        = app.state.vector,
            graph         = app.state.graph,
        )
        return GraphRAGResponse(**result)
    except Exception as e:
        logger.exception(f"GraphRAG query failed: {e}")
        raise HTTPException(500, str(e))

@app.post("/find-service-provider")
async def find_service_provider(req: FindServiceProviderRequest):
    try:
        if req.customer_id:
            providers = await app.state.graph.find_providers_for_customer(req.customer_id)
        else:
            providers = []   # fallback — graph traversal requires customer context
        return {"providers": providers}
    except Exception as e:
        logger.exception(f"Provider search failed: {e}")
        raise HTTPException(500, str(e))
```

---

## SQL Migrations (wams-mcp-server audit table)

```sql
-- V5__mcp_audit_log.sql
CREATE TABLE IF NOT EXISTS wams_mcp_audit_log (
    id              BIGSERIAL    PRIMARY KEY,
    tool_name       VARCHAR(50)  NOT NULL,
    caller_id       VARCHAR(100) NOT NULL DEFAULT 'unknown',
    params          JSONB        NOT NULL,
    result_summary  TEXT,
    duration_ms     INTEGER,
    called_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_mcp_audit_tool     ON wams_mcp_audit_log(tool_name);
CREATE INDEX idx_mcp_audit_caller   ON wams_mcp_audit_log(caller_id);
CREATE INDEX idx_mcp_audit_called   ON wams_mcp_audit_log(called_at);

-- Read-only views for MCP tools (no base table access)
CREATE OR REPLACE VIEW service_providers_v AS
SELECT id, name, city, state, skills, languages, rating,
       certified_brands,
       CONCAT(phone[:length(phone)-4], 'XXXX') as phone_masked
FROM service_providers;

CREATE OR REPLACE VIEW claims_summary_v AS
SELECT claim_id, customer_id, status, filed_date,
       claim_amount_inr, decision_reason
FROM claims
WHERE status IN ('APPROVED','REJECTED','PENDING_REVIEW');
```

---

## Docker Compose (Week 5 additions)

```yaml
  wams-graphrag-service:
    build: ./wams-graphrag-service
    ports: ["8003:8003"]
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      NEO4J_URI:      ${NEO4J_URI}
      NEO4J_USER:     ${NEO4J_USER}
      NEO4J_PASSWORD: ${NEO4J_PASSWORD}
    volumes:
      - ./wams-rag-service/data/chroma_db:/app/data/chroma_db   # share ChromaDB
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8003/health"]
      interval: 30s

  wams-mcp-server:
    build: ./wams-mcp-server
    ports: ["8004:8004"]
    environment:
      DATABASE_URL: postgresql://wams:wams@postgres:5432/wams
    depends_on:
      postgres: {condition: service_healthy}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8004/health"]
      interval: 30s
```

---

## Verification Commands

```bash
# 1. Health checks
curl http://localhost:8003/health
curl http://localhost:8004/health

# 2. GraphRAG — warranty coverage (hybrid)
curl -X POST http://localhost:8003/find-warranty-coverage \
  -H "Content-Type: application/json" \
  -d '{"query":"Is Samsung AC compressor covered?",
       "serial_number":"SA2024KA001","customer_id":"C001"}'
# Expected: reasoning_path.nodes contains "Samsung AR18BYNZABE"

# 3. GraphRAG — service provider (graph traversal)
curl -X POST http://localhost:8003/find-service-provider \
  -H "Content-Type: application/json" \
  -d '{"customer_id":"C001"}'
# Expected: providers[0].name = "TechServ Chennai", rating = 4.5

# 4. MCP — get_warranty_status (via HTTP test endpoint)
curl -X POST http://localhost:8004/tools/call \
  -H "Content-Type: application/json" \
  -d '{"tool":"get_warranty_status","args":{"serial_number":"SA2024KA001"}}'

# 5. MCP — find_service_providers
curl -X POST http://localhost:8004/tools/call \
  -H "Content-Type: application/json" \
  -d '{"tool":"find_service_providers","args":{"city":"Chennai","skill":"AC","language":"Tamil"}}'

# 6. Check MCP audit log
psql postgresql://wams:wams@localhost:5432/wams \
  -c "SELECT tool_name, caller_id, called_at FROM wams_mcp_audit_log ORDER BY called_at DESC LIMIT 5;"
```

---

## Week 5 Status Checklist

| Item | Status |
|------|--------|
| D1: wams-graphrag-service scaffold | 🔴 NOT STARTED |
| D2: GraphRetriever (async Neo4j, 3 methods) | 🔴 NOT STARTED |
| D3: VectorRetriever (ChromaDB reuse) | 🔴 NOT STARTED |
| D4: HybridMerger (parallel + rerank + LLM) | 🔴 NOT STARTED |
| D5: FastAPI endpoints (2 endpoints + health) | 🔴 NOT STARTED |
| D6: GraphRAGResponse schema | 🔴 NOT STARTED |
| D7: Docker + docker-compose | 🔴 NOT STARTED |
| D8: 10 WAMS GraphRAG test queries passing | 🔴 NOT STARTED |
| D9: wams-mcp-server scaffold | 🔴 NOT STARTED |
| D10: All 4 MCP tools with input schemas | 🔴 NOT STARTED |
| D11: wams_mcp_audit_log table + write | 🔴 NOT STARTED |
| D12: Tested from Claude Code | 🔴 NOT STARTED |
