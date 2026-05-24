# WAMS AI — Week 3 Learning Plan
## 08–14 Jun 2026 · LCEL Reliability + LangGraph State Machine + WAMS Agent Service

---

## Schedule at a Glance

| Day | Sasmita (1.5h) | Self-Study / Build (1–3h) | Total |
|-----|----------------|---------------------------|-------|
| Mon 08 Jun | M3: LCEL — runnables, chains, structured output | Self-study: LCEL retries + fallbacks in wams-rag-service | 2.5h |
| Tue 09 Jun | M3: Reliability — validation, retries, fallbacks, API deployment | Ed Agentic Wk3: LangGraph from scratch — agent loop internals | 2.5h |
| Wed 10 Jun | M4: LangGraph basics — StateGraph, state schema, reducers | Build: WAMS ClaimState TypedDict + first 2 LangGraph nodes | 2.5h |
| Thu 11 Jun | M4: Branching graphs + checkpoints — conditional edges, persistence | Build: fraud scoring node + conditional edge routing | 2.5h |
| Fri 12 Jun | M4: Human-in-the-loop approval gates — interrupt_before/after | Build: wire WAMS LangGraph workflow into FastAPI endpoint | 2.5h |
| **Sat 13 Jun** | — | **LAB: wams-agent-service — 4 nodes, HITL gate, audit log** | **3h** |
| **Sun 14 Jun** | — | **LAB: Integration test — Java ClaimsService → Python wams-agent-service** | **3h** |
| **TOTAL** | | | **18.5h** |

---

## What You Are Building This Week

```
Week 2 output              →    Week 3 deliverables
──────────────────────────────────────────────────────────────────────
wams-rag-service (RAG)     →    wams-agent-service (full claim workflow)
LCEL retrieval chain       →    LangGraph state machine with 4 nodes
ChromaDB queries working   →    RAG inside LangGraph eligibility node
REST from Java (test)      →    Java ClaimsService calling Python agent
```

The **wams-agent-service** is this week's centrepiece:
a full `ClaimState` state machine that runs `DocIntel → Eligibility → FraudScore → Decision`,
with HITL gate for borderline fraud scores and every state transition written to the audit log.

---

## MON 08 JUN — Sasmita M3: LCEL Chains + Structured Output (1.5h)

### Theory — LCEL (LangChain Expression Language)

LCEL is LangChain's composable pipeline system. Think of it as Java's method chaining (`stream().filter().map().collect()`) but for AI components.

**Core LCEL primitives:**

```python
from langchain_core.runnables import RunnablePassthrough, RunnableLambda
from langchain_core.output_parsers import StrOutputParser
from langchain_anthropic import ChatAnthropic
from langchain.prompts import ChatPromptTemplate

# LCEL chain — pipe operator | composes runnables left to right
chain = prompt | llm | output_parser

# Equivalent to Java:
# stream.apply(prompt).apply(llm).apply(outputParser)
```

**Schema-first structured output (the WAMS way):**

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.prompts import ChatPromptTemplate
from pydantic import BaseModel, Field

class WarrantyDecision(BaseModel):
    eligible: bool = Field(description="Is claim eligible?")
    clause_ref: str = Field(description="Warranty clause number")
    confidence: float = Field(ge=0.0, le=1.0)
    reason: str

llm = ChatAnthropic(model="claude-sonnet-4-20250514")
structured_llm = llm.with_structured_output(WarrantyDecision)

prompt = ChatPromptTemplate.from_template(
    "You are a warranty expert. Assess this claim: {claim_details}"
)

chain = prompt | structured_llm
result: WarrantyDecision = chain.invoke({"claim_details": "Samsung AC, 19 months, compressor failure"})
print(result.eligible, result.clause_ref)   # True, Clause 2.1
```

### WAMS Application

```
WAMS LCEL chain components:
  retriever           → fetch top-4 warranty clauses from ChromaDB
  prompt_template     → inject claim context + retrieved clauses
  llm                 → claude-sonnet-4-20250514
  output_parser       → WarrantyDecision (Pydantic)
  audit_logger        → RunnableLambda that logs chain input/output

Full chain:
  chain = (
      {"context": retriever | format_docs, "claim": RunnablePassthrough()}
      | prompt
      | structured_llm
      | audit_logger
  )
```

---

## MON 08 JUN — Self-Study: LCEL Retries + Fallbacks (1h)

### Lab Practice — Hardened LCEL Chain for wams-rag-service

```python
# rag/chain_hardened.py
from langchain_anthropic import ChatAnthropic
from langchain_core.runnables import RunnableWithFallbacks
from pydantic import BaseModel, Field, ValidationError
import logging

logger = logging.getLogger(__name__)

class WarrantyDecision(BaseModel):
    eligible: bool
    clause_ref: str
    confidence: float = Field(ge=0.0, le=1.0)
    reason: str

# Primary LLM — Sonnet (best quality)
primary_llm = ChatAnthropic(
    model="claude-sonnet-4-20250514",
    max_retries=2,           # built-in retry on transient errors
    timeout=30,
)

# Fallback LLM — Haiku (cheaper, faster if Sonnet fails)
fallback_llm = ChatAnthropic(
    model="claude-haiku-4-5-20251001",
    max_retries=2,
    timeout=15,
)

# Fallback chain: try primary, fall back to cheaper model
llm_with_fallback = primary_llm.with_fallbacks([fallback_llm])

def build_hardened_chain(vectorstore):
    retriever = vectorstore.as_retriever(search_kwargs={"k": 4})

    chain = (
        retriever
        | build_prompt()
        | llm_with_fallback.with_structured_output(WarrantyDecision)
    ).with_retry(
        stop_after_attempt=3,
        retry_if_exception_type=(ValidationError, ValueError),
        wait_exponential_jitter=True,
    )
    return chain
```

**What to observe:**
- `with_retry()` handles validation failures (LLM output wrong schema) — retry up to 3×
- `with_fallbacks()` handles API errors — fall to Haiku if Sonnet is unavailable
- Both are composable on any LCEL runnable

---

## TUE 09 JUN — Sasmita M3: Reliability, Deployment as API Service (1.5h)

### Theory — Production Reliability Patterns

**Input validation with Pydantic (Java Bean Validation equivalent):**

```python
from pydantic import BaseModel, Field, field_validator
from datetime import date

class ClaimRequest(BaseModel):
    claim_id: str = Field(pattern=r'^CLM-\d{4}-\d{6}$')   # CLM-2026-000001
    customer_id: str
    product_serial: str = Field(min_length=10, max_length=20)
    claim_date: date
    claim_amount_inr: int = Field(gt=0, le=500_000)

    @field_validator('claim_date')
    @classmethod
    def date_not_future(cls, v):
        if v > date.today():
            raise ValueError('claim_date cannot be in the future')
        return v

# FastAPI automatically validates — returns 422 with details if invalid
@app.post("/process-claim")
async def process_claim(request: ClaimRequest):
    ...
```

**Deployment as API service:**

```python
# main.py — production-ready FastAPI with lifespan
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    # startup
    app.state.chain = await build_chain()
    yield
    # shutdown — cleanup connections

app = FastAPI(title="wams-rag-service", lifespan=lifespan)
```

### WAMS Application — Error Response Standards

```python
# All WAMS Python services return errors in this format
# so Java can parse them uniformly

class WAMSErrorResponse(BaseModel):
    error_code: str      # e.g. "RAG_RETRIEVAL_FAILED"
    message: str
    claim_id: str | None = None
    retry_after_seconds: int | None = None

@app.exception_handler(Exception)
async def global_handler(request, exc):
    logger.error(f"Unhandled: {exc}", exc_info=True)
    return JSONResponse(
        status_code=500,
        content=WAMSErrorResponse(
            error_code="INTERNAL_ERROR",
            message="Service temporarily unavailable"
        ).model_dump()
    )
```

---

## TUE 09 JUN — Self-Study: Ed Agentic Wk3 — LangGraph Internals (1h)

### Theory — LangGraph Mental Model for Java Developers

```
LangGraph concept          Java equivalent
─────────────────────────────────────────────────────────────
StateGraph                 State machine (State pattern)
TypedDict state            Java Record (immutable value object)
Node (function)            Service method / command handler
Edge                       State transition
Conditional edge           Route / switch in a router
Checkpoint                 Database savepoint / saga log entry
interrupt_before           Approval gate / workflow pause
END                        Terminal state in a FSM
```

**Hello-world LangGraph graph:**

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict

class SimpleState(TypedDict):
    input: str
    result: str | None

def step_a(state: SimpleState) -> SimpleState:
    return {"result": f"processed: {state['input']}"}

def should_end(state: SimpleState) -> str:
    return END  # always end for this example

graph = StateGraph(SimpleState)
graph.add_node("step_a", step_a)
graph.add_edge("step_a", END)     # direct edge
graph.set_entry_point("step_a")

runnable = graph.compile()
result = runnable.invoke({"input": "test claim", "result": None})
print(result)   # {"input": "test claim", "result": "processed: test claim"}
```

---

## WED 10 JUN — Sasmita M4: LangGraph Basics (1.5h)

### Theory — StateGraph, State Schema, Reducers

**State schema design for WAMS:**

```python
from typing import TypedDict, Annotated
from langgraph.graph import add_messages
import operator

class ClaimState(TypedDict):
    # Input fields (set at entry, not modified)
    claim_id: str
    customer_id: str
    product_serial: str
    claim_amount_inr: int
    issue_description: str

    # Processing fields (updated by nodes)
    product_model: str | None          # enriched by DocIntel node
    purchase_date: str | None          # enriched by DocIntel node
    eligible: bool | None              # set by Eligibility node
    clause_ref: str | None             # set by Eligibility node
    eligibility_confidence: float      # set by Eligibility node
    fraud_score: float                 # set by FraudScore node
    fraud_reasons: list[str]           # set by FraudScore node

    # Decision fields (set by Decision node)
    decision: str | None               # APPROVED | REJECTED | PENDING_REVIEW
    decision_reason: str | None
    requires_human_review: bool

    # Audit trail
    audit_log: Annotated[list[dict], operator.add]  # append-only via reducer
```

**Key insight on reducers:**
- Default: each node REPLACES state fields it returns
- `Annotated[list, operator.add]` makes a field APPEND-ONLY — every node's additions are preserved
- WAMS uses this for `audit_log` — every node appends its entry, never overwrites

### WAMS Application — First Two Nodes

```python
# wams_agent_service/nodes/doc_intel.py
from datetime import datetime

async def doc_intel_node(state: ClaimState) -> dict:
    """
    Node 1: DocumentIntelligence — enrich claim with product details.
    In production: calls OCR + warranty DB. Here: simulated.
    """
    # Simulate DB lookup by serial number
    device_registry = {
        "SA2024KA001": {"model": "Samsung AR18BYNZABE", "purchase_date": "2024-10-15"},
        "LG2025MH001": {"model": "LG FHM1408BDL", "purchase_date": "2025-01-20"},
    }
    device = device_registry.get(state["product_serial"], {})

    audit_entry = {
        "node": "doc_intel",
        "timestamp": datetime.utcnow().isoformat(),
        "found": bool(device),
        "serial": state["product_serial"],
    }
    return {
        "product_model": device.get("model"),
        "purchase_date": device.get("purchase_date"),
        "audit_log": [audit_entry],
    }

# wams_agent_service/nodes/eligibility.py
async def eligibility_node(state: ClaimState) -> dict:
    """
    Node 2: EligibilityCheck — call wams-rag-service via HTTP.
    """
    import httpx
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            "http://wams-rag-service:8001/query",
            json={
                "query": f"{state['issue_description']} for {state['product_model']}",
                "product_serial": state["product_serial"],
            },
            timeout=30.0,
        )
    data = resp.json()

    audit_entry = {
        "node": "eligibility",
        "timestamp": datetime.utcnow().isoformat(),
        "eligible": data.get("eligible"),
        "clause_ref": data.get("clause_ref"),
        "confidence": data.get("confidence"),
    }
    return {
        "eligible": data.get("eligible"),
        "clause_ref": data.get("clause_ref"),
        "eligibility_confidence": data.get("confidence", 0.0),
        "audit_log": [audit_entry],
    }
```

---

## WED 10 JUN — Self-Study: WAMS Claim State Machine — First 2 Nodes (1h)

### Lab Practice

Set up the `wams-agent-service` project and wire the first two nodes:

```bash
cd ~/wams-ai
uv init wams-agent-service
cd wams-agent-service
uv add fastapi uvicorn pydantic langgraph langchain-anthropic httpx python-dotenv
```

```
wams-agent-service/
├── .env
├── pyproject.toml
├── main.py
├── graph/
│   ├── __init__.py
│   ├── state.py        ← ClaimState TypedDict
│   ├── graph.py        ← StateGraph assembly
│   └── nodes/
│       ├── doc_intel.py
│       ├── eligibility.py
│       ├── fraud_score.py
│       └── decision.py
└── Dockerfile
```

**Test with 2 nodes:**

```python
# graph/graph.py
from langgraph.graph import StateGraph, END
from graph.state import ClaimState
from graph.nodes.doc_intel import doc_intel_node
from graph.nodes.eligibility import eligibility_node

def build_graph():
    g = StateGraph(ClaimState)
    g.add_node("doc_intel", doc_intel_node)
    g.add_node("eligibility", eligibility_node)
    g.add_edge("doc_intel", "eligibility")
    g.add_edge("eligibility", END)
    g.set_entry_point("doc_intel")
    return g.compile()

# Quick test
if __name__ == "__main__":
    import asyncio
    graph = build_graph()
    result = asyncio.run(graph.ainvoke({
        "claim_id": "CLM-2026-000001",
        "customer_id": "C001",
        "product_serial": "SA2024KA001",
        "claim_amount_inr": 8500,
        "issue_description": "Compressor not cooling after 19 months",
        "product_model": None, "purchase_date": None,
        "eligible": None, "clause_ref": None,
        "eligibility_confidence": 0.0, "fraud_score": 0.0,
        "fraud_reasons": [], "decision": None, "decision_reason": None,
        "requires_human_review": False, "audit_log": [],
    }))
    print(f"Eligible: {result['eligible']}, Clause: {result['clause_ref']}")
    print(f"Audit log: {result['audit_log']}")
```

---

## THU 11 JUN — Sasmita M4: Branching Graphs + Checkpoints (1.5h)

### Theory — Conditional Edges and Graph Persistence

**Conditional edges — routing by fraud score:**

```python
from langgraph.graph import StateGraph, END

def route_by_fraud_score(state: ClaimState) -> str:
    """
    Routing function: returns the name of the next node.
    Called after fraud_score node completes.
    """
    score = state["fraud_score"]
    if score < 0.4:
        return "decision"        # auto-approve path
    elif score < 0.7:
        return "human_review"    # HITL path
    else:
        return "auto_reject"     # auto-reject path

# Wire conditional edge
graph.add_conditional_edges(
    "fraud_score",               # source node
    route_by_fraud_score,        # routing function
    {
        "decision": "decision",
        "human_review": "human_review",
        "auto_reject": "auto_reject",
    }
)
```

**Checkpoints — graph persistence:**

```python
from langgraph.checkpoint.memory import MemorySaver  # dev only
# from langgraph.checkpoint.postgres import PostgresSaver  # production

memory = MemorySaver()
graph = build_graph().compile(checkpointer=memory)

# Run with thread_id → every state transition is saved
config = {"configurable": {"thread_id": "CLM-2026-000001"}}
result = await graph.ainvoke(initial_state, config=config)

# Resume from checkpoint (HITL resume)
resumed = await graph.ainvoke(None, config=config)
```

### WAMS Application — Fraud Score Node

```python
# graph/nodes/fraud_score.py
async def fraud_score_node(state: ClaimState) -> dict:
    """
    Node 3: FraudScoring — heuristic + LLM-based fraud detection.
    """
    score = 0.0
    reasons = []

    # Rule 1: claim amount relative to product age
    if state["claim_amount_inr"] > 50_000:
        score += 0.2
        reasons.append("High claim amount > ₹50,000")

    # Rule 2: claim filed very close to warranty expiry
    if state["purchase_date"]:
        from datetime import date, datetime
        purchase = datetime.strptime(state["purchase_date"], "%Y-%m-%d").date()
        months_old = (date.today() - purchase).days / 30
        if months_old > 55:   # close to 5-year expiry
            score += 0.3
            reasons.append("Claim filed near warranty expiry")

    # Rule 3: LLM fraud signal from issue description
    from langchain_anthropic import ChatAnthropic
    llm = ChatAnthropic(model="claude-haiku-4-5-20251001")   # cheap model for scoring
    prompt = f"""Assess fraud probability for this warranty claim (0.0=legitimate, 1.0=fraud):
Issue: {state['issue_description']}
Product: {state['product_model']}
Amount: ₹{state['claim_amount_inr']}
Respond with ONLY a float like: 0.15"""
    llm_score = float((await llm.ainvoke(prompt)).content.strip())
    score = min(1.0, score + llm_score * 0.5)

    audit_entry = {
        "node": "fraud_score",
        "timestamp": __import__('datetime').datetime.utcnow().isoformat(),
        "fraud_score": score,
        "reasons": reasons,
    }
    return {
        "fraud_score": round(score, 3),
        "fraud_reasons": reasons,
        "requires_human_review": score >= 0.4,
        "audit_log": [audit_entry],
    }
```

---

## THU 11 JUN — Self-Study: Add Fraud Node + Conditional Edge (1h)

### Lab Practice

```python
# graph/graph.py — updated with fraud + routing
from graph.nodes.fraud_score import fraud_score_node

def route_by_fraud(state: ClaimState) -> str:
    s = state["fraud_score"]
    return "decision" if s < 0.4 else ("human_review" if s < 0.7 else "auto_reject")

def build_graph():
    g = StateGraph(ClaimState)
    g.add_node("doc_intel", doc_intel_node)
    g.add_node("eligibility", eligibility_node)
    g.add_node("fraud_score", fraud_score_node)
    g.add_node("decision", decision_node)           # stub for now
    g.add_node("human_review", human_review_node)   # stub for now
    g.add_node("auto_reject", auto_reject_node)     # stub for now

    g.add_edge("doc_intel", "eligibility")
    g.add_edge("eligibility", "fraud_score")
    g.add_conditional_edges("fraud_score", route_by_fraud,
        {"decision": "decision", "human_review": "human_review", "auto_reject": "auto_reject"})
    g.add_edge("decision", END)
    g.add_edge("human_review", END)      # HITL: graph pauses here with interrupt_before
    g.add_edge("auto_reject", END)

    g.set_entry_point("doc_intel")
    return g.compile()
```

**Test routing:**

```python
# Test 3 different paths
test_cases = [
    ("SA2024KA001", 5000, "Compressor failure"),       # expect: decision (low fraud)
    ("LG2025MH001", 45000, "Motor issue near expiry"), # expect: human_review
    ("VL2023TN001", 80000, "Full replacement request"),# expect: auto_reject
]
```

---

## FRI 12 JUN — Sasmita M4: Human-in-the-Loop Approval Gates (1.5h)

### Theory — interrupt_before and interrupt_after

```python
# HITL: compile graph with interrupt points
from langgraph.checkpoint.memory import MemorySaver

memory = MemorySaver()
graph = build_raw_graph().compile(
    checkpointer=memory,
    interrupt_before=["human_review"]  # pause BEFORE human_review node
)

config = {"configurable": {"thread_id": claim_id}}

# Step 1: Run until HITL gate
state = await graph.ainvoke(initial_state, config=config)
# Graph is now paused at human_review node

# Step 2: Ops team reviews → approve
# (In production: FastAPI endpoint receives ops team HTTP request)
override = {"decision": "APPROVED", "decision_reason": "Reviewed — legitimate claim"}
await graph.aupdate_state(config, override, as_node="human_review")

# Step 3: Resume
final_state = await graph.ainvoke(None, config=config)
```

### WAMS HITL FastAPI Endpoint

```python
# main.py — HITL resume endpoint
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

class HITLResumeRequest(BaseModel):
    claim_id: str
    approver_id: str
    decision: str           # APPROVED | REJECTED
    decision_reason: str

@app.post("/claims/resume")
async def resume_claim(req: HITLResumeRequest):
    config = {"configurable": {"thread_id": req.claim_id}}
    state = await graph.aget_state(config)
    if not state:
        raise HTTPException(404, "Claim not found or not awaiting review")

    # Apply human decision
    await graph.aupdate_state(config, {
        "decision": req.decision,
        "decision_reason": req.decision_reason,
        "audit_log": [{
            "node": "human_review",
            "approver_id": req.approver_id,
            "decision": req.decision,
            "timestamp": datetime.utcnow().isoformat(),
        }]
    }, as_node="human_review")

    # Resume graph
    final = await graph.ainvoke(None, config=config)
    return {"claim_id": req.claim_id, "decision": final["decision"]}
```

---

## FRI 12 JUN — Self-Study: Wire LangGraph into FastAPI (1h)

### Lab Practice

```python
# main.py — complete wams-agent-service
from fastapi import FastAPI, HTTPException
from graph.graph import build_graph
from graph.state import ClaimState
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.graph = build_graph()
    yield

app = FastAPI(title="wams-agent-service", version="1.0.0", lifespan=lifespan)

class ProcessClaimRequest(BaseModel):
    claim_id: str
    customer_id: str
    product_serial: str
    claim_amount_inr: int
    issue_description: str

class ProcessClaimResponse(BaseModel):
    claim_id: str
    decision: str
    decision_reason: str
    clause_ref: str | None
    fraud_score: float
    requires_human_review: bool
    audit_log: list[dict]

@app.post("/process-claim", response_model=ProcessClaimResponse)
async def process_claim(req: ProcessClaimRequest):
    initial: ClaimState = {
        **req.model_dump(),
        "product_model": None, "purchase_date": None,
        "eligible": None, "clause_ref": None,
        "eligibility_confidence": 0.0, "fraud_score": 0.0,
        "fraud_reasons": [], "decision": None, "decision_reason": None,
        "requires_human_review": False, "audit_log": [],
    }
    config = {"configurable": {"thread_id": req.claim_id}}
    result = await app.state.graph.ainvoke(initial, config=config)
    return ProcessClaimResponse(**{k: result.get(k) for k in ProcessClaimResponse.model_fields})

@app.get("/health")
def health(): return {"status": "ok", "service": "wams-agent-service"}
```

**Test:**
```bash
curl -X POST http://localhost:8002/process-claim \
  -H "Content-Type: application/json" \
  -d '{
    "claim_id": "CLM-2026-000001",
    "customer_id": "C001",
    "product_serial": "SA2024KA001",
    "claim_amount_inr": 8500,
    "issue_description": "Compressor not cooling after 19 months"
  }'
```

---

## SAT 13 JUN — Weekend Lab 1 (3h): Complete wams-agent-service

### Lab Goals

Complete all 4 nodes + HITL gate + audit log write to PostgreSQL.

**Step 1: Decision node (30 min)**

```python
# graph/nodes/decision.py
async def decision_node(state: ClaimState) -> dict:
    decision = "APPROVED" if state.get("eligible") else "REJECTED"
    reason = (
        f"Eligible per {state.get('clause_ref', 'warranty terms')}."
        if state.get("eligible")
        else f"Not covered: {state.get('decision_reason', 'see clause')}."
    )
    return {
        "decision": decision,
        "decision_reason": reason,
        "audit_log": [{"node": "decision", "decision": decision,
                       "timestamp": __import__('datetime').datetime.utcnow().isoformat()}],
    }
```

**Step 2: PostgreSQL audit log (60 min)**

```sql
-- migration: audit_log table
CREATE TABLE IF NOT EXISTS wams_claim_audit_log (
    id          BIGSERIAL PRIMARY KEY,
    claim_id    VARCHAR(30) NOT NULL,
    node_name   VARCHAR(50) NOT NULL,
    event_data  JSONB       NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX ON wams_claim_audit_log(claim_id);
```

```python
# Async PostgreSQL write after each claim decision
import asyncpg

async def write_audit_log(claim_id: str, audit_log: list[dict], pool: asyncpg.Pool):
    async with pool.acquire() as conn:
        for entry in audit_log:
            await conn.execute(
                "INSERT INTO wams_claim_audit_log(claim_id, node_name, event_data) "
                "VALUES($1, $2, $3::jsonb)",
                claim_id, entry.get("node", "unknown"), __import__('json').dumps(entry)
            )
```

**Step 3: Docker + compose (30 min)**

```dockerfile
# Dockerfile for wams-agent-service
FROM python:3.12-slim
WORKDIR /app
RUN pip install uv --no-cache-dir
COPY pyproject.toml .
RUN uv sync --no-dev
COPY . .
EXPOSE 8002
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8002"]
```

```yaml
# docker-compose addition
  wams-agent-service:
    build: ./wams-agent-service
    ports: ["8002:8002"]
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      DATABASE_URL: postgresql://wams:wams@postgres:5432/wams
      RAG_SERVICE_URL: http://wams-rag-service:8001
    depends_on: [postgres, wams-rag-service]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8002/health"]
      interval: 30s
```

**Step 4: Test all 3 routing paths (60 min)**

```bash
# Path 1: auto-approve (low fraud)
curl -X POST http://localhost:8002/process-claim \
  -d '{"claim_id":"CLM-001","customer_id":"C001","product_serial":"SA2024KA001",
       "claim_amount_inr":8500,"issue_description":"Compressor not cooling"}'

# Path 2: auto-reject (high fraud)
curl -X POST http://localhost:8002/process-claim \
  -d '{"claim_id":"CLM-002","customer_id":"C002","product_serial":"LG2025MH001",
       "claim_amount_inr":95000,"issue_description":"Total replacement near expiry"}'

# Path 3: HITL (check audit log — should show requires_human_review: true)
```

---

## SUN 14 JUN — Weekend Lab 2 (3h): Java → Python Integration Test

### Lab Goals

Prove the full Java ClaimsService → Python wams-agent-service round-trip works.

**Java caller (Spring Boot RestClient):**

```java
// ClaimsAIClient.java (Java 25, Spring Boot 3.5)
@Component
public class ClaimsAIClient {

    private final RestClient restClient;

    public ClaimsAIClient(RestClient.Builder builder,
                          @Value("${wams.agent.service.url:http://localhost:8002}") String baseUrl) {
        this.restClient = builder.baseUrl(baseUrl).build();
    }

    public record ProcessClaimRequest(
        String claimId, String customerId, String productSerial,
        int claimAmountInr, String issueDescription
    ) {}

    public record ProcessClaimResponse(
        String claimId, String decision, String decisionReason,
        String clauseRef, double fraudScore, boolean requiresHumanReview
    ) {}

    public ProcessClaimResponse processClaim(ProcessClaimRequest request) {
        return restClient.post()
            .uri("/process-claim")
            .contentType(MediaType.APPLICATION_JSON)
            .body(request)
            .retrieve()
            .onStatus(HttpStatusCode::is5xxServerError,
                (req, res) -> { throw new ClaimProcessingException("AI service error: " + res.getStatusCode()); })
            .body(ProcessClaimResponse.class);
    }
}
```

**Integration test:**

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@TestPropertySource(properties = "wams.agent.service.url=http://localhost:8002")
class ClaimsAIClientIntegrationTest {

    @Autowired ClaimsAIClient client;

    @Test
    void processClaim_compressorFailure_shouldApprove() {
        var request = new ProcessClaimRequest(
            "CLM-TEST-001", "C001", "SA2024KA001", 8500,
            "Compressor not cooling after 19 months"
        );
        var response = client.processClaim(request);

        assertThat(response.decision()).isEqualTo("APPROVED");
        assertThat(response.fraudScore()).isLessThan(0.4);
        assertThat(response.clauseRef()).contains("Clause 2.1");
    }
}
```

**Checklist for Sunday lab:**
- [ ] docker-compose up: postgres + wams-rag-service + wams-agent-service all healthy
- [ ] Java Spring Boot ClaimsAIClient compiles and passes integration test
- [ ] All 3 routing paths (approve / HITL / reject) tested
- [ ] Audit log in PostgreSQL verified: `SELECT * FROM wams_claim_audit_log ORDER BY created_at DESC LIMIT 10;`
- [ ] HITL resume endpoint tested with curl

---

## Week 3 Checklist — Complete Before Monday 15 Jun

### Theory
- [ ] LCEL: can build a chain with retry + fallback in < 10 minutes
- [ ] LangGraph: can explain StateGraph, node, edge, conditional edge verbally
- [ ] TypedDict state schema: know why `operator.add` reducer is needed for audit_log
- [ ] `interrupt_before` pattern: understand how HITL pause/resume works
- [ ] ReAct vs LangGraph: know when you need a full graph vs a simple ReAct loop

### Build
- [ ] `wams-agent-service` project created with uv
- [ ] All 4 nodes implemented: doc_intel, eligibility, fraud_score, decision
- [ ] Conditional edge routing works: auto-approve / HITL / auto-reject
- [ ] PostgreSQL audit log writing after every claim
- [ ] Docker container builds and runs on port 8002
- [ ] All 3 routing path tests passing
- [ ] Java ClaimsService → Python integration test green

---

## Week 4 Preview (15–21 Jun 2026)

**Sasmita:** M5 Agentic RAG (adaptive retrieval, query rewriting, reranking, evaluation) → M6 Knowledge Graphs (Neo4j ontology, provenance, constraints)

**Self-study:** Upgrade wams-rag-service with query rewriting for Tamil-English mix + evidence-first output schema. Load WAMS product catalog + warranty clauses into Neo4j Aura.

**Weekend Lab:**
- SAT: WAMS Agentic RAG evaluation against 20 ground-truth queries (target recall@3 ≥ 0.8)
- SUN: Neo4j 100 nodes + constraints + audit trail Cypher verification

**Key deliverable:** Agentic RAG with citations and evaluation metrics. Neo4j growing toward production-grade knowledge graph.
