# WAMS Week 3 — Implementation Specification
## 08–14 Jun 2026 · wams-agent-service (LangGraph Claim Workflow)

> **Purpose:** Engineering blueprint for Week 3.
> Week 2 gave you a working RAG service. Week 3 adds the orchestration layer:
> a full LangGraph state machine for claim processing with HITL, audit logging,
> and verified Java integration.

---

## Document Conventions

```
✅ DONE         — implemented and verified
🔨 IN PROGRESS  — started, not yet verified
🔴 NOT STARTED  — not touched yet
⚠️  BLOCKED      — waiting on dependency
```

---

## Week 3 Deliverables — High Level

| # | Deliverable | Type | Target Day | Status |
|---|-------------|------|------------|--------|
| D1 | `wams-agent-service` project scaffold (uv + FastAPI + LangGraph) | Python | Mon 08 Jun | 🔴 |
| D2 | `ClaimState` TypedDict with all 15 fields + audit reducer | Python | Wed 10 Jun | 🔴 |
| D3 | Node 1: `doc_intel_node` — device registry lookup | Python | Wed 10 Jun | 🔴 |
| D4 | Node 2: `eligibility_node` — calls wams-rag-service REST | Python | Wed 10 Jun | 🔴 |
| D5 | Node 3: `fraud_score_node` — heuristic + LLM scoring | Python | Thu 11 Jun | 🔴 |
| D6 | Conditional edge routing: auto-approve / HITL / auto-reject | Python | Thu 11 Jun | 🔴 |
| D7 | Node 4: `decision_node` + `auto_reject_node` + `human_review_node` | Python | Fri 12 Jun | 🔴 |
| D8 | FastAPI: `POST /process-claim` + `POST /claims/resume` + `GET /health` | Python | Fri 12 Jun | 🔴 |
| D9 | PostgreSQL `wams_claim_audit_log` table + async write | SQL + Python | Sat 13 Jun | 🔴 |
| D10 | Docker image + docker-compose entry for wams-agent-service | DevOps | Sat 13 Jun | 🔴 |
| D11 | Java `ClaimsAIClient` + Spring Boot integration test green | Java | Sun 14 Jun | 🔴 |

---

## C4 Architecture Diagrams

### C4 Level 1 — System Context (unchanged)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                      C4 Level 1: System Context                          │
└──────────────────────────────────────────────────────────────────────────┘

         ┌──────────────┐           ┌──────────────┐
         │   Customer   │           │  Field Tech  │
         └──────┬───────┘           └──────┬───────┘
                │                          │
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

### C4 Level 2 — Container Diagram (Week 3 — wams-agent-service added)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           C4 Level 2: Containers                             │
└──────────────────────────────────────────────────────────────────────────────┘

  ┌─────────────────────────────────────────────────────────────────────────┐
  │  Java Layer (Spring Boot 3.5 · Java 25)                                  │
  │                                                                           │
  │   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                │
  │   │ ClaimsService│   │CustomerService│   │ProviderService│               │
  │   │   :8081      │   │   :8082      │   │   :8083      │                │
  │   └──────┬───────┘   └──────────────┘   └──────────────┘                │
  └──────────│──────────────────────────────────────────────────────────────┘
             │  POST /process-claim
             ▼
  ┌──────────────────────────────────────────────────────────────────────────┐
  │  Python AI Layer                                                          │
  │                                                                           │
  │   ┌─────────────────────────────────────────────────────────────────┐   │
  │   │ wams-agent-service  :8002  [NEW THIS WEEK]                       │   │
  │   │                                                                   │   │
  │   │  LangGraph StateGraph                                             │   │
  │   │  ┌──────────┐  ┌───────────┐  ┌──────────┐  ┌──────────┐        │   │
  │   │  │doc_intel │→ │eligibility│→ │fraud_score│→ │decision  │        │   │
  │   │  └──────────┘  └───────────┘  └──────────┘  └──────────┘        │   │
  │   │                      │                  │                         │   │
  │   │                      ↓ HTTP             ↓ conditional             │   │
  │   │              wams-rag-service      human_review/auto_reject       │   │
  │   └─────────────────────────────────────────────────────────────────┘   │
  │                                                                           │
  │   ┌──────────────────────────┐                                           │
  │   │ wams-rag-service  :8001  │  ← called by eligibility node             │
  │   │  (LCEL RAG chain)        │                                           │
  │   └──────────────────────────┘                                           │
  └──────────────────────────────────────────────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────────┐
  │  Data Layer                                                               │
  │   ┌──────────────┐  ┌─────────────────┐  ┌──────────────────────────┐   │
  │   │  PostgreSQL  │  │    ChromaDB     │  │  Neo4j Aura              │   │
  │   │  wams_claim_ │  │  (warranty      │  │  (knowledge graph)       │   │
  │   │  audit_log   │  │   embeddings)   │  │                          │   │
  │   └──────────────┘  └─────────────────┘  └──────────────────────────┘   │
  └──────────────────────────────────────────────────────────────────────────┘
```

---

### C4 Level 3 — Component Diagram: wams-agent-service

```
┌────────────────────────────────────────────────────────────────────────────┐
│  wams-agent-service  (FastAPI + LangGraph)                                  │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  API Layer  (main.py)                                                │   │
│  │   POST /process-claim   → invoke graph                               │   │
│  │   POST /claims/resume   → HITL resume                                │   │
│  │   GET  /health          → liveness check                             │   │
│  └──────────────────────────────┬──────────────────────────────────────┘   │
│                                 │                                            │
│  ┌──────────────────────────────▼──────────────────────────────────────┐   │
│  │  Graph Layer  (graph/graph.py)                                       │   │
│  │   StateGraph[ClaimState]                                             │   │
│  │   ┌──────────┐  ┌────────────┐  ┌───────────┐  ┌────────────┐      │   │
│  │   │doc_intel │→ │eligibility │→ │fraud_score│→─┤  decision  │→ END │   │
│  │   └──────────┘  └────────────┘  └───────────┘  ├────────────┤      │   │
│  │                                                  │human_review│→ END │   │
│  │                                                  ├────────────┤      │   │
│  │                                                  │auto_reject │→ END │   │
│  │                                                  └────────────┘      │   │
│  └──────────────────────────────┬──────────────────────────────────────┘   │
│                                 │                                            │
│  ┌──────────────────────────────▼──────────────────────────────────────┐   │
│  │  Node Layer  (graph/nodes/)                                          │   │
│  │   doc_intel.py       → device registry lookup                        │   │
│  │   eligibility.py     → HTTP call to wams-rag-service /query          │   │
│  │   fraud_score.py     → heuristic rules + Claude Haiku scoring        │   │
│  │   decision.py        → final approve/reject + DB write               │   │
│  └──────────────────────────────┬──────────────────────────────────────┘   │
│                                 │                                            │
│  ┌──────────────────────────────▼──────────────────────────────────────┐   │
│  │  Infrastructure Layer                                                │   │
│  │   db.py   → asyncpg connection pool → PostgreSQL audit_log write     │   │
│  │   state.py → ClaimState TypedDict definition                         │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────────┘
```

---

### C4 Level 4 — Code: Complete File Listing

#### `graph/state.py`

```python
from typing import TypedDict, Annotated
import operator

class ClaimState(TypedDict):
    # ─── Input (set once at graph entry) ────────────────────────────────────
    claim_id: str
    customer_id: str
    product_serial: str
    claim_amount_inr: int
    issue_description: str

    # ─── Enriched by doc_intel ───────────────────────────────────────────────
    product_model: str | None
    purchase_date: str | None          # ISO: "2024-10-15"

    # ─── Set by eligibility node ─────────────────────────────────────────────
    eligible: bool | None
    clause_ref: str | None
    eligibility_confidence: float

    # ─── Set by fraud_score node ─────────────────────────────────────────────
    fraud_score: float
    fraud_reasons: list[str]
    requires_human_review: bool

    # ─── Set by decision / human_review / auto_reject ────────────────────────
    decision: str | None               # APPROVED | REJECTED | PENDING_REVIEW
    decision_reason: str | None

    # ─── Append-only audit log (reducer: each node appends, never replaces) ──
    audit_log: Annotated[list[dict], operator.add]
```

#### `graph/graph.py`

```python
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.memory import MemorySaver
from graph.state import ClaimState
from graph.nodes.doc_intel import doc_intel_node
from graph.nodes.eligibility import eligibility_node
from graph.nodes.fraud_score import fraud_score_node
from graph.nodes.decision import decision_node, human_review_node, auto_reject_node

def route_by_fraud(state: ClaimState) -> str:
    s = state["fraud_score"]
    if s < 0.4:   return "decision"
    if s < 0.7:   return "human_review"
    return "auto_reject"

def build_graph(with_hitl: bool = True):
    g = StateGraph(ClaimState)

    g.add_node("doc_intel",    doc_intel_node)
    g.add_node("eligibility",  eligibility_node)
    g.add_node("fraud_score",  fraud_score_node)
    g.add_node("decision",     decision_node)
    g.add_node("human_review", human_review_node)
    g.add_node("auto_reject",  auto_reject_node)

    g.add_edge("doc_intel",   "eligibility")
    g.add_edge("eligibility", "fraud_score")
    g.add_conditional_edges("fraud_score", route_by_fraud, {
        "decision":     "decision",
        "human_review": "human_review",
        "auto_reject":  "auto_reject",
    })
    g.add_edge("decision",     END)
    g.add_edge("human_review", END)
    g.add_edge("auto_reject",  END)

    g.set_entry_point("doc_intel")

    memory = MemorySaver()
    interrupt_before = ["human_review"] if with_hitl else []
    return g.compile(checkpointer=memory, interrupt_before=interrupt_before)
```

#### `graph/nodes/decision.py`

```python
from datetime import datetime

async def decision_node(state) -> dict:
    decision = "APPROVED" if state.get("eligible") else "REJECTED"
    reason = (
        f"Eligible per {state.get('clause_ref', 'warranty terms')}. "
        f"Fraud score {state['fraud_score']:.2f} — within acceptable threshold."
        if decision == "APPROVED"
        else f"Not covered under warranty. {state.get('decision_reason', 'See clause for details')}."
    )
    return {
        "decision": decision,
        "decision_reason": reason,
        "audit_log": [{"node": "decision", "decision": decision,
                       "timestamp": datetime.utcnow().isoformat()}],
    }

async def auto_reject_node(state) -> dict:
    return {
        "decision": "REJECTED",
        "decision_reason": f"Auto-rejected: fraud score {state['fraud_score']:.2f} exceeds threshold 0.7. "
                           f"Reasons: {'; '.join(state.get('fraud_reasons', []))}",
        "audit_log": [{"node": "auto_reject", "fraud_score": state["fraud_score"],
                       "timestamp": datetime.utcnow().isoformat()}],
    }

async def human_review_node(state) -> dict:
    """
    Placeholder — graph pauses HERE (interrupt_before=["human_review"]).
    Human decision injected via /claims/resume endpoint.
    """
    return {
        "decision": state.get("decision") or "PENDING_REVIEW",
        "decision_reason": state.get("decision_reason") or "Awaiting human review",
        "audit_log": [{"node": "human_review", "status": "completed",
                       "timestamp": datetime.utcnow().isoformat()}],
    }
```

#### `db.py` — PostgreSQL Connection Pool

```python
import asyncpg, os, json
from datetime import datetime

_pool: asyncpg.Pool | None = None

async def get_pool() -> asyncpg.Pool:
    global _pool
    if _pool is None:
        _pool = await asyncpg.create_pool(
            dsn=os.getenv("DATABASE_URL", "postgresql://wams:wams@localhost:5432/wams"),
            min_size=2, max_size=10,
        )
    return _pool

async def write_claim_audit(claim_id: str, audit_log: list[dict]):
    pool = await get_pool()
    async with pool.acquire() as conn:
        for entry in audit_log:
            await conn.execute(
                """INSERT INTO wams_claim_audit_log
                   (claim_id, node_name, event_data, created_at)
                   VALUES ($1, $2, $3::jsonb, $4)""",
                claim_id,
                entry.get("node", "unknown"),
                json.dumps(entry),
                datetime.utcnow(),
            )
```

#### `main.py` — Complete FastAPI App

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, HTTPException
from fastapi.responses import JSONResponse
from pydantic import BaseModel, Field
from graph.graph import build_graph
from graph.state import ClaimState
from db import write_claim_audit, get_pool
from datetime import datetime
import logging

logger = logging.getLogger(__name__)

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.graph = build_graph(with_hitl=True)
    await get_pool()          # warm up DB pool
    logger.info("wams-agent-service ready")
    yield

app = FastAPI(title="wams-agent-service", version="1.0.0", lifespan=lifespan)

# ─── Request / Response Models ────────────────────────────────────────────────

class ProcessClaimRequest(BaseModel):
    claim_id: str = Field(pattern=r'^CLM-\d{4}-\d+$')
    customer_id: str
    product_serial: str
    claim_amount_inr: int = Field(gt=0)
    issue_description: str

class ProcessClaimResponse(BaseModel):
    claim_id: str
    decision: str
    decision_reason: str | None
    clause_ref: str | None
    fraud_score: float
    requires_human_review: bool
    audit_log: list[dict]

class HITLResumeRequest(BaseModel):
    claim_id: str
    approver_id: str
    decision: str               # APPROVED | REJECTED
    decision_reason: str

# ─── Endpoints ───────────────────────────────────────────────────────────────

@app.get("/health")
def health():
    return {"status": "ok", "service": "wams-agent-service", "version": "1.0.0"}

@app.post("/process-claim", response_model=ProcessClaimResponse)
async def process_claim(req: ProcessClaimRequest):
    initial: ClaimState = {
        **req.model_dump(),
        "product_model": None, "purchase_date": None,
        "eligible": None, "clause_ref": None, "eligibility_confidence": 0.0,
        "fraud_score": 0.0, "fraud_reasons": [],
        "decision": None, "decision_reason": None,
        "requires_human_review": False, "audit_log": [],
    }
    config = {"configurable": {"thread_id": req.claim_id}}
    try:
        result = await app.state.graph.ainvoke(initial, config=config)
        await write_claim_audit(req.claim_id, result.get("audit_log", []))
        return ProcessClaimResponse(
            claim_id=result["claim_id"],
            decision=result.get("decision") or "PENDING_REVIEW",
            decision_reason=result.get("decision_reason"),
            clause_ref=result.get("clause_ref"),
            fraud_score=result.get("fraud_score", 0.0),
            requires_human_review=result.get("requires_human_review", False),
            audit_log=result.get("audit_log", []),
        )
    except Exception as e:
        logger.exception(f"Claim processing failed for {req.claim_id}")
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/claims/resume", response_model=ProcessClaimResponse)
async def resume_claim(req: HITLResumeRequest):
    config = {"configurable": {"thread_id": req.claim_id}}
    state = await app.state.graph.aget_state(config)
    if not state or not state.values:
        raise HTTPException(404, f"Claim {req.claim_id} not found or not awaiting review")

    audit_entry = {
        "node": "human_review",
        "approver_id": req.approver_id,
        "decision": req.decision,
        "timestamp": datetime.utcnow().isoformat(),
    }
    await app.state.graph.aupdate_state(
        config,
        {"decision": req.decision, "decision_reason": req.decision_reason,
         "audit_log": [audit_entry]},
        as_node="human_review",
    )
    result = await app.state.graph.ainvoke(None, config=config)
    await write_claim_audit(req.claim_id, [audit_entry])
    return ProcessClaimResponse(
        claim_id=req.claim_id,
        decision=result.get("decision", req.decision),
        decision_reason=result.get("decision_reason", req.decision_reason),
        clause_ref=result.get("clause_ref"),
        fraud_score=result.get("fraud_score", 0.0),
        requires_human_review=False,
        audit_log=result.get("audit_log", []),
    )
```

---

## SQL Migrations

```sql
-- V3__claim_audit_log.sql
CREATE TABLE IF NOT EXISTS wams_claim_audit_log (
    id          BIGSERIAL    PRIMARY KEY,
    claim_id    VARCHAR(30)  NOT NULL,
    node_name   VARCHAR(50)  NOT NULL,
    event_data  JSONB        NOT NULL,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_claim_id   ON wams_claim_audit_log(claim_id);
CREATE INDEX idx_audit_node_name  ON wams_claim_audit_log(node_name);
CREATE INDEX idx_audit_created_at ON wams_claim_audit_log(created_at);

-- Verification query
SELECT claim_id, node_name, event_data->>'decision' as decision, created_at
FROM wams_claim_audit_log
ORDER BY created_at DESC
LIMIT 10;
```

---

## Docker Compose (Week 3 addition)

```yaml
# docker-compose.yml — full Week 3 stack
version: "3.9"
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: wams
      POSTGRES_USER: wams
      POSTGRES_PASSWORD: wams
    ports: ["5432:5432"]
    volumes: [postgres_data:/var/lib/postgresql/data]

  wams-rag-service:
    build: ./wams-rag-service
    ports: ["8001:8001"]
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
    volumes: [./wams-rag-service/data:/app/data]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8001/health"]
      interval: 30s

  wams-agent-service:
    build: ./wams-agent-service
    ports: ["8002:8002"]
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      DATABASE_URL: postgresql://wams:wams@postgres:5432/wams
      RAG_SERVICE_URL: http://wams-rag-service:8001
    depends_on:
      postgres: {condition: service_healthy}
      wams-rag-service: {condition: service_healthy}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8002/health"]
      interval: 30s

volumes:
  postgres_data:
```

---

## Verification Commands

```bash
# 1. Health checks
curl http://localhost:8001/health
curl http://localhost:8002/health

# 2. Auto-approve path (low fraud)
curl -X POST http://localhost:8002/process-claim \
  -H "Content-Type: application/json" \
  -d '{"claim_id":"CLM-2026-000001","customer_id":"C001",
       "product_serial":"SA2024KA001","claim_amount_inr":8500,
       "issue_description":"Compressor not cooling after 19 months"}'
# Expected: decision=APPROVED, fraud_score<0.4, clause_ref contains "2.1"

# 3. HITL path (borderline fraud)
curl -X POST http://localhost:8002/process-claim \
  -H "Content-Type: application/json" \
  -d '{"claim_id":"CLM-2026-000002","customer_id":"C002",
       "product_serial":"LG2025MH001","claim_amount_inr":35000,
       "issue_description":"Motor failure 20 months after purchase"}'
# Expected: decision=PENDING_REVIEW, requires_human_review=true

# 4. Resume after HITL
curl -X POST http://localhost:8002/claims/resume \
  -H "Content-Type: application/json" \
  -d '{"claim_id":"CLM-2026-000002","approver_id":"OPS001",
       "decision":"APPROVED","decision_reason":"Reviewed - motor failure legitimate"}'

# 5. Auto-reject path
curl -X POST http://localhost:8002/process-claim \
  -H "Content-Type: application/json" \
  -d '{"claim_id":"CLM-2026-000003","customer_id":"C003",
       "product_serial":"VL2023TN001","claim_amount_inr":95000,
       "issue_description":"Full unit replacement requested near expiry"}'
# Expected: decision=REJECTED, fraud_score>0.7

# 6. Check audit log in PostgreSQL
psql postgresql://wams:wams@localhost:5432/wams \
  -c "SELECT claim_id, node_name, event_data->>'decision', created_at FROM wams_claim_audit_log ORDER BY created_at DESC LIMIT 10;"
```

---

## Week 3 Status Checklist

| Item | Status |
|------|--------|
| D1: wams-agent-service scaffold | 🔴 NOT STARTED |
| D2: ClaimState TypedDict | 🔴 NOT STARTED |
| D3: doc_intel_node | 🔴 NOT STARTED |
| D4: eligibility_node (calls RAG service) | 🔴 NOT STARTED |
| D5: fraud_score_node | 🔴 NOT STARTED |
| D6: conditional edge routing | 🔴 NOT STARTED |
| D7: decision + auto_reject + human_review nodes | 🔴 NOT STARTED |
| D8: FastAPI process-claim + resume endpoints | 🔴 NOT STARTED |
| D9: PostgreSQL audit_log table + async write | 🔴 NOT STARTED |
| D10: Docker + docker-compose | 🔴 NOT STARTED |
| D11: Java ClaimsAIClient + integration test | 🔴 NOT STARTED |
