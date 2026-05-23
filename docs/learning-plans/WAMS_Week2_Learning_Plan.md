# WAMS AI — Week 2 Learning Plan
## 30 May – 05 Jun 2026 · RAG Pipelines + Agent Internals + WAMS Build

---

## Schedule at a Glance

| Day | Sasmita (1.5h) | Self-Study / Build (1–3h) | Total |
|-----|----------------|---------------------------|-------|
| Sat 30 May | M2: Perception, Cognition, Action, Security | Ed Core Wk5: document loaders + text splitting | 2.5h |
| Sun 31 May | M2: Reflection, Tool-use, Planning patterns | Ed Core Wk5: embeddings + ChromaDB | 2.5h |
| Mon 01 Jun | M2: ReAct pattern — Reason + Act cycles | Ed Core Wk5: LCEL retriever chain | 2.5h |
| Tue 02 Jun | M3: LangChain data ingestion deep-dive | WAMS: FastAPI scaffold + Docker setup | 2.5h |
| Wed 03 Jun | M3: Text splitting strategies | WAMS: wire RAG chain into FastAPI /query | 2.5h |
| **Thu 04 Jun** | — | **LAB: wams-rag-service end-to-end with citations** | **3h** |
| **Fri 05 Jun** | — | **LAB: Neo4j 50 nodes + multi-hop Cypher queries** | **3h** |
| **TOTAL** | | | **18.5h** |

---

## What You Are Building This Week

```
Week 1 foundations     →    Week 2 deliverables
──────────────────────────────────────────────────────────────────
FastAPI scaffold       →    FastAPI /query returning real answers
ChromaDB empty         →    ChromaDB with warranty PDFs embedded
Neo4j 20 nodes         →    Neo4j 50 nodes + multi-hop traversal
LLM call (direct)      →    LCEL RAG chain (retrieve → prompt → LLM)
Theory: RAG concepts   →    Working: wams-rag-service in Docker
```

The **wams-rag-service** is the Week 2 centrepiece. By Friday, a Java
`ClaimsService` will call `/query` and get back a warranty decision with
a source clause reference.

---

## Agent Internals You Are Learning This Week

```
┌──────────────────────────────────────────────────────────────────────┐
│  AGENT INTERNAL MODULE    WHAT IT DOES           WAMS EXAMPLE         │
├──────────────────────────────────────────────────────────────────────┤
│  Perception               Read & parse inputs     PDF warranty doc     │
│                           (document loaders)      Bill image (OCR)     │
├──────────────────────────────────────────────────────────────────────┤
│  Memory (short-term)      Context window          Claim details        │
│  Memory (long-term)       Vector DB / SQL         ChromaDB + PostgreSQL│
├──────────────────────────────────────────────────────────────────────┤
│  Cognition                LLM reasoning           eligibility decision  │
│                           + ReAct loop            + fraud score check  │
├──────────────────────────────────────────────────────────────────────┤
│  Action                   Write to DB, call API   update claim.status  │
│                           send notification        dispatch SMS         │
├──────────────────────────────────────────────────────────────────────┤
│  Reflection               Self-critique output    if confidence < 0.7  │
│                           retry with new query    rewrite + re-retrieve│
├──────────────────────────────────────────────────────────────────────┤
│  Tool use                 Call external APIs      Razorpay, SMS, maps  │
│  Planning                 Multi-step task plan    claim approval flow  │
│  Security                 Input allowlist         block prompt inject   │
└──────────────────────────────────────────────────────────────────────┘
```

---

## SAT 30 MAY — Sasmita M2: Perception, Cognition, Action, Security (1.5h)

### Theory — Agent internals: the four core modules

**Perception** is how an agent reads the world. In WAMS:

```
Input sources the WAMS eligibility agent must perceive:
  1. Claim form (JSON via REST from ClaimsService)
  2. Warranty PDF (PyPDFLoader → text chunks in ChromaDB)
  3. Purchase bill image (future: OCR with Tesseract or vision model)
  4. Customer history (SQL query result as structured text)
```

**Cognition** is the LLM reasoning step. Key insight: **the LLM does not
"know" your warranty terms** — it reasons over retrieved text you provide.
This is why RAG matters: without retrieval, the LLM hallucinates warranty
clauses that do not exist in your actual contracts.

**Action** is a tool call: writing to a database, calling an API, sending
an event. Actions must be *idempotent* and *auditable* in WAMS — every
claim decision writes to `claim_audit_log` with the LLM reasoning trace.

**Security** for agentic AI:

```
Threat                       WAMS Mitigation
─────────────────────────────────────────────────────
Prompt injection             Input allowlist (claims only from Java service)
Data exfiltration            wams-rag-service has no outbound calls except Anthropic API
Hallucinated tool calls      Tool schema validation before execution
Over-permissioned agent      wams-rag-service = read-only DB access
```

### Java mental model comparison

```
Agent Module   Java Equivalent
────────────────────────────────────────────────────────────
Perception     @RequestBody parsing + validation (Bean Validation)
Cognition      @Service business logic layer (the "brain")
Action         Repository.save() + EventPublisher.publish()
Security       Spring Security + @PreAuthorize + input validation
Reflection     Retry pattern (resilience4j) with modified input
```

### WAMS application — map M2 concepts to claim processing

```
WAMS Claim Processing Agent — internal module breakdown:

PERCEPTION
  ClaimFormParser.parse(claimJson)          ← from Java REST call
  WarrantyRetriever.retrieve(productModel)  ← ChromaDB similarity search
  CustomerHistoryFetcher.fetch(customerId)  ← PostgreSQL query → string

COGNITION (LLM call)
  system: "You are a warranty eligibility expert..."
  user:   claim_form + retrieved_warranty_clauses + customer_history
  output: {eligible, reason, clause_ref, confidence, suggested_action}

ACTION
  if eligible:   update claim SET status='APPROVED', eligible_flag=true
  if not:        update claim SET status='REJECTED', eligible_flag=false
  always:        insert into claim_audit_log (claim_id, llm_reasoning, confidence)

SECURITY
  Only ClaimsService IP/service-account can call /query
  Input validated against ClaimQueryRequest Pydantic model
  No shell tools, no file write tools in agent tool list
```

---

## SAT 30 MAY — Self-Study: Ed Donner Core Wk5 — Document Loaders + Text Splitting (1h)

### Theory — RAG pipeline stage 1: ingestion

```
RAG Ingestion Pipeline:

  PDF / Text file
       │
       ▼  PyPDFLoader / TextLoader / WebBaseLoader
  Raw text pages
       │
       ▼  RecursiveCharacterTextSplitter
  Text chunks  (e.g. 500 chars, 50 overlap)
       │
       ▼  OpenAIEmbeddings / CohereEmbeddings / HuggingFaceEmbeddings
  Embedding vectors  (e.g. 1536-dim float arrays)
       │
       ▼  Chroma.from_documents()
  ChromaDB  (persisted to disk)
```

**Why chunk size matters for WAMS warranty docs:**

| Chunk size | Precision | Recall | Best for |
|-----------|-----------|--------|----------|
| 200 chars | High — single clause | Low — misses context | Legal clause lookup |
| 500 chars | Balanced | Balanced | **WAMS default** |
| 1000 chars | Low — noisy retrieval | High | Topic overviews |

Warranty PDFs have numbered clauses (e.g. "3.1 Compressor Coverage — 5
years from invoice date…"). 500-char chunks respect clause boundaries.

### Lab practice — ingest WAMS warranty PDF

**File:** `wams-rag-service/scripts/ingest_warranty_docs.py`

```python
import os
from langchain_community.document_loaders import PyPDFLoader, TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_anthropic import ChatAnthropic
from langchain_community.embeddings import HuggingFaceEmbeddings

# ── 1. Load documents ─────────────────────────────────────────────────────────
loaders = [
    PyPDFLoader("data/samsung_warranty_india_2024.pdf"),
    PyPDFLoader("data/lg_warranty_india_2024.pdf"),
    TextLoader("data/wams_warranty_clauses.txt"),          # fallback plain text
]

docs = []
for loader in loaders:
    docs.extend(loader.load())

print(f"Loaded {len(docs)} pages/documents")

# ── 2. Split into chunks ──────────────────────────────────────────────────────
splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50,
    separators=["\n\n", "\n", ". ", " ", ""],   # legal doc hierarchy
)
chunks = splitter.split_documents(docs)
print(f"Split into {len(chunks)} chunks")

# ── 3. Embed + store ──────────────────────────────────────────────────────────
# Use HuggingFace (free, no API key needed for embedding)
embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./data/chroma",
    collection_name="wams_warranty_clauses",
)
vectorstore.persist()
print(f"Stored {len(chunks)} chunks in ChromaDB at ./data/chroma")

# ── 4. Quick retrieval test ───────────────────────────────────────────────────
results = vectorstore.similarity_search(
    "Samsung compressor warranty period India",
    k=3,
)
for i, doc in enumerate(results, 1):
    print(f"\n--- Result {i} ---")
    print(doc.page_content[:200])
    print(f"Source: {doc.metadata.get('source', 'unknown')}, Page: {doc.metadata.get('page', '?')}")
```

**Expected output:**
```
Loaded 24 pages/documents
Split into 187 chunks
Stored 187 chunks in ChromaDB at ./data/chroma

--- Result 1 ---
3.1 COMPRESSOR WARRANTY
The compressor unit of Samsung room air conditioners is covered under warranty
for a period of FIVE (5) years from the original date of purchase...
Source: data/samsung_warranty_india_2024.pdf, Page: 3
```

> **If you don't have a real PDF yet:** create `data/wams_warranty_clauses.txt`
> with 10 warranty clause paragraphs (Samsung AC, LG WM, Voltas AC).
> The ingestion pipeline works identically for `.txt` files.

---

## SUN 31 MAY — Sasmita M2: Reflection, Tool-use, Planning (1.5h)

### Theory — The three advanced agent patterns

**Reflection / self-critique:**

The agent evaluates its own output before returning it. In WAMS:

```python
# Reflection loop — WAMS eligibility agent
def eligibility_with_reflection(claim: dict, max_retries: int = 2) -> dict:
    for attempt in range(max_retries + 1):
        result = run_eligibility_chain(claim)

        # Self-critique: confidence gate
        if result["confidence"] >= 0.75:
            return result

        # Low confidence → reflection prompt
        reflection = run_reflection_prompt(
            original_query=claim,
            low_quality_answer=result,
            instruction="Rewrite the retrieval query to be more specific about the component type."
        )
        claim["refined_query"] = reflection["improved_query"]

    # After max retries → escalate to human
    return {**result, "suggested_action": "ESCALATE_TO_HUMAN"}
```

**Tool use pattern:**

Agents call external tools (functions) as JSON-described capabilities.
Claude's tool use API:

```python
tools = [
    {
        "name": "get_customer_history",
        "description": "Retrieve past claims for a customer from WAMS database",
        "input_schema": {
            "type": "object",
            "properties": {
                "customer_id": {"type": "string", "description": "WAMS customer UUID"},
                "limit": {"type": "integer", "default": 5}
            },
            "required": ["customer_id"]
        }
    },
    {
        "name": "check_device_warranty_status",
        "description": "Check if a device serial number is registered and under warranty",
        "input_schema": {
            "type": "object",
            "properties": {
                "serial_number": {"type": "string"},
                "brand": {"type": "string", "enum": ["Samsung", "LG", "Voltas", "Daikin"]}
            },
            "required": ["serial_number", "brand"]
        }
    }
]
```

**Planning pattern:**

The LLM first creates a plan (list of steps), then executes each step.
Used in WAMS for complex AMC renewal decisions:

```
Planner output for "AMC renewal for customer C-001":
  Step 1: check current AMC expiry date
  Step 2: retrieve customer's claim history (last 12 months)
  Step 3: assess claim frequency (> 3 claims → flag for manual review)
  Step 4: calculate renewal price (base + claims surcharge)
  Step 5: generate renewal offer letter
  Step 6: send notification

Executor: calls tool or LLM for each step in sequence
```

### WAMS application — design the reflection gate

Write this in your notes (architecture decision):

```
WAMS Eligibility Agent — confidence thresholds:

  confidence ≥ 0.85  →  AUTO APPROVE / AUTO REJECT  (no human needed)
  confidence 0.65–0.84  →  SUGGEST decision, flag for senior reviewer
  confidence < 0.65  →  ESCALATE immediately, do not auto-suggest

Reflection trigger: confidence < 0.75 → rewrite retrieval query once, retry
Second attempt still low → escalate (never reflect more than once in prod)
```

---

## SUN 31 MAY — Self-Study: Ed Core Wk5 — Embeddings + ChromaDB (1h)

### Theory — What embeddings actually are

An embedding is a dense vector (list of floats) that captures semantic
meaning. Two sentences that mean the same thing have similar vectors even
if they use different words:

```
"Is the compressor under warranty?" → [0.12, -0.45, 0.87, ... ] (1536 dims)
"Does the AC compressor coverage apply?" → [0.13, -0.44, 0.85, ... ]

Cosine similarity ≈ 0.97  ← very similar meaning

"What is the capital of France?"  → [0.89, 0.12, -0.33, ... ]

Cosine similarity ≈ 0.08  ← completely different topic
```

**Java mental model:** Embeddings ≈ a HashMap where the key is semantic
meaning rather than an exact string. `vectorStore.similaritySearch("compressor")` ≈
`map.getByConceptualSimilarity("compressor")`.

### Lab practice — embed + query ChromaDB

```python
# File: wams-rag-service/scripts/test_retrieval.py
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

vectorstore = Chroma(
    persist_directory="./data/chroma",
    embedding_function=embeddings,
    collection_name="wams_warranty_clauses",
)

# Test queries — run all 10, check results are sensible
TEST_QUERIES = [
    "Samsung AC compressor warranty period",
    "LG washing machine motor coverage",
    "Voltas window AC gas leakage warranty",
    "what parts are excluded from warranty",
    "AMC annual maintenance contract renewal process",
    "water damage claim rejection clause",
    "service provider dispatch timeline",
    "warranty void conditions",
    "out of warranty repair cost estimate",
    "fraud claim indicators and penalties",
]

print(f"ChromaDB collection has {vectorstore._collection.count()} chunks\n")

for query in TEST_QUERIES:
    results = vectorstore.similarity_search(query, k=2)
    print(f"Q: {query}")
    for r in results:
        print(f"  → {r.page_content[:120].strip()}")
    print()
```

---

## MON 01 JUN — Sasmita M2: ReAct Pattern (1.5h)

### Theory — Reason + Act: the fundamental agentic loop

ReAct = **Re**ason + **Act**. The LLM alternates between:
- **Thought**: reasoning about the current state
- **Action**: calling a tool or returning a result
- **Observation**: the tool result, fed back into context
- Repeat until done

```
ReAct trace for WAMS fraud detection:

Thought: I need to assess if this claim (₹45,000 AC repair) is suspicious.
         The purchase date is 13 months ago — just outside 1-year parts warranty.
         Let me check the customer's claim history first.

Action: get_customer_history(customer_id="C-4421", limit=10)

Observation: [3 claims in 14 months — AC repair ₹12k, ₹18k, ₹45k]

Thought: Three AC claims in 14 months, escalating amounts. The pattern suggests
         potential fraud (deliberate damage or misuse). The ₹45k amount also
         exceeds the device's current market value (₹38k for this model).

Action: calculate_fraud_score(claim_id="CLM-2024-8871", pattern="escalating_amounts")

Observation: fraud_score=0.78 (HIGH)

Thought: fraud_score above 0.75 threshold. Do not auto-approve. Flag for human review.

Action: update_claim_status(claim_id="CLM-2024-8871", status="FRAUD_REVIEW", fraud_score=0.78)

Final answer: Claim flagged for fraud review. Auto-approval blocked.
```

### Java mental model — ReAct vs Java patterns

```
ReAct Concept          Java Equivalent
──────────────────────────────────────────────────────────────────
Thought                Business logic reasoning (service layer)
Action → tool call     External API call / Repository method
Observation            Method return value fed back into context
ReAct loop             while(!done) { think(); act(); observe(); }
Tool schema            Java interface / method signature
Max iterations         Circuit breaker max attempts (resilience4j)
```

### LangGraph implementation of ReAct for WAMS

```python
# File: wams-ai-services/agents/fraud_detection_agent.py
from langgraph.graph import StateGraph, END
from langgraph.prebuilt import ToolNode
from langchain_anthropic import ChatAnthropic
from typing import TypedDict, Annotated
import operator

# ── State definition ──────────────────────────────────────────────────────────
class FraudDetectionState(TypedDict):
    claim_id: str
    messages: Annotated[list, operator.add]
    fraud_score: float
    decision: str

# ── Tools ─────────────────────────────────────────────────────────────────────
from langchain_core.tools import tool

@tool
def get_customer_history(customer_id: str, limit: int = 10) -> list[dict]:
    """Retrieve past claims for a customer from WAMS PostgreSQL database."""
    # In production: call WAMS PostgreSQL via SQLAlchemy
    # For now: return mock data
    return [
        {"claim_id": "CLM-001", "amount": 12000, "date": "2025-03-01", "status": "APPROVED"},
        {"claim_id": "CLM-002", "amount": 18000, "date": "2025-08-15", "status": "APPROVED"},
        {"claim_id": "CLM-003", "amount": 45000, "date": "2026-05-23", "status": "PENDING"},
    ]

@tool
def get_device_market_value(brand: str, model: str, age_months: int) -> dict:
    """Look up current market value for a device model."""
    # Simplified: real implementation calls a pricing API
    base_prices = {"Samsung": 42000, "LG": 38000, "Voltas": 28000}
    depreciation = max(0.4, 1 - (age_months * 0.03))
    current_value = int(base_prices.get(brand, 35000) * depreciation)
    return {"brand": brand, "model": model, "current_market_value": current_value}

# ── Agent ─────────────────────────────────────────────────────────────────────
tools = [get_customer_history, get_device_market_value]
llm = ChatAnthropic(model="claude-sonnet-4-6").bind_tools(tools)

def fraud_agent_node(state: FraudDetectionState):
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

def should_continue(state: FraudDetectionState):
    last = state["messages"][-1]
    if last.tool_calls:
        return "tools"
    return END

# ── Graph ─────────────────────────────────────────────────────────────────────
workflow = StateGraph(FraudDetectionState)
workflow.add_node("agent", fraud_agent_node)
workflow.add_node("tools", ToolNode(tools))
workflow.set_entry_point("agent")
workflow.add_conditional_edges("agent", should_continue)
workflow.add_edge("tools", "agent")
fraud_graph = workflow.compile()
```

---

## MON 01 JUN — Self-Study: Ed Core Wk5 — LCEL Retriever Chain (1h)

### Theory — LCEL: LangChain Expression Language

LCEL is LangChain's pipe syntax for composing chains. Think of it as Java
`Stream` chaining but for LLM pipelines:

```python
# Java Stream equivalent:
# list.stream().filter(...).map(...).collect(...)

# LCEL equivalent:
chain = retriever | prompt | llm | output_parser
result = chain.invoke({"question": "Is compressor covered?"})
```

Each `|` passes the output of the left component as input to the right.

### Lab practice — build the WAMS warranty RAG chain

```python
# File: wams-rag-service/app/rag_chain.py
from langchain_anthropic import ChatAnthropic
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import JsonOutputParser
from langchain_core.runnables import RunnablePassthrough
from pydantic import BaseModel, Field

# ── Output schema ─────────────────────────────────────────────────────────────
class WarrantyDecision(BaseModel):
    eligible: bool = Field(description="Whether the claim is covered under warranty")
    reason: str = Field(description="Explanation referencing specific warranty clause")
    clause_ref: str = Field(description="Warranty clause number/name e.g. '3.1 Compressor'")
    confidence: float = Field(description="Confidence 0.0–1.0", ge=0.0, le=1.0)
    suggested_action: str = Field(description="APPROVE / REJECT / ESCALATE / FRAUD_REVIEW")

# ── Prompt ─────────────────────────────────────────────────────────────────────
SYSTEM = """You are a warranty eligibility expert for WAMS (Warranty and AMC Management System).
You answer only based on the warranty clauses provided in context — do NOT use general knowledge.
If the context does not contain enough information, set confidence below 0.6 and action to ESCALATE.

Always respond with valid JSON matching the schema exactly."""

PROMPT = ChatPromptTemplate.from_messages([
    ("system", SYSTEM),
    ("human", """WARRANTY CLAUSES (retrieved):
{context}

CLAIM DETAILS:
Product: {product}
Brand: {brand}
Purchase date: {purchase_date}
Claim date: {claim_date}
Issue reported: {issue}
Region: {region}

Assess warranty eligibility and respond in JSON.""")
])

# ── Retriever ─────────────────────────────────────────────────────────────────
embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)
vectorstore = Chroma(
    persist_directory="./data/chroma",
    embedding_function=embeddings,
    collection_name="wams_warranty_clauses",
)
retriever = vectorstore.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 4},
)

def format_docs(docs) -> str:
    return "\n\n".join(
        f"[Clause from {d.metadata.get('source','unknown')} p.{d.metadata.get('page','?')}]\n{d.page_content}"
        for d in docs
    )

# ── LLM ──────────────────────────────────────────────────────────────────────
llm = ChatAnthropic(model="claude-sonnet-4-6", max_tokens=1024)
parser = JsonOutputParser(pydantic_object=WarrantyDecision)

# ── Chain (LCEL) ──────────────────────────────────────────────────────────────
def build_claim_query(claim: dict) -> str:
    return f"{claim['brand']} {claim['product']} {claim['issue']} warranty"

warranty_rag_chain = (
    {
        "context": lambda x: format_docs(retriever.invoke(build_claim_query(x))),
        "product": lambda x: x["product"],
        "brand": lambda x: x["brand"],
        "purchase_date": lambda x: x["purchase_date"],
        "claim_date": lambda x: x["claim_date"],
        "issue": lambda x: x["issue"],
        "region": lambda x: x["region"],
    }
    | PROMPT
    | llm
    | parser
)

# ── Test ──────────────────────────────────────────────────────────────────────
if __name__ == "__main__":
    import json
    result = warranty_rag_chain.invoke({
        "product": "1.5 Ton Split AC AR18BYNZABE",
        "brand": "Samsung",
        "purchase_date": "2024-10-15",
        "claim_date": "2026-05-30",
        "issue": "Compressor not cooling",
        "region": "Tamil Nadu",
    })
    print(json.dumps(result, indent=2))
```

---

## TUE 02 JUN — Sasmita M3: LangChain Data Ingestion (1.5h)

### Theory — LangChain document loaders

LangChain provides 100+ loaders. Key ones for WAMS:

| Loader | Use case | WAMS application |
|--------|----------|-----------------|
| `PyPDFLoader` | Multi-page PDF | Warranty booklets, AMC contracts |
| `TextLoader` | `.txt` files | Plain clause text (fallback) |
| `WebBaseLoader` | URL scraping | OEM warranty pages |
| `CSVLoader` | Structured data | Service provider rate cards |
| `UnstructuredFileLoader` | Mixed formats | Scanned bill images (with OCR) |

**Metadata enrichment** — always add metadata to documents:

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_core.documents import Document

loader = PyPDFLoader("data/samsung_warranty_india_2024.pdf")
pages = loader.load()

# Enrich metadata before splitting
for page in pages:
    page.metadata.update({
        "brand": "Samsung",
        "doc_type": "warranty",
        "effective_date": "2024-01-01",
        "market": "India",
    })
```

This metadata is stored alongside each chunk in ChromaDB and returned in
retrieval results — critical for clause citations in WAMS.

### WAMS application — multi-source ingestion plan

```
Document sources for WAMS warranty knowledge base:

Priority 1 (Week 2 lab):
  samsung_warranty_india_2024.pdf    → PyPDFLoader
  lg_warranty_india_2024.pdf         → PyPDFLoader
  wams_amc_terms.txt                 → TextLoader

Priority 2 (Week 3):
  voltas_warranty.pdf                → PyPDFLoader
  daikin_warranty.pdf                → PyPDFLoader
  service_provider_rates.csv         → CSVLoader

Priority 3 (Week 5+):
  bill images                        → UnstructuredFileLoader + OCR
  OEM warranty portal pages          → WebBaseLoader
```

---

## TUE 02 JUN — Self-Study: WAMS FastAPI Scaffold + Docker (1h)

### Build task — create `wams-rag-service` project structure

```bash
# Run in wams-ai-services repo
mkdir -p wams-rag-service/{app,data,scripts,tests}
cd wams-rag-service

# Project structure
wams-rag-service/
├── app/
│   ├── __init__.py
│   ├── main.py          ← FastAPI app + lifespan (loads vectorstore on startup)
│   ├── rag_chain.py     ← LCEL chain (from Monday's lab)
│   ├── models.py        ← Pydantic request/response models
│   └── config.py        ← Settings (API keys, ChromaDB path, model names)
├── data/
│   ├── chroma/          ← ChromaDB persisted store
│   └── *.pdf / *.txt    ← source documents
├── scripts/
│   └── ingest_warranty_docs.py
├── tests/
│   └── test_rag_chain.py
├── Dockerfile
├── pyproject.toml       ← uv managed
└── .env.example
```

**File:** `wams-rag-service/app/main.py`

```python
from fastapi import FastAPI, HTTPException
from contextlib import asynccontextmanager
from app.models import WarrantyQueryRequest, WarrantyQueryResponse
from app.rag_chain import warranty_rag_chain
import logging

logger = logging.getLogger("wams-rag")

@asynccontextmanager
async def lifespan(app: FastAPI):
    logger.info("wams-rag-service starting — loading ChromaDB vectorstore...")
    # vectorstore loaded at module import time in rag_chain.py
    logger.info("wams-rag-service ready")
    yield
    logger.info("wams-rag-service shutting down")

app = FastAPI(
    title="WAMS RAG Service",
    description="Warranty eligibility decisions via RAG + LLM",
    version="0.1.0",
    lifespan=lifespan,
)

@app.get("/health")
async def health():
    return {"status": "ok", "service": "wams-rag-service", "version": "0.1.0"}

@app.post("/query", response_model=WarrantyQueryResponse)
async def query_warranty(request: WarrantyQueryRequest):
    try:
        result = warranty_rag_chain.invoke(request.model_dump())
        return WarrantyQueryResponse(**result)
    except Exception as e:
        logger.error(f"RAG chain error: {e}")
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/debug/retrieve")
async def debug_retrieve(query: str, k: int = 4):
    """Show raw retrieval results — for debugging only, not exposed in prod."""
    from app.rag_chain import retriever, format_docs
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

---

## WED 03 JUN — Sasmita M3: Text Splitting Strategies (1.5h)

### Theory — Chunk size experiments for WAMS

Run this comparison to understand chunking trade-offs:

```python
# File: scripts/chunk_experiment.py
from langchain.text_splitter import (
    RecursiveCharacterTextSplitter,
    SentenceTransformersTokenTextSplitter,
)
from langchain_community.document_loaders import TextLoader

loader = TextLoader("data/wams_warranty_clauses.txt")
raw = loader.load()

configs = [
    ("200-char / 20-overlap", RecursiveCharacterTextSplitter(chunk_size=200, chunk_overlap=20)),
    ("500-char / 50-overlap", RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)),
    ("1000-char / 100-overlap", RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=100)),
]

for name, splitter in configs:
    chunks = splitter.split_documents(raw)
    avg_len = sum(len(c.page_content) for c in chunks) / len(chunks)
    print(f"{name}: {len(chunks)} chunks, avg {avg_len:.0f} chars")
    # Print first chunk to compare granularity
    print(f"  → {chunks[0].page_content[:150]}\n")
```

**Expected output and decision:**
```
200-char / 20-overlap:  94 chunks, avg 182 chars
  → 3.1 COMPRESSOR WARRANTY The compressor unit of Samsung room air
    conditioners is covered under warranty for a period of FIVE (5)...

500-char / 50-overlap:  42 chunks, avg 468 chars   ← WAMS default
  → 3.1 COMPRESSOR WARRANTY The compressor unit... [full clause context]

1000-char / 100-overlap: 22 chunks, avg 912 chars
  → 3.1 COMPRESSOR WARRANTY ... 3.2 MOTOR COVERAGE ...  [two clauses mixed]
```

> **Decision:** 500-char chunks keep each warranty clause intact. The
> `RecursiveCharacterTextSplitter` with `"\n\n"` as first separator
> naturally splits at clause boundaries in well-formatted PDFs.

---

## WED 03 JUN — Self-Study: Wire RAG Chain into FastAPI /query (1h)

### Build task — complete `models.py` and test the full endpoint

**File:** `wams-rag-service/app/models.py`

```python
from pydantic import BaseModel, Field
from typing import Literal

class WarrantyQueryRequest(BaseModel):
    product: str = Field(description="Product name/model e.g. 'AR18BYNZABE'")
    brand: str = Field(description="Brand name e.g. 'Samsung'")
    purchase_date: str = Field(description="Purchase date ISO format YYYY-MM-DD")
    claim_date: str = Field(description="Claim date ISO format YYYY-MM-DD")
    issue: str = Field(description="Issue description from customer")
    region: str = Field(description="State/region e.g. 'Tamil Nadu'")
    claim_id: str | None = Field(default=None, description="WAMS claim ID for audit trail")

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

### Verification curl commands

```bash
# Health check
curl http://localhost:8001/health

# Warranty query — compressor (should be APPROVE if within 5 years)
curl -X POST http://localhost:8001/query \
  -H "Content-Type: application/json" \
  -d '{
    "product": "1.5 Ton Split AC AR18BYNZABE",
    "brand": "Samsung",
    "purchase_date": "2024-10-15",
    "claim_date": "2026-05-30",
    "issue": "Compressor not cooling",
    "region": "Tamil Nadu",
    "claim_id": "CLM-2026-0042"
  }'

# Expected response:
# {
#   "eligible": true,
#   "reason": "Compressor covered under 5-year warranty. 19 months from purchase.",
#   "clause_ref": "3.1 Compressor Coverage",
#   "confidence": 0.92,
#   "suggested_action": "APPROVE"
# }

# Debug retrieval — see what chunks are being retrieved
curl "http://localhost:8001/debug/retrieve?query=Samsung+compressor+warranty&k=3"
```

---

## THU 04 JUN — Lab 1 (3h): wams-rag-service End-to-End

### Objective
By end of this lab, `POST http://localhost:8001/query` returns a correct,
citation-backed warranty decision for all 10 WAMS test cases below.

### Lab steps

```bash
# Step 1: Create Python environment (if not already done in Week 1)
cd ~/wams-ai-services
uv init wams-rag-service
cd wams-rag-service
uv add fastapi uvicorn langchain langchain-anthropic langchain-community \
       chromadb sentence-transformers pypdf pydantic python-dotenv

# Step 2: Ingest warranty documents
python scripts/ingest_warranty_docs.py
# Expected: "Stored 187 chunks in ChromaDB at ./data/chroma"

# Step 3: Start FastAPI service
uvicorn app.main:app --reload --port 8001

# Step 4: Run all 10 test queries (see below)
# Step 5: Docker build + test in container
docker build -t wams-rag-service:latest .
docker run -p 8001:8001 \
  -e ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY \
  -v $(pwd)/data:/app/data \
  wams-rag-service:latest
```

### 10 WAMS Test Queries — Week 2 Lab Verification

Run all 10 using the test script below. All should return sensible decisions
with `confidence > 0.7` (low confidence = retrieval not working, fix ChromaDB).

```python
# File: tests/test_10_queries.py
import httpx
import json

BASE_URL = "http://localhost:8001"

TEST_CASES = [
    {
        "id": "T01",
        "desc": "Samsung AC compressor — within 5yr warranty",
        "data": {"product":"1.5T Split AC AR18BYNZABE","brand":"Samsung",
                 "purchase_date":"2024-10-15","claim_date":"2026-05-30",
                 "issue":"Compressor not cooling","region":"Tamil Nadu"},
        "expect_eligible": True,
    },
    {
        "id": "T02",
        "desc": "LG washing machine motor — within 2yr warranty",
        "data": {"product":"8kg FL FHM1408BDL","brand":"LG",
                 "purchase_date":"2025-04-01","claim_date":"2026-05-30",
                 "issue":"Drum bearing noise","region":"Karnataka"},
        "expect_eligible": True,
    },
    {
        "id": "T03",
        "desc": "Voltas AC gas leak — past 1yr consumables exclusion",
        "data": {"product":"1.5T Window 185DZA","brand":"Voltas",
                 "purchase_date":"2023-06-01","claim_date":"2026-05-30",
                 "issue":"Gas leakage","region":"Maharashtra"},
        "expect_eligible": False,
    },
    {
        "id": "T04",
        "desc": "Samsung parts claim — expired (> 1yr)",
        "data": {"product":"Split AC AR12BYNZABE","brand":"Samsung",
                 "purchase_date":"2024-01-01","claim_date":"2026-05-30",
                 "issue":"Remote control not working","region":"Delhi"},
        "expect_eligible": False,
    },
    {
        "id": "T05",
        "desc": "LG WM motor — expired (> 2yr)",
        "data": {"product":"7kg Top Load T70SPSF2Z","brand":"LG",
                 "purchase_date":"2023-05-01","claim_date":"2026-05-30",
                 "issue":"Motor overheating","region":"Kerala"},
        "expect_eligible": False,
    },
    {
        "id": "T06",
        "desc": "Samsung AC compressor — physical damage (void clause)",
        "data": {"product":"2T Cassette AC AM024BNYDEH","brand":"Samsung",
                 "purchase_date":"2025-01-01","claim_date":"2026-05-30",
                 "issue":"Compressor damaged due to power surge",
                 "region":"Tamil Nadu"},
        "expect_eligible": False,
    },
    {
        "id": "T07",
        "desc": "AMC coverage — claim under active AMC",
        "data": {"product":"1.5T Split AC AR18BYNZABE","brand":"Samsung",
                 "purchase_date":"2023-10-01","claim_date":"2026-05-30",
                 "issue":"Compressor failure — AMC active","region":"Andhra Pradesh"},
        "expect_eligible": True,
    },
    {
        "id": "T08",
        "desc": "Voltas AC compressor — within 5yr warranty",
        "data": {"product":"1.5T Inverter 185VCZS","brand":"Voltas",
                 "purchase_date":"2024-03-15","claim_date":"2026-05-30",
                 "issue":"Compressor vibration excessive","region":"Gujarat"},
        "expect_eligible": True,
    },
    {
        "id": "T09",
        "desc": "Out-of-warranty — no coverage at all",
        "data": {"product":"Old AC 1.5T","brand":"Samsung",
                 "purchase_date":"2019-01-01","claim_date":"2026-05-30",
                 "issue":"Complete failure","region":"Rajasthan"},
        "expect_eligible": False,
    },
    {
        "id": "T10",
        "desc": "Low confidence — ambiguous claim description",
        "data": {"product":"Some AC","brand":"Samsung",
                 "purchase_date":"2025-06-01","claim_date":"2026-05-30",
                 "issue":"Not working properly","region":"Uttar Pradesh"},
        "expect_eligible": None,   # unclear — check confidence < 0.65 → ESCALATE
    },
]

def run_tests():
    passed = 0
    for tc in TEST_CASES:
        r = httpx.post(f"{BASE_URL}/query", json=tc["data"], timeout=30)
        result = r.json()
        eligible_ok = (tc["expect_eligible"] is None or
                       result["eligible"] == tc["expect_eligible"])
        status = "✅" if eligible_ok else "❌"
        print(f"{status} {tc['id']} — {tc['desc']}")
        print(f"   eligible={result['eligible']} | action={result['suggested_action']} | confidence={result['confidence']:.2f}")
        print(f"   clause_ref: {result['clause_ref']}")
        if eligible_ok:
            passed += 1

    print(f"\n{passed}/{len(TEST_CASES)} tests passed")

if __name__ == "__main__":
    run_tests()
```

---

## FRI 05 JUN — Lab 2 (3h): Neo4j 50 Nodes + Multi-hop Queries

### Objective
Expand the Week 1 Neo4j graph from 20 → 50 nodes. Run 5 multi-hop Cypher
queries that cannot be answered by a simple SQL join.

### Cypher — add 30 more nodes

```cypher
// ── Add 20 warranty clause nodes ────────────────────────────────────────────
UNWIND [
  {ref:"WC-001", clause:"3.1 Compressor Coverage", brand:"Samsung", period_years:5, category:"COMPRESSOR"},
  {ref:"WC-002", clause:"3.2 Motor Coverage", brand:"Samsung", period_years:2, category:"MOTOR"},
  {ref:"WC-003", clause:"3.3 Parts Coverage", brand:"Samsung", period_years:1, category:"PARTS"},
  {ref:"WC-004", clause:"4.1 Void Conditions", brand:"Samsung", period_years:0, category:"EXCLUSION"},
  {ref:"WC-005", clause:"3.1 Compressor Coverage", brand:"LG", period_years:5, category:"COMPRESSOR"},
  {ref:"WC-006", clause:"3.2 Motor Coverage", brand:"LG", period_years:3, category:"MOTOR"},
  {ref:"WC-007", clause:"3.3 Parts Coverage", brand:"LG", period_years:1, category:"PARTS"},
  {ref:"WC-008", clause:"3.1 Compressor Coverage", brand:"Voltas", period_years:5, category:"COMPRESSOR"},
  {ref:"WC-009", clause:"3.2 Parts Coverage", brand:"Voltas", period_years:1, category:"PARTS"},
  {ref:"WC-010", clause:"5.1 AMC Comprehensive", brand:"WAMS", period_years:1, category:"AMC"},
  {ref:"WC-011", clause:"5.2 AMC Basic", brand:"WAMS", period_years:1, category:"AMC"},
  {ref:"WC-012", clause:"2.1 Water Damage Exclusion", brand:"Samsung", period_years:0, category:"EXCLUSION"},
  {ref:"WC-013", clause:"2.2 Physical Damage Exclusion", brand:"ALL", period_years:0, category:"EXCLUSION"},
  {ref:"WC-014", clause:"2.3 Power Surge Exclusion", brand:"ALL", period_years:0, category:"EXCLUSION"},
  {ref:"WC-015", clause:"6.1 Gas Refill — Consumable", brand:"ALL", period_years:1, category:"CONSUMABLE"},
  {ref:"WC-016", clause:"6.2 Filters — Consumable", brand:"ALL", period_years:0, category:"CONSUMABLE"},
  {ref:"WC-017", clause:"3.1 Compressor Coverage", brand:"Daikin", period_years:5, category:"COMPRESSOR"},
  {ref:"WC-018", clause:"3.2 PCB Coverage", brand:"Daikin", period_years:2, category:"PARTS"},
  {ref:"WC-019", clause:"4.1 Fraud Penalty", brand:"WAMS", period_years:0, category:"FRAUD"},
  {ref:"WC-020", clause:"7.1 Dispute Resolution", brand:"WAMS", period_years:0, category:"LEGAL"}
] AS wc
MERGE (w:WarrantyClause {ref: wc.ref})
SET w += wc;

// ── Add 10 service provider nodes ────────────────────────────────────────────
UNWIND [
  {id:"SP-001", name:"CoolTech Services", region:"Tamil Nadu", skill:"AC_REPAIR", rating:4.7},
  {id:"SP-002", name:"AppliancePro Chennai", region:"Tamil Nadu", skill:"WASHING_MACHINE", rating:4.5},
  {id:"SP-003", name:"BangaloreAC Experts", region:"Karnataka", skill:"AC_REPAIR", rating:4.8},
  {id:"SP-004", name:"MumbaiAppliance Hub", region:"Maharashtra", skill:"MULTI_BRAND", rating:4.3},
  {id:"SP-005", name:"DelhiCool Service", region:"Delhi", skill:"AC_REPAIR", rating:4.6},
  {id:"SP-006", name:"Kerala Appliance Care", region:"Kerala", skill:"WASHING_MACHINE", rating:4.4},
  {id:"SP-007", name:"Gujarat TechFix", region:"Gujarat", skill:"AC_REPAIR", rating:4.5},
  {id:"SP-008", name:"Hyderabad AC World", region:"Telangana", skill:"MULTI_BRAND", rating:4.7},
  {id:"SP-009", name:"Pune Appliance Clinic", region:"Maharashtra", skill:"WASHING_MACHINE", rating:4.2},
  {id:"SP-010", name:"Samsung Authorised Chennai", region:"Tamil Nadu", skill:"SAMSUNG_ONLY", rating:4.9}
] AS sp
MERGE (s:ServiceProvider {id: sp.id})
SET s += sp;

// ── Relationships: Device COVERED_BY WarrantyClause ──────────────────────────
MATCH (d:Device {brand:"Samsung"})
MATCH (w:WarrantyClause {brand:"Samsung", category:"COMPRESSOR"})
MERGE (d)-[:COVERED_BY]->(w);

MATCH (d:Device {brand:"LG"})
MATCH (w:WarrantyClause {brand:"LG", category:"COMPRESSOR"})
MERGE (d)-[:COVERED_BY]->(w);

// ── Relationships: ServiceProvider CERTIFIED_FOR brand ───────────────────────
MATCH (sp:ServiceProvider {id:"SP-010"}), (d:Device {brand:"Samsung"})
MERGE (sp)-[:CERTIFIED_FOR]->(d);
```

### Multi-hop Cypher queries — verify all 5

```cypher
// Q1: Which service providers can handle Samsung AC claims in Tamil Nadu?
MATCH (c:Claim)-[:FOR_DEVICE]->(d:Device {brand:"Samsung"})
      -[:LOCATED_IN]->(:Region {name:"Tamil Nadu"})
      <-[:OPERATES_IN]-(sp:ServiceProvider {skill:"AC_REPAIR"})
RETURN sp.name, sp.rating
ORDER BY sp.rating DESC;

// Q2: What warranty clauses cover a customer's devices?
MATCH (cu:Customer {id:"C-001"})-[:OWNS]->(d:Device)-[:COVERED_BY]->(w:WarrantyClause)
RETURN cu.name, d.model, w.clause, w.period_years;

// Q3: Find all claims that may hit EXCLUSION clauses (fraud/damage)
MATCH (cl:Claim)-[:FOR_DEVICE]->(d:Device)-[:COVERED_BY]->(w:WarrantyClause {category:"EXCLUSION"})
WHERE cl.status IN ["PENDING", "FRAUD_REVIEW"]
RETURN cl.claimNumber, d.brand, d.model, w.clause;

// Q4: Highest-rated provider for a brand + region combination
MATCH (d:Device {brand:"Samsung"})<-[:CERTIFIED_FOR]-(sp:ServiceProvider)
      -[:OPERATES_IN]->(r:Region {name:"Tamil Nadu"})
RETURN sp.name, sp.rating
ORDER BY sp.rating DESC
LIMIT 1;

// Q5: Path from customer to applicable warranty clause (3 hops)
MATCH path = (cu:Customer {id:"C-001"})-[:OWNS]->(d:Device)
             -[:COVERED_BY]->(w:WarrantyClause)
RETURN path;
```

---

## Week 2 Checklist — Complete Before Saturday 30 May

> (Start of Week 3 — 07 Jun 2026)

### Theory (Sasmita M2 + M3)
- [ ] M2: perception/cognition/action/security — can map each to WAMS component
- [ ] M2: reflection gate — know the confidence threshold design (≥0.85 / 0.65–0.84 / <0.65)
- [ ] M2: ReAct trace — can draw a 4-step trace for WAMS fraud detection
- [ ] M2: tool use — know how to define a tool schema for Claude API
- [ ] M3: document loaders — know when to use PyPDFLoader vs TextLoader
- [ ] M3: chunk size decision — 500-char for WAMS warranty docs (why)
- [ ] M3: LCEL pipe syntax — can write a 4-stage chain from memory

### Self-study (Ed Donner Core Wk5)
- [ ] RAG ingestion pipeline — all 4 stages implemented and working
- [ ] ChromaDB — warranty clauses embedded and queryable
- [ ] LCEL chain — retriever | prompt | llm | parser running
- [ ] `test_retrieval.py` — all 10 queries return relevant chunks

### WAMS build
- [ ] `wams-rag-service` directory structure created
- [ ] `app/main.py` — FastAPI running on :8001
- [ ] `app/rag_chain.py` — LCEL chain integrated
- [ ] `app/models.py` — request/response Pydantic models
- [ ] `scripts/ingest_warranty_docs.py` — ran successfully, ChromaDB populated
- [ ] `POST /query` — returns JSON with eligible/reason/clause_ref/confidence
- [ ] `GET /health` — returns `{"status": "ok"}`
- [ ] All 10 test cases passing (>= 8/10 acceptable for Week 2)
- [ ] Docker image builds and runs
- [ ] Neo4j: 50 nodes in graph, all 5 multi-hop queries returning data
