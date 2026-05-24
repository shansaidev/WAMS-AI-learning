# WAMS Week 4 — Implementation Specification
## 15–21 Jun 2026 · Agentic RAG Upgrade + Neo4j 100-Node Knowledge Graph

> **Purpose:** Engineering blueprint for Week 4.
> Upgrade `wams-rag-service` with agentic RAG (query rewriting + reranking + evaluation).
> Expand Neo4j to 100 nodes with full ontology, constraints, and provenance audit trail.

---

## Document Conventions

```
✅ DONE         — implemented and verified
🔨 IN PROGRESS  — started, not yet verified
🔴 NOT STARTED  — not touched yet
⚠️  BLOCKED      — waiting on dependency
```

---

## Week 4 Deliverables — High Level

| # | Deliverable | Type | Target Day | Status |
|---|-------------|------|------------|--------|
| D1 | `rag/query_rewriter.py` — 3-variant query expansion | Python | Mon 15 Jun | 🔴 |
| D2 | `rag/reranker.py` — CrossEncoder `ms-marco-MiniLM-L-6-v2` | Python | Tue 16 Jun | 🔴 |
| D3 | `WarrantyQueryResponse` — mandatory `clause_ref` (min 3 chars) + `source_snippet` | Python | Tue 16 Jun | 🔴 |
| D4 | `rag/chain_agentic.py` — multi-query → deduplicate → rerank → generate | Python | Tue–Wed | 🔴 |
| D5 | `eval/eval_set.py` — 20 ground-truth WAMS queries | Python | Wed 17 Jun | 🔴 |
| D6 | `eval/run_eval.py` — runner that measures recall@3 + citation coverage | Python | Wed 17 Jun | 🔴 |
| D7 | Neo4j: 100 nodes (20 customers, 20 devices, 30 clauses, 15 providers, 5 regions, 10 warranties) | Graph DB | Thu–Fri | 🔴 |
| D8 | Neo4j: 4 UNIQUE constraints + verified via `SHOW CONSTRAINTS` | Graph DB | Thu 18 Jun | 🔴 |
| D9 | Neo4j: `DECIDED_BY` provenance edges from Claim to WarrantyClause | Graph DB | Fri 19 Jun | 🔴 |
| D10 | Eval run: ≥ 16/20 eligible correct + 20/20 clause_ref present | Test | Sat 20 Jun | 🔴 |
| D11 | Neo4j: all 10 verification Cypher queries returning correct data | Graph DB | Sun 21 Jun | 🔴 |

---

## C4 Level 2 — Container Diagram (Week 4)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           C4 Level 2: Containers                             │
└──────────────────────────────────────────────────────────────────────────────┘

  Java Layer
   └── ClaimsService :8081 ──POST /process-claim──→ wams-agent-service :8002

  Python AI Layer
   ├── wams-rag-service   :8001  [UPGRADED: agentic RAG with rewriter + reranker]
   └── wams-agent-service :8002  [calling upgraded RAG for eligibility node]

  Data Layer
   ├── PostgreSQL         :5432  [claim audit log, Java business data]
   ├── ChromaDB           :local [warranty clause embeddings]
   └── Neo4j Aura         :cloud [100 nodes, 4 constraints, provenance edges]
```

---

## C4 Level 3 — Component Diagram: wams-rag-service (Upgraded)

```
┌────────────────────────────────────────────────────────────────────────────┐
│  wams-rag-service  (Agentic RAG — Week 4)                                   │
│                                                                              │
│  API Layer (main.py)                                                         │
│   POST /query           → agentic RAG pipeline                               │
│   POST /debug/retrieve  → raw chunk inspection                               │
│   GET  /health                                                               │
│                                                                              │
│  Agentic RAG Pipeline (rag/chain_agentic.py)                                 │
│   1. query_rewriter  → 3 variants via Claude Haiku                           │
│   2. multi_retrieve  → similarity_search(k=6) × 4 queries = 24 candidates   │
│   3. deduplicate     → unique by content[:100] → ~15 unique docs             │
│   4. reranker        → CrossEncoder → top 4                                  │
│   5. llm_generate    → Claude Sonnet → WarrantyQueryResponse                 │
│   6. audit_logger    → log query, rewrites, retrieval_method, confidence     │
│                                                                              │
│  Supporting Modules                                                          │
│   rag/query_rewriter.py  → LCEL chain: prompt | haiku | StrOutputParser      │
│   rag/reranker.py        → CrossEncoder ms-marco-MiniLM-L-6-v2              │
│   rag/loader.py          → PyPDFLoader + RecursiveCharacterTextSplitter      │
│   rag/embedder.py        → HuggingFace all-MiniLM-L6-v2 + ChromaDB          │
│   eval/run_eval.py       → 20 ground-truth queries → metrics CSV            │
│   models/schemas.py      → WarrantyQueryResponse (clause_ref mandatory)      │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## C4 Level 4 — Code: Complete File Listing

### `models/schemas.py` (updated Week 4)

```python
from pydantic import BaseModel, Field
from typing import Optional

class WarrantyQueryRequest(BaseModel):
    query: str = Field(description="Customer's warranty question")
    product_category: Optional[str] = None
    region: Optional[str] = None
    use_agentic: bool = Field(default=True, description="Use agentic RAG (rewrite + rerank)")

class WarrantyQueryResponse(BaseModel):
    answer: str
    eligible: Optional[bool] = None
    clause_ref: str = Field(
        description="REQUIRED warranty clause. e.g. 'Clause 2.1a'",
        min_length=3,
    )
    warranty_doc_page: Optional[int] = None
    confidence: float = Field(ge=0.0, le=1.0)
    source_snippet: str = Field(
        description="REQUIRED exact quote from warranty text",
        min_length=10,
    )
    retrieval_method: str = Field(default="similarity")
    query_rewrites_used: list[str] = Field(default_factory=list)
```

### `rag/query_rewriter.py`

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
import json, logging

logger = logging.getLogger(__name__)

_REWRITE_PROMPT = ChatPromptTemplate.from_template("""
You are a warranty query expert for Indian home appliances.
Expand this customer query into 3 alternative search queries that will
find relevant warranty clauses. Use different phrasings and include
regional Indian language transliterations where applicable.

Original query: {query}

Respond with ONLY a JSON array of exactly 3 strings. No explanation.
Example: ["Samsung AC compressor warranty Tamil Nadu coverage",
          "compressor warranty period AC India 5 years",
          "AC compressor karuvaadu Samsung warranty"]
""")

_llm = ChatAnthropic(model="claude-haiku-4-5-20251001", max_tokens=300)
_chain = _REWRITE_PROMPT | _llm | StrOutputParser()

async def rewrite_query(query: str) -> list[str]:
    """Expand one query into up to 4 variants (original + 3 rewrites)."""
    try:
        raw = await _chain.ainvoke({"query": query})
        rewrites = json.loads(raw)
        return [query] + [str(r) for r in rewrites[:3]]
    except Exception as e:
        logger.warning(f"Query rewrite failed ({e}), using original only")
        return [query]
```

### `rag/reranker.py`

```python
from sentence_transformers import CrossEncoder
from langchain.schema import Document
import logging

logger = logging.getLogger(__name__)

# Downloads on first use (~65MB); cached in ~/.cache/huggingface
_RERANK_MODEL = "cross-encoder/ms-marco-MiniLM-L-6-v2"
_model: CrossEncoder | None = None

def _get_model() -> CrossEncoder:
    global _model
    if _model is None:
        logger.info(f"Loading reranker model {_RERANK_MODEL}...")
        _model = CrossEncoder(_RERANK_MODEL)
    return _model

def rerank_docs(query: str, docs: list[Document], top_n: int = 4) -> list[Document]:
    """Score (query, doc) pairs with CrossEncoder → return top_n by score."""
    if not docs:
        return []
    model = _get_model()
    pairs = [(query, doc.page_content) for doc in docs]
    scores = model.predict(pairs)
    scored = sorted(zip(scores, docs), key=lambda x: x[0], reverse=True)
    return [doc for _, doc in scored[:top_n]]
```

### `rag/chain_agentic.py`

```python
from rag.query_rewriter import rewrite_query
from rag.reranker import rerank_docs
from langchain_anthropic import ChatAnthropic
from langchain_community.vectorstores import Chroma
from models.schemas import WarrantyQueryResponse
import json, logging

logger = logging.getLogger(__name__)

_GENERATE_PROMPT = """You are a WAMS warranty expert for Indian home appliances.
Use ONLY the warranty clauses provided below to answer the question.

STRICT RULES:
1. clause_ref MUST be a real clause number from the text (e.g., "Clause 2.1a")
2. source_snippet MUST be a verbatim quote from the warranty text
3. eligible: true if claim is clearly covered, false if clearly excluded, null if unclear
4. Do NOT invent clauses or quote text that is not in the provided context

WARRANTY CLAUSES:
{context}

CUSTOMER QUESTION: {question}

Respond in exactly this JSON format (no text outside the JSON):
{{
  "answer": "clear explanation in 1-2 sentences",
  "eligible": true or false or null,
  "clause_ref": "exact clause identifier e.g. Clause 2.1a",
  "warranty_doc_page": page number or null,
  "confidence": 0.0 to 1.0,
  "source_snippet": "exact verbatim quote from warranty text above"
}}"""

async def agentic_rag_query(query: str, vectorstore: Chroma) -> dict:
    """Full agentic RAG pipeline: rewrite → multi-retrieve → rerank → generate."""

    # Step 1: Expand query
    queries = await rewrite_query(query)
    logger.debug(f"Query variants: {queries}")

    # Step 2: Retrieve for each variant (k=6 per variant)
    all_docs = []
    for q in queries:
        docs = vectorstore.similarity_search(q, k=6)
        all_docs.extend(docs)

    # Step 3: Deduplicate by content prefix
    seen, unique = set(), []
    for doc in all_docs:
        key = doc.page_content[:80]
        if key not in seen:
            seen.add(key)
            unique.append(doc)

    # Step 4: Rerank → top 4
    top_docs = rerank_docs(query, unique, top_n=4)

    # Step 5: Format context
    context = "\n\n".join(
        f"[{d.metadata.get('source_file','?')} p.{d.metadata.get('page','?')}]\n{d.page_content}"
        for d in top_docs
    )

    # Step 6: Generate
    llm = ChatAnthropic(model="claude-sonnet-4-20250514", max_tokens=1024)
    response = await llm.ainvoke(
        _GENERATE_PROMPT.format(context=context, question=query)
    )
    result = json.loads(response.content)
    result["retrieval_method"] = "multi-query-reranked"
    result["query_rewrites_used"] = queries[1:]
    return result
```

### `main.py` — updated to support agentic RAG

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, HTTPException
from models.schemas import WarrantyQueryRequest, WarrantyQueryResponse
from rag.loader import load_warranty_docs, SAMPLE_WARRANTY_TEXT
from rag.embedder import create_vector_store, load_vector_store
from rag.chain_agentic import agentic_rag_query
from rag.chain import build_rag_chain           # legacy simple chain
from langchain.schema import Document
from pathlib import Path
import json, logging

logger = logging.getLogger(__name__)

@asynccontextmanager
async def lifespan(app: FastAPI):
    chroma_dir = "data/chroma_db"
    if Path(chroma_dir).exists():
        app.state.vectorstore = load_vector_store(chroma_dir)
    else:
        chunks = [Document(page_content=SAMPLE_WARRANTY_TEXT,
                           metadata={"source_file": "sample.txt", "page": 1})]
        app.state.vectorstore = create_vector_store(chunks, chroma_dir)
    # Build legacy chain for fallback
    app.state.simple_chain, app.state.retriever = build_rag_chain(app.state.vectorstore)
    logger.info("wams-rag-service ready (agentic mode)")
    yield

app = FastAPI(title="wams-rag-service", version="2.0.0", lifespan=lifespan)

@app.get("/health")
def health(): return {"status": "ok", "service": "wams-rag-service", "version": "2.0.0"}

@app.post("/query", response_model=WarrantyQueryResponse)
async def query_warranty(request: WarrantyQueryRequest):
    try:
        if request.use_agentic:
            result = await agentic_rag_query(request.query, app.state.vectorstore)
        else:
            raw = app.state.simple_chain.invoke(request.query)
            result = json.loads(raw)
        return WarrantyQueryResponse(**result)
    except Exception as e:
        logger.exception(f"Query failed: {e}")
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/debug/retrieve")
async def debug_retrieve(request: WarrantyQueryRequest):
    docs = app.state.retriever.invoke(request.query)
    return [{"content": d.page_content, "metadata": d.metadata} for d in docs]
```

---

## Neo4j Schema — Week 4 Full Ontology

### Constraints

```cypher
CREATE CONSTRAINT IF NOT EXISTS FOR (c:Customer)       REQUIRE c.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (d:Device)         REQUIRE d.serial_number IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (sp:ServiceProvider) REQUIRE sp.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (wc:WarrantyClause) REQUIRE wc.id IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (cl:Claim)         REQUIRE cl.id IS UNIQUE;
```

### Provenance Relationships

```cypher
// After claim is processed by wams-agent-service:
// Link claim → warranty clause that decided it
MERGE (claim:Claim {id: $claim_id})
SET claim.status = $decision,
    claim.fraud_score = $fraud_score,
    claim.filed_date = date()

WITH claim
MATCH (clause:WarrantyClause {id: $clause_id})
MERGE (claim)-[r:DECIDED_BY]->(clause)
SET r.decision = $decision,
    r.agent_version = $agent_version,
    r.decided_at = datetime()
```

### Key Cypher Queries

```cypher
// 1. Multi-hop provider search (WAMS primary use case)
MATCH (c:Customer {id: $customer_id})-[:OWNS]->(d:Device)
MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name: c.region})
WHERE d.category IN sp.skills AND c.language IN sp.languages
RETURN sp.name, sp.rating, sp.certified_brands
ORDER BY sp.rating DESC LIMIT 3

// 2. Claim provenance trace
MATCH path = (cl:Claim {id: $claim_id})-[:DECIDED_BY]->(wc:WarrantyClause)
             -[:APPLICABLE_IN]->(r:Region)
RETURN cl.status, wc.clause_ref, wc.text, r.name, relationships(path)

// 3. Graph coverage statistics
MATCH (n) RETURN labels(n) as type, count(n) as count ORDER BY count DESC

// 4. Find uncovered devices (data quality)
MATCH (d:Device) WHERE NOT (d)-[:COVERED_BY]->(:Warranty)
RETURN d.serial_number, d.model, d.brand
```

---

## Docker Compose (Week 4 — no new services, RAG service upgraded)

```yaml
# Add sentence-transformers to wams-rag-service dependencies
# pyproject.toml additions:
# sentence-transformers = "^2.7.0"
# torch = "^2.3.0"   (required by sentence-transformers)
# Note: Docker image will be larger (~800MB) due to ML models

# docker-compose.yml — wams-rag-service update
  wams-rag-service:
    build:
      context: ./wams-rag-service
      dockerfile: Dockerfile
    ports: ["8001:8001"]
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      USE_AGENTIC_RAG: "true"
    volumes:
      - ./wams-rag-service/data:/app/data
      - huggingface_cache:/root/.cache/huggingface   # cache downloaded models
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8001/health"]
      interval: 30s

volumes:
  postgres_data:
  huggingface_cache:   # persist downloaded ML models
```

---

## Evaluation Results Template

Save as `eval/results/week4_eval_YYYY-MM-DD.csv`:

```
query,expected_eligible,actual_eligible,eligible_correct,expected_clause,actual_clause,clause_found,confidence
"Is Samsung AC compressor covered after 19 months?",true,,,,,,
"Is gas leakage covered after 14 months?",false,,,,,,
...
```

**Passing threshold:**
- Answer accuracy (eligible correct): ≥ 16/20 (80%)
- Citation coverage (clause_ref present): 20/20 (100%)
- Average confidence: ≥ 0.75

---

## Verification Commands

```bash
# 1. Health check
curl http://localhost:8001/health
# Expected: {"status":"ok","service":"wams-rag-service","version":"2.0.0"}

# 2. Agentic RAG query
curl -X POST http://localhost:8001/query \
  -H "Content-Type: application/json" \
  -d '{"query":"Is Samsung AC compressor covered after 19 months?","use_agentic":true}'
# Expected: clause_ref contains "2.1", eligible=true, source_snippet non-empty

# 3. Multilingual query test
curl -X POST http://localhost:8001/query \
  -H "Content-Type: application/json" \
  -d '{"query":"meri AC warranty mein hai compressor ke liye?","use_agentic":true}'
# Expected: query_rewrites_used has 3 entries

# 4. Run full eval
cd wams-rag-service && python eval/run_eval.py
# Expected: ≥80% accuracy, 100% citation coverage

# 5. Neo4j: count all nodes
# In Neo4j Browser: MATCH (n) RETURN labels(n) as type, count(n) as count ORDER BY count DESC
# Expected: total ≥ 100 nodes

# 6. Neo4j: verify constraints
# SHOW CONSTRAINTS;
# Expected: 5 constraints visible

# 7. Neo4j: multi-hop query
# MATCH (c:Customer {id:'C001'})-[:OWNS]->(d:Device)
# MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name:c.region})
# WHERE d.category IN sp.skills AND c.language IN sp.languages
# RETURN sp.name, sp.rating LIMIT 3
# Expected: 1-3 rows with provider names and ratings
```

---

## Week 4 Status Checklist

| Item | Status |
|------|--------|
| D1: query_rewriter.py | 🔴 NOT STARTED |
| D2: reranker.py (CrossEncoder) | 🔴 NOT STARTED |
| D3: WarrantyQueryResponse (mandatory clause_ref) | 🔴 NOT STARTED |
| D4: chain_agentic.py (full pipeline) | 🔴 NOT STARTED |
| D5: eval_set.py (20 ground-truth queries) | 🔴 NOT STARTED |
| D6: run_eval.py (metrics runner) | 🔴 NOT STARTED |
| D7: Neo4j 100 nodes seeded | 🔴 NOT STARTED |
| D8: 4 Neo4j UNIQUE constraints | 🔴 NOT STARTED |
| D9: DECIDED_BY provenance edges | 🔴 NOT STARTED |
| D10: Eval run ≥80% accuracy + 100% citation | 🔴 NOT STARTED |
| D11: All 10 Cypher verification queries passing | 🔴 NOT STARTED |
