# WAMS AI — Week 4 Learning Plan
## 15–21 Jun 2026 · Agentic RAG + Knowledge Graphs (Neo4j) + WAMS Evaluation

---

## Schedule at a Glance

| Day | Sasmita (1.5h) | Self-Study / Build (1–3h) | Total |
|-----|----------------|---------------------------|-------|
| Mon 15 Jun | M5: Agentic RAG vs traditional RAG — adaptive retrieval strategies | Upgrade wams-rag-service: query rewriting for Tamil-English mix | 2.5h |
| Tue 16 Jun | M5: Query rewriting + reranking — improving retrieval recall | Evidence-first output: `clause_ref` + `warranty_doc_page` mandatory | 2.5h |
| Wed 17 Jun | M5: Evaluation signals — groundedness, citation coverage, recall | M6: Neo4j entity-relation modeling for WAMS ontology | 2.5h |
| Thu 18 Jun | M6: Ontology-driven design, provenance, audit trails in graphs | Neo4j: load WAMS product catalog + warranty clauses via py2neo | 2.5h |
| Fri 19 Jun | M6: Constraints + schema design, structured reasoning via relationships | Cypher: verify audit trail — claim decision → influencing graph nodes | 2.5h |
| **Sat 20 Jun** | — | **LAB: WAMS Agentic RAG eval — 20 ground-truth queries, target recall@3 ≥ 0.8** | **3h** |
| **Sun 21 Jun** | — | **LAB: Neo4j 100 nodes — constraints, audit trail, all 10 Cypher queries pass** | **3h** |
| **TOTAL** | | | **18.5h** |

---

## What You Are Building This Week

```
Week 3 output                  →    Week 4 deliverables
─────────────────────────────────────────────────────────────────────────
wams-agent-service working     →    wams-agent-service + upgraded RAG
Simple RAG (similarity only)   →    Agentic RAG (rewrite + rerank + eval)
Neo4j 50 nodes (Week 2)       →    Neo4j 100 nodes + constraints + audit
No evaluation metrics          →    Eval set: 20 queries, recall@3 measured
```

---

## MON 15 JUN — Sasmita M5: Agentic RAG vs Traditional RAG (1.5h)

### Theory — What Makes RAG "Agentic"

**Traditional RAG:**
```
User query → embed → similarity search → top-k chunks → LLM → answer
```
Fixed pipeline. No adaptation. One shot.

**Agentic RAG:**
```
User query → agent decides WHAT to retrieve, HOW MANY times, from WHERE
          → query rewriting if first retrieval is poor
          → reranking to improve precision
          → multi-step: first retrieve overview, then drill into clauses
          → self-evaluation: "is this answer grounded?" → retry if not
```

**WAMS Agentic RAG advantage:**

```
Traditional: "Is my AC under warranty?" → similarity search → answer
             Fails for: "Meri AC warranty mein hai?" (Hindi mix)
             Fails for: "compressor karuvaadu" (Tamil colloquial)

Agentic RAG: "Is my AC under warranty?" 
             → query_rewriter: expand to ["AC compressor warranty India",
                                          "Samsung AC coverage Tamil Nadu",
                                          "வாரண்டி காலம் AC"]
             → retrieve for EACH rewritten query
             → reranker: pick best 4 across all results
             → LLM: answer with mandatory clause_ref
             → self_eval: confidence < 0.7 → rewrite again
```

**Adaptive retrieval strategies:**

| Strategy | When to Use | WAMS Example |
|----------|------------|--------------|
| Query rewriting | User query is ambiguous / multilingual | Tamil/English mix |
| Hypothetical document embedding (HyDE) | Domain terms unfamiliar to embedding model | Legal warranty clauses |
| Step-back prompting | Complex question needs abstraction first | "Is this device eligible?" → first ask "What is the device type?" |
| Multi-hop retrieval | Answer requires chaining multiple facts | Product type → brand terms → regional coverage |

---

## MON 15 JUN — Self-Study: Query Rewriting for wams-rag-service (1h)

### Lab Practice — Query Rewriter Node

```python
# rag/query_rewriter.py
from langchain_anthropic import ChatAnthropic
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
import json

REWRITE_PROMPT = ChatPromptTemplate.from_template("""
You are a warranty query expert for Indian home appliances.
Rewrite the following customer query into 3 alternative search queries that will
retrieve relevant warranty clauses. Include regional language transliterations where helpful.

Original query: {query}

Respond with ONLY a JSON array of 3 strings. No explanation.
Example: ["query 1", "query 2", "query 3"]
""")

llm = ChatAnthropic(model="claude-haiku-4-5-20251001")  # cheap for rewriting

query_rewriter_chain = (
    REWRITE_PROMPT
    | llm
    | StrOutputParser()
)

async def rewrite_query(query: str) -> list[str]:
    """Expand one query into 3 variants for broader retrieval."""
    result = await query_rewriter_chain.ainvoke({"query": query})
    try:
        rewrites = json.loads(result)
        return [query] + rewrites[:3]   # original + 3 rewrites = 4 total
    except json.JSONDecodeError:
        return [query]   # fallback: just original

# Test
import asyncio
variants = asyncio.run(rewrite_query(
    "Is my Samsung AC compressor covered after 19 months in Tamil Nadu?"
))
print(variants)
# Expected: ["Is my Samsung AC compressor covered...",
#            "Samsung AC compressor warranty 19 months Tamil Nadu coverage",
#            "AC compressor warranty period India Samsung 5 year",
#            "AC compressor karuvaadu Samsung warranty TN"]
```

---

## TUE 16 JUN — Sasmita M5: Query Rewriting + Reranking (1.5h)

### Theory — CrossEncoder Reranking

**Why rerank?**

Embedding similarity (cosine distance) is approximate. The top-4 from ChromaDB are "probably relevant" but not guaranteed to be the BEST 4. A CrossEncoder re-reads each candidate with the full query and scores more accurately — but is too slow to run against the entire index (hence: retrieve many, rerank top).

```
Step 1 — retrieve (fast): embed query → ChromaDB → top 12 candidates
Step 2 — rerank (slow):   CrossEncoder scores each of 12 → pick top 4
Step 3 — generate:        LLM reads top 4 → structured answer
```

**WAMS reranker:**

```python
# rag/reranker.py
from sentence_transformers import CrossEncoder
from langchain.schema import Document

# Download once, use forever — 65MB model
_model = None

def get_reranker() -> CrossEncoder:
    global _model
    if _model is None:
        _model = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")
    return _model

def rerank_docs(query: str, docs: list[Document], top_n: int = 4) -> list[Document]:
    """Rerank retrieved docs using CrossEncoder. Returns top_n most relevant."""
    reranker = get_reranker()
    pairs = [(query, doc.page_content) for doc in docs]
    scores = reranker.predict(pairs)
    scored = sorted(zip(scores, docs), key=lambda x: x[0], reverse=True)
    return [doc for _, doc in scored[:top_n]]
```

### WAMS Application — Evidence-First Output Schema

```python
# The wams-rag-service MUST always return citation evidence.
# No clause_ref = invalid response.

class WarrantyQueryResponse(BaseModel):
    answer: str
    eligible: bool | None
    clause_ref: str = Field(
        description="REQUIRED: warranty clause number e.g. 'Clause 2.1a'",
        min_length=3,    # empty string not allowed
    )
    warranty_doc_page: int | None
    confidence: float = Field(ge=0.0, le=1.0)
    source_snippet: str = Field(
        description="REQUIRED: exact quoted text from warranty document",
        min_length=10,
    )
    # New in Week 4
    retrieval_method: str = Field(
        default="similarity",
        description="similarity | reranked | multi-query-reranked"
    )
    query_rewrites_used: list[str] = Field(default_factory=list)
```

---

## TUE 16 JUN — Self-Study: Evidence-First Output + Reranker Integration (1h)

### Lab Practice — Upgraded RAG Chain

```python
# rag/chain_agentic.py
from rag.query_rewriter import rewrite_query
from rag.reranker import rerank_docs
from langchain_anthropic import ChatAnthropic
from langchain_community.vectorstores import Chroma
import json

async def agentic_rag_query(query: str, vectorstore: Chroma) -> dict:
    """Full agentic RAG: rewrite → multi-retrieve → rerank → generate."""

    # Step 1: Query rewriting
    queries = await rewrite_query(query)

    # Step 2: Retrieve for each query variant
    all_docs = []
    for q in queries:
        docs = vectorstore.similarity_search(q, k=6)
        all_docs.extend(docs)

    # Deduplicate by content
    seen = set()
    unique_docs = []
    for doc in all_docs:
        key = doc.page_content[:100]
        if key not in seen:
            seen.add(key)
            unique_docs.append(doc)

    # Step 3: Rerank to top 4
    top_docs = rerank_docs(query, unique_docs, top_n=4)

    # Step 4: Generate with mandatory evidence
    context = "\n\n".join(
        f"[{doc.metadata.get('source_file','?')} p.{doc.metadata.get('page','?')}]\n{doc.page_content}"
        for doc in top_docs
    )
    llm = ChatAnthropic(model="claude-sonnet-4-20250514")
    prompt = f"""You are a WAMS warranty expert. Use ONLY the clauses below to answer.
MANDATORY: you MUST include clause_ref and source_snippet in your response.

WARRANTY CLAUSES:
{context}

QUESTION: {query}

Respond in this exact JSON:
{{
  "answer": "...",
  "eligible": true/false/null,
  "clause_ref": "Clause X.Y — mandatory, exact clause number",
  "warranty_doc_page": number or null,
  "confidence": 0.0-1.0,
  "source_snippet": "exact quoted sentence from warranty text — mandatory"
}}"""

    response = await llm.ainvoke(prompt)
    result = json.loads(response.content)
    result["retrieval_method"] = "multi-query-reranked"
    result["query_rewrites_used"] = queries[1:]   # exclude original
    return result
```

---

## WED 17 JUN — Sasmita M5: Evaluation Signals (1.5h)

### Theory — RAG Evaluation Metrics

| Metric | What It Measures | WAMS Target |
|--------|-----------------|-------------|
| **Recall@3** | Is the correct clause in the top-3 retrieved? | ≥ 0.80 |
| **Citation coverage** | Does every answer have a `clause_ref`? | 100% |
| **Groundedness** | Is the answer supported by retrieved text? | ≥ 0.85 |
| **Answer accuracy** | Does `eligible` match ground truth? | ≥ 0.85 |

**WAMS Evaluation Ground-Truth Set (20 queries):**

```python
EVAL_SET = [
    # (query, expected_eligible, expected_clause_contains)
    ("Is Samsung AC compressor covered after 19 months?",       True,  "2.1"),
    ("Is gas leakage covered after 14 months?",                 False, "3.3"),
    ("AC PCB failure after 8 months?",                          True,  "2.1"),
    ("AC PCB failure after 18 months?",                         False, "2.1"),
    ("Washing machine motor issue after 18 months?",            False, "2.2"),
    ("Washing machine motor issue after 6 months?",             True,  "2.2"),
    ("AC damaged by power surge, covered?",                     False, "3.2"),
    ("Can I claim if unauthorized technician repaired it?",     False, "3.4"),
    ("Is product covered in Tamil Nadu?",                       True,  "4.2"),
    ("Do I need original invoice for claim?",                   None,  "5.1"),
    ("Compressor warranty Samsung AC in Karnataka?",            True,  "2.1"),
    ("LG washing machine parts warranty period?",               None,  "2.2"),
    ("Gas refill cost after 2 years, is it covered?",           False, "3.3"),
    ("Samsung AC PCB covered in Maharashtra?",                  True,  "4.2"),
    ("Washing machine drum noise after 3 years?",               False, "2.2"),
    ("AC compressor still under warranty at 4 years?",          True,  "2.1"),
    ("Damage due to floods, is warranty valid?",                False, "3.1"),
    ("AC motor breakdown at 13 months?",                        True,  "2.1"),
    ("Can I claim warranty in any state in India?",             True,  "4.2"),
    ("What documents needed for warranty claim?",               None,  "5.1"),
]
```

### WAMS Application — Evaluation Runner

```python
# eval/run_eval.py
import asyncio, csv
from datetime import datetime
from rag.chain_agentic import agentic_rag_query

async def run_evaluation(vectorstore, output_csv="eval_results.csv"):
    results = []
    correct_eligible = 0
    has_clause_ref = 0
    total = len(EVAL_SET)

    for query, expected_eligible, expected_clause_substr in EVAL_SET:
        result = await agentic_rag_query(query, vectorstore)
        actual_eligible = result.get("eligible")
        actual_clause = result.get("clause_ref", "")

        eligible_correct = (expected_eligible is None or actual_eligible == expected_eligible)
        clause_found = expected_clause_substr in actual_clause
        has_citation = bool(actual_clause and len(actual_clause) > 2)

        if eligible_correct: correct_eligible += 1
        if has_citation:     has_clause_ref += 1

        results.append({
            "query": query,
            "expected_eligible": expected_eligible,
            "actual_eligible": actual_eligible,
            "eligible_correct": eligible_correct,
            "expected_clause": expected_clause_substr,
            "actual_clause": actual_clause,
            "clause_found": clause_found,
            "confidence": result.get("confidence"),
        })

    print(f"\n=== WAMS RAG EVALUATION RESULTS ===")
    print(f"Answer accuracy:   {correct_eligible}/{total} = {correct_eligible/total:.1%}")
    print(f"Citation coverage: {has_clause_ref}/{total} = {has_clause_ref/total:.1%}")
    print(f"Target: ≥ 80% for both metrics")
    print(f"{'✅ PASS' if correct_eligible/total >= 0.8 and has_clause_ref/total == 1.0 else '❌ NEEDS IMPROVEMENT'}")

    with open(output_csv, "w", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=results[0].keys())
        writer.writeheader()
        writer.writerows(results)
    print(f"Results saved to {output_csv}")
```

---

## WED 17 JUN — Self-Study: M6 Neo4j Entity-Relation Modeling (1h)

### Theory — WAMS Ontology Design

```
WAMS Knowledge Graph Ontology (Week 4 expansion)

Nodes (labels):
  Customer    {id, name, region, language, customer_since}
  Device      {serial_number, model, brand, category, purchase_date, amc_status}
  Warranty    {id, type, start_date, end_date, status, coverage_type}
  WarrantyClause {id, clause_ref, text, coverage_type, max_years}
  ServiceProvider {id, name, city, state, skills[], languages[], rating, certified_brands[]}
  Region      {name, state, pin_range_start, pin_range_end}
  Claim       {id, status, amount_inr, fraud_score, filed_date, decision}

Relationships:
  (Customer)-[:OWNS]->(Device)
  (Device)-[:COVERED_BY]->(Warranty)
  (Warranty)-[:GOVERNED_BY]->(WarrantyClause)
  (WarrantyClause)-[:APPLICABLE_IN]->(Region)
  (ServiceProvider)-[:SERVES]->(Region)
  (ServiceProvider)-[:HAS_SKILL]->(Device category)
  (Claim)-[:FILED_FOR]->(Device)
  (Claim)-[:DECIDED_BY]->(WarrantyClause)     ← provenance/audit trail
  (Customer)-[:FILED]->(Claim)
```

**Provenance pattern** — every claim decision links to the exact clause that decided it:
```cypher
// "Show me why claim CLM-001 was approved"
MATCH path = (claim:Claim {id: 'CLM-2026-000001'})
             -[:DECIDED_BY]->(clause:WarrantyClause)
             -[:APPLICABLE_IN]->(region:Region)
RETURN claim.status, clause.clause_ref, clause.text, region.name
```

---

## THU 18 JUN — Sasmita M6: Ontology Design + Provenance + Audit (1.5h)

### Theory — Graph Schema Patterns for AI Systems

**Why knowledge graphs for warranty management?**
```
SQL question: "Find AC service providers in Chennai who speak Tamil and fix Samsung ACs"
SQL answer:   3 JOINs across provider_skills, provider_regions, provider_languages tables

Graph question: same
Graph answer:   MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name:'Chennai'})
                WHERE 'Tamil' IN sp.languages AND 'AC' IN sp.skills AND 'Samsung' IN sp.certified_brands
                RETURN sp.name, sp.rating ORDER BY sp.rating DESC
```

Graph is natural for relationship-heavy questions. WAMS has:
- Multi-hop: which providers cover this customer's region + device type + language?
- Provenance: which clause justified this claim decision?
- Temporal: warranty started when? How many months remain?

**Audit trail node pattern:**

```cypher
// Record that claim was decided by clause (creates provenance edge)
MATCH (claim:Claim {id: $claim_id})
MATCH (clause:WarrantyClause {id: $clause_id})
MERGE (claim)-[r:DECIDED_BY {
    decision: $decision,
    decided_at: datetime(),
    agent_version: $agent_version,
    fraud_score: $fraud_score
}]->(clause)
```

---

## THU 18 JUN — Self-Study: Load WAMS Product Catalog to Neo4j (1h)

### Lab Practice — Bulk Load Script

```python
# neo4j_seed_v2.py — Week 4: 100-node WAMS graph
from neo4j import GraphDatabase
import os, json

URI  = os.getenv("NEO4J_URI")
AUTH = (os.getenv("NEO4J_USER"), os.getenv("NEO4J_PASSWORD"))
driver = GraphDatabase.driver(URI, auth=AUTH)

PRODUCTS = [
    # 20 products across brands and categories
    {"serial":"SA2024KA001","model":"Samsung AR18BYNZABE","brand":"Samsung",
     "category":"AC","purchase_date":"2024-10-15","customer_id":"C001"},
    {"serial":"SA2024MH002","model":"Samsung AR12BYNZABE","brand":"Samsung",
     "category":"AC","purchase_date":"2024-08-20","customer_id":"C002"},
    {"serial":"LG2025MH001","model":"LG FHM1408BDL","brand":"LG",
     "category":"WM","purchase_date":"2025-01-20","customer_id":"C003"},
    # ... 17 more products
]

PROVIDERS = [
    {"id":"SP001","name":"TechServ Chennai","city":"Chennai","state":"Tamil Nadu",
     "skills":["AC","WM"],"languages":["Tamil","English"],"rating":4.5,
     "certified_brands":["Samsung","LG","Daikin"]},
    {"id":"SP002","name":"CoolAir Bangalore","city":"Bangalore","state":"Karnataka",
     "skills":["AC"],"languages":["Kannada","English"],"rating":4.2,
     "certified_brands":["Samsung","Voltas"]},
    # ... 13 more providers (15 total)
]

WARRANTY_CLAUSES = [
    {"id":"WC001","ref":"Clause 2.1a","text":"AC Compressor covered 5 years",
     "coverage_type":"Compressor","max_years":5},
    {"id":"WC002","ref":"Clause 2.1b","text":"AC PCB and electrical components 1 year",
     "coverage_type":"PCB","max_years":1},
    # ... 28 more clauses (30 total)
]

REGIONS = [
    {"name":"Chennai","state":"Tamil Nadu"},
    {"name":"Bangalore","state":"Karnataka"},
    {"name":"Mumbai","state":"Maharashtra"},
    {"name":"Hyderabad","state":"Telangana"},
    {"name":"Delhi","state":"Delhi NCR"},
]

def seed_all(session):
    # Create constraints first
    session.run("CREATE CONSTRAINT IF NOT EXISTS FOR (d:Device) REQUIRE d.serial_number IS UNIQUE")
    session.run("CREATE CONSTRAINT IF NOT EXISTS FOR (sp:ServiceProvider) REQUIRE sp.id IS UNIQUE")
    session.run("CREATE CONSTRAINT IF NOT EXISTS FOR (wc:WarrantyClause) REQUIRE wc.id IS UNIQUE")
    session.run("CREATE CONSTRAINT IF NOT EXISTS FOR (c:Claim) REQUIRE c.id IS UNIQUE")

    for p in PRODUCTS:
        session.run("""
            MERGE (dev:Device {serial_number: $serial})
            SET dev.model=$model, dev.brand=$brand, dev.category=$category,
                dev.purchase_date=$purchase_date
        """, **p)

    for sp in PROVIDERS:
        session.run("MERGE (sp:ServiceProvider {id:$id}) SET sp += $props",
                    id=sp["id"], props=sp)

    for wc in WARRANTY_CLAUSES:
        session.run("MERGE (wc:WarrantyClause {id:$id}) SET wc += $props",
                    id=wc["id"], props=wc)

    for r in REGIONS:
        session.run("MERGE (reg:Region {name:$name}) SET reg.state=$state",
                    name=r["name"], state=r["state"])

    print(f"Seeded: {len(PRODUCTS)} devices, {len(PROVIDERS)} providers, "
          f"{len(WARRANTY_CLAUSES)} clauses, {len(REGIONS)} regions")

with driver.session() as session:
    seed_all(session)
```

---

## FRI 19 JUN — Sasmita M6: Constraints + Schema + Structured Reasoning (1.5h)

### Theory — Neo4j Constraints and Graph Reasoning

**Constraints prevent dirty data:**
```cypher
-- Each product has exactly one active warranty
CREATE CONSTRAINT IF NOT EXISTS
FOR (w:Warranty) REQUIRE w.id IS UNIQUE;

-- Prevent duplicate service provider registrations
CREATE CONSTRAINT IF NOT EXISTS
FOR (sp:ServiceProvider) REQUIRE sp.id IS UNIQUE;

-- Verify constraints exist
SHOW CONSTRAINTS;
```

**Structured reasoning via relationships (the "graph advantage"):**

```cypher
// Q: "Which Tamil-speaking AC service providers serve customers in Chennai?"
MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name:'Chennai'})
WHERE 'AC' IN sp.skills AND 'Tamil' IN sp.languages
RETURN sp.name, sp.rating, sp.certified_brands
ORDER BY sp.rating DESC

// Q: "Multi-hop — find provider for customer C001's AC in their region"
MATCH (c:Customer {id:'C001'})-[:OWNS]->(d:Device {category:'AC'})
MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name:c.region})
WHERE d.category IN sp.skills AND c.language IN sp.languages
RETURN c.name, d.model, sp.name, sp.rating
ORDER BY sp.rating DESC LIMIT 3

// Q: "Audit trail — why was claim CLM-001 approved?"
MATCH path = (claim:Claim {id:'CLM-2026-000001'})
             -[:DECIDED_BY]->(clause:WarrantyClause)
             -[:APPLICABLE_IN]->(region:Region)
RETURN claim.decision, clause.clause_ref, clause.text, region.name
```

---

## FRI 19 JUN — Self-Study: Verify Audit Trail Cypher (1h)

### Lab Practice — 10 Verification Queries

Run all 10 and verify results. Record pass/fail:

```cypher
// Q1: All customers with their devices
MATCH (c:Customer)-[:OWNS]->(d:Device)
RETURN c.name, d.model, d.serial_number

// Q2: Samsung AC owners only
MATCH (c:Customer)-[:OWNS]->(d:Device {brand:'Samsung', category:'AC'})
RETURN c.name, d.serial_number, d.purchase_date

// Q3: Tamil-speaking AC providers in Chennai
MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name:'Chennai'})
WHERE 'AC' IN sp.skills AND 'Tamil' IN sp.languages
RETURN sp.name, sp.rating ORDER BY sp.rating DESC

// Q4: Multi-hop provider matching for C001
MATCH (c:Customer {id:'C001'})-[:OWNS]->(d:Device)
MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name:c.region})
WHERE d.category IN sp.skills AND c.language IN sp.languages
RETURN sp.name, sp.rating LIMIT 3

// Q5: All warranty clauses for AC compressors
MATCH (wc:WarrantyClause) WHERE wc.coverage_type = 'Compressor'
RETURN wc.clause_ref, wc.text, wc.max_years

// Q6: Regions with service coverage
MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region)
RETURN r.name, count(sp) as provider_count ORDER BY provider_count DESC

// Q7: Products without warranty (data quality check)
MATCH (d:Device) WHERE NOT (d)-[:COVERED_BY]->(:Warranty)
RETURN d.serial_number, d.model

// Q8: Claim audit trail (after claims are filed)
MATCH (claim:Claim)-[:DECIDED_BY]->(clause:WarrantyClause)
RETURN claim.id, claim.decision, clause.clause_ref LIMIT 10

// Q9: Providers by rating (top 5)
MATCH (sp:ServiceProvider)
RETURN sp.name, sp.city, sp.rating ORDER BY sp.rating DESC LIMIT 5

// Q10: Graph statistics
MATCH (n) RETURN labels(n) as node_type, count(n) as count ORDER BY count DESC
```

**Target: all 10 queries return correct data, graph has ≥ 100 nodes total**

---

## SAT 20 JUN — Weekend Lab 1 (3h): Agentic RAG Evaluation

### Lab Goals

Run the 20-query eval set against the upgraded wams-rag-service. Measure recall@3 ≥ 0.8.

**Setup:**
```bash
cd ~/wams-ai/wams-rag-service
# Ensure warranty docs are loaded in ChromaDB
python -c "from rag.loader import load_and_index; load_and_index('data/warranty_docs')"

# Run evaluation
python eval/run_eval.py
```

**Interpreting results:**
- If recall@3 < 0.80 → investigate: which query types fail? short queries? multilingual?
- If citation coverage < 100% → prompt is not enforcing clause_ref correctly — tighten system prompt
- If confidence is consistently low → chunk_size may be too large (try 300 instead of 500)

**Tuning checklist:**
- [ ] `chunk_size=500, overlap=50` → measure recall@3
- [ ] `chunk_size=300, overlap=30` → re-measure (better for legal clauses?)
- [ ] With reranker vs without reranker → compare
- [ ] With query rewriting vs without → compare
- [ ] Record best configuration in `eval/config_log.md`

---

## SUN 21 JUN — Weekend Lab 2 (3h): Neo4j 100 Nodes + Constraints

### Lab Goals

Expand graph to 100+ nodes. Add all constraints. Verify 10 Cypher queries.

**Target node count:**
```
20 Customers
20 Devices  
30 WarrantyClauses
15 ServiceProviders
 5 Regions
10 Warranty (active warranty records)
─────────────────────
100 nodes total
```

**Constraint verification:**
```cypher
SHOW CONSTRAINTS;
// Should see: Device.serial_number UNIQUE
//             ServiceProvider.id UNIQUE
//             WarrantyClause.id UNIQUE
//             Customer.id UNIQUE
```

**Final count:**
```cypher
MATCH (n) RETURN labels(n) as type, count(n) as count ORDER BY count DESC;
```

---

## Week 4 Checklist — Complete Before Monday 22 Jun

### Theory
- [ ] Agentic RAG: can explain 3 adaptive retrieval strategies with WAMS examples
- [ ] CrossEncoder reranking: understand why two-stage retrieval (fast ANN + slow reranker) is better
- [ ] RAG evaluation: know what recall@3, citation coverage, and groundedness measure
- [ ] Neo4j ontology: can design entity-relation model for a new domain in < 30 minutes
- [ ] Graph reasoning: can write multi-hop Cypher queries for relationship traversal

### Build
- [ ] wams-rag-service: query rewriter active (3 variants per query)
- [ ] wams-rag-service: CrossEncoder reranker integrated
- [ ] wams-rag-service: evidence-first output (clause_ref mandatory, min 3 chars)
- [ ] Eval set: 20 queries run, results saved to CSV
- [ ] Eval: recall@3 ≥ 0.8 and citation coverage = 100%
- [ ] Neo4j: 100 nodes seeded with correct constraints
- [ ] Neo4j: all 10 Cypher verification queries returning correct data
- [ ] Claim provenance edges created (DECIDED_BY relationships)

---

## Week 5 Preview (22–28 Jun 2026)

**Sasmita:** M7 GraphRAG (multi-hop hybrid retrieval, explainability) → M8 MCP (architecture, tool contracts, secure access)

**Self-study:** Build wams-graphrag-service skeleton (FastAPI + Neo4j + ChromaDB hybrid retrieval). Start wams-mcp-server with first 2 tools.

**Weekend Lab:**
- SAT: Project 1 complete — WAMS GraphRAG service end-to-end (10 WAMS queries passing)
- SUN: WAMS MCP server — all 4 tools live + tested from Claude Code

**Key deliverable:** wams-graphrag-service returning evidence + Neo4j path for every warranty query. wams-mcp-server exposing 4 read-only WAMS tools.
