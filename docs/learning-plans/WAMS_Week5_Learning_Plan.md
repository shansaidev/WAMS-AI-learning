# WAMS AI — Week 5 Learning Plan
## 22–28 Jun 2026 · GraphRAG + MCP — wams-graphrag-service + wams-mcp-server

---

## Schedule at a Glance

| Day | Sasmita (1.5h) | Self-Study / Build (1–3h) | Total |
|-----|----------------|---------------------------|-------|
| Mon 22 Jun | M7: GraphRAG — graph traversal retrieval, multi-hop reasoning | Ed Agentic Wk4: CrewAI multi-agent patterns (background reading) | 2.5h |
| Tue 23 Jun | M7: Hybrid retrieval — vector + full-text + graph traversal combined | Build: wams-graphrag-service skeleton (FastAPI + Neo4j + ChromaDB) | 2.5h |
| Wed 24 Jun | M7: "Show evidence + show path" response pattern — explainability | Implement hybrid retrieval: merge vector + Cypher results + rerank | 2.5h |
| Thu 25 Jun | M8: MCP architecture — tool contracts, MCP servers, standardised interfaces | Ed Agentic Wk6: MCP deep dive — build MCP server from scratch | 2.5h |
| Fri 26 Jun | M8: Secure tool access — read-only by default, auditable execution, allowlists | Build: wams-mcp-server tools 1 + 2 live with audit log | 2.5h |
| **Sat 27 Jun** | — | **LAB: Project 1 complete — WAMS GraphRAG service end-to-end (10 queries)** | **3h** |
| **Sun 28 Jun** | — | **LAB: WAMS MCP server — all 4 tools live + tested from Claude Code** | **3h** |
| **TOTAL** | | | **18.5h** |

---

## What You Are Building This Week

```
Week 4 output                       →    Week 5 deliverables
──────────────────────────────────────────────────────────────────────────
Neo4j 100 nodes + constraints       →    Neo4j hybrid retrieval (GraphRAG)
Agentic RAG (text only)             →    GraphRAG (text + graph path)
No MCP                              →    wams-mcp-server (4 read-only tools)
```

**Two new services launch this week:**
1. `wams-graphrag-service` (:8003) — hybrid retrieval: vector search + Cypher multi-hop
2. `wams-mcp-server` (:8004) — 4 read-only WAMS tools via MCP protocol

---

## MON 22 JUN — Sasmita M7: GraphRAG Multi-Hop Reasoning (1.5h)

### Theory — Why Graph + Vector Hybrid Retrieval?

**Pure vector retrieval limitation:**
```
Q: "Who can fix Rajesh Kumar's Samsung AC in Chennai who speaks Tamil?"

Vector search: finds chunks about "Samsung AC warranty" and "Tamil Nadu coverage"
→ Cannot traverse the graph: Customer → Device → Category → Provider → Region → Language
→ Answer: generic (not personalised to Rajesh)
```

**GraphRAG advantage:**
```
Step 1 — Graph traversal (Cypher):
  MATCH (c:Customer {name:"Rajesh Kumar"})-[:OWNS]->(d:Device {category:"AC"})
  MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name:c.region})
  WHERE d.category IN sp.skills AND c.language IN sp.languages
  RETURN sp.name, sp.rating

Step 2 — Vector retrieval: find warranty clauses for Samsung AC compressor

Step 3 — Combine: provider list (graph) + applicable clause (vector) + LLM response
  → "TechServ Chennai (rating 4.5) can service your Samsung AC.
     Your compressor is covered under Clause 2.1a for 5 years.
     [Graph path: Rajesh→Samsung AC→AC category→TechServ Chennai]"
```

**WAMS Multi-Hop Reasoning Patterns:**

| Query Type | Graph Hops | Vector Step |
|------------|-----------|-------------|
| "Find provider for my device" | Customer → Device → Category → Provider → Region | None needed |
| "Is my warranty still valid in this region?" | Warranty → Clause → Region | Clause text retrieval |
| "Why was my claim rejected?" | Claim → WarrantyClause (DECIDED_BY) | Exclusion clause text |
| "Best provider for Tamil-speaking customer in Chennai" | Provider → Region + language filter | Service quality docs |

---

## MON 22 JUN — Self-Study: CrewAI Background Reading (1h)

### Theory — CrewAI vs LangGraph (Know the Difference)

This is Ed Donner Agentic Wk4 material. CrewAI provides a higher-level abstraction than LangGraph.

```python
# CrewAI approach — declarative role-based agents
from crewai import Agent, Task, Crew

eligibility_agent = Agent(
    role="Warranty Eligibility Specialist",
    goal="Determine if a warranty claim is eligible",
    backstory="You have deep knowledge of home appliance warranty terms in India",
    tools=[rag_query_tool],
)

fraud_agent = Agent(
    role="Fraud Detection Specialist",
    goal="Detect fraudulent warranty claims",
    tools=[fraud_score_tool],
)

crew = Crew(agents=[eligibility_agent, fraud_agent], tasks=[...])

# LangGraph approach — explicit state machine (what WAMS uses)
# More control, more code, better for complex branching + HITL
```

**WAMS uses LangGraph (not CrewAI) because:**
- Explicit state schema (ClaimState TypedDict) → auditable every field
- Conditional edges with exact fraud_score thresholds
- `interrupt_before` for HITL — built-in, tested
- PostgreSQL checkpointing for claim persistence

**Note CrewAI for:**
- Quick prototype with role-based agents
- When agent roles are clear and communication is sequential
- When you don't need fine-grained state control

---

## TUE 23 JUN — Sasmita M7: Hybrid Retrieval (1.5h)

### Theory — Three Retrieval Methods Combined

```
Method 1: Vector similarity (ChromaDB)
  Query embedding → cosine similarity → top-k warranty clause chunks

Method 2: Full-text search (Neo4j ft index)
  Keyword match → warranty clauses and product names

Method 3: Graph traversal (Cypher)
  Entity relationships → multi-hop facts
  e.g., Customer → Device → WarrantyClause → Region

Hybrid = run all 3 → merge results → rerank → LLM generates answer
```

**WAMS GraphRAG response pattern:**

```json
{
  "answer": "Yes, your Samsung AC compressor is covered under Clause 2.1a. TechServ Chennai can service it.",
  "eligible": true,
  "clause_ref": "Clause 2.1a",
  "confidence": 0.95,
  "source_snippet": "AC Compressor covered 5 years from original purchase date",
  "reasoning_path": {
    "graph_path": "Rajesh Kumar → Samsung AR18BYNZABE → AC → TechServ Chennai",
    "cypher_used": "MATCH (c:Customer {id:'C001'})-[:OWNS]->(d)-...",
    "providers_found": ["TechServ Chennai (4.5★)", "CoolBreeze Chennai (4.0★)"]
  }
}
```

---

## TUE 23 JUN — Self-Study: wams-graphrag-service Skeleton (1h)

### Lab Practice — Project Setup

```bash
cd ~/wams-ai
uv init wams-graphrag-service
cd wams-graphrag-service
uv add fastapi uvicorn pydantic neo4j langchain-community \
       chromadb sentence-transformers langchain-anthropic python-dotenv
```

```
wams-graphrag-service/
├── .env
├── pyproject.toml
├── main.py
├── retrieval/
│   ├── __init__.py
│   ├── vector_retriever.py    ← ChromaDB similarity search
│   ├── graph_retriever.py     ← Neo4j Cypher traversal
│   └── hybrid_merger.py       ← merge + rerank both sources
├── models/
│   └── schemas.py
└── Dockerfile
```

**Initial skeleton `main.py`:**

```python
from fastapi import FastAPI
from contextlib import asynccontextmanager
from retrieval.vector_retriever import VectorRetriever
from retrieval.graph_retriever import GraphRetriever
import os

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.vector = VectorRetriever(chroma_dir="data/chroma_db")
    app.state.graph  = GraphRetriever(
        uri=os.getenv("NEO4J_URI"),
        user=os.getenv("NEO4J_USER"),
        password=os.getenv("NEO4J_PASSWORD"),
    )
    yield
    await app.state.graph.close()

app = FastAPI(title="wams-graphrag-service", version="1.0.0", lifespan=lifespan)

@app.get("/health")
def health(): return {"status": "ok", "service": "wams-graphrag-service"}

@app.post("/find-warranty-coverage")
async def find_warranty_coverage(body: dict):
    """Hybrid: vector (clause text) + graph (product→clause→region)."""
    return {"status": "not_implemented"}

@app.post("/find-service-provider")
async def find_service_provider(body: dict):
    """Graph traversal: Customer → Device → ServiceProvider → Region."""
    return {"status": "not_implemented"}
```

---

## WED 24 JUN — Sasmita M7: Evidence + Path Response Pattern (1.5h)

### Theory — Explainability via Graph Paths

The key differentiator of GraphRAG: the response includes not just an answer but the **reasoning path** through the knowledge graph.

**Why explainability matters for WAMS:**
- Regulators may require proof of why a warranty claim was approved/rejected
- Customer disputes: "Why was I rejected?" → show the exact clause + graph path
- Audit trail: beyond `audit_log` entries, graph path is queryable and permanent

**Response schema with reasoning path:**

```python
from pydantic import BaseModel

class GraphPath(BaseModel):
    nodes: list[str]       # ["Rajesh Kumar", "Samsung AR18BYNZABE", "AC", "TechServ Chennai"]
    relationships: list[str]   # ["OWNS", "category", "SERVES"]
    cypher_summary: str    # human-readable Cypher that produced this path

class GraphRAGResponse(BaseModel):
    answer: str
    eligible: bool | None
    clause_ref: str
    confidence: float
    source_snippet: str
    reasoning_path: GraphPath | None   # graph traversal path
    providers: list[dict]              # matched service providers
    retrieval_methods_used: list[str]  # ["vector", "graph_traversal"]
```

---

## WED 24 JUN — Self-Study: Implement Hybrid Retrieval (1h)

### Lab Practice — Graph + Vector Merger

```python
# retrieval/graph_retriever.py
from neo4j import AsyncGraphDatabase
from typing import Optional

class GraphRetriever:
    def __init__(self, uri: str, user: str, password: str):
        self._driver = AsyncGraphDatabase.driver(uri, auth=(user, password))

    async def close(self):
        await self._driver.close()

    async def find_providers_for_customer_device(
        self, customer_id: str
    ) -> list[dict]:
        query = """
        MATCH (c:Customer {id: $customer_id})-[:OWNS]->(d:Device)
        MATCH (sp:ServiceProvider)-[:SERVES]->(r:Region {name: c.region})
        WHERE d.category IN sp.skills AND c.language IN sp.languages
        RETURN sp.name, sp.city, sp.rating, sp.certified_brands,
               c.name as customer_name, d.model as device_model,
               d.category as device_category
        ORDER BY sp.rating DESC
        LIMIT 3
        """
        async with self._driver.session() as session:
            result = await session.run(query, customer_id=customer_id)
            records = await result.data()
            return records

    async def get_claim_decision_path(self, claim_id: str) -> Optional[dict]:
        query = """
        MATCH (cl:Claim {id: $claim_id})-[r:DECIDED_BY]->(wc:WarrantyClause)
        OPTIONAL MATCH (wc)-[:APPLICABLE_IN]->(reg:Region)
        RETURN cl.status as decision, wc.clause_ref, wc.text,
               reg.name as region, r.fraud_score, r.decided_at
        """
        async with self._driver.session() as session:
            result = await session.run(query, claim_id=claim_id)
            data = await result.data()
            return data[0] if data else None

    async def get_warranty_clause_for_device(
        self, serial_number: str
    ) -> list[dict]:
        query = """
        MATCH (d:Device {serial_number: $serial_number})-[:COVERED_BY]->(w:Warranty)
                -[:GOVERNED_BY]->(wc:WarrantyClause)
        RETURN wc.clause_ref, wc.text, wc.coverage_type, wc.max_years,
               w.start_date, w.end_date, w.status
        """
        async with self._driver.session() as session:
            result = await session.run(query, serial_number=serial_number)
            return await result.data()
```

```python
# retrieval/hybrid_merger.py
from retrieval.vector_retriever import VectorRetriever
from retrieval.graph_retriever import GraphRetriever
from langchain_anthropic import ChatAnthropic
import json

async def hybrid_warranty_query(
    query: str,
    serial_number: str | None,
    customer_id: str | None,
    vector_retriever: VectorRetriever,
    graph_retriever: GraphRetriever,
) -> dict:
    """Merge vector + graph retrieval, generate explainable response."""

    # Parallel retrieval
    import asyncio
    vector_task = asyncio.create_task(vector_retriever.retrieve(query, k=4))
    graph_tasks = []
    if serial_number:
        graph_tasks.append(graph_retriever.get_warranty_clause_for_device(serial_number))
    if customer_id:
        graph_tasks.append(graph_retriever.find_providers_for_customer_device(customer_id))

    vector_docs = await vector_task
    graph_results = await asyncio.gather(*graph_tasks) if graph_tasks else ([], [])

    # Build context combining both sources
    vector_context = "\n".join(f"[Vector] {d.page_content}" for d in vector_docs)
    graph_context  = "\n".join(f"[Graph] {json.dumps(r)}" for results in graph_results for r in results)

    # Generate response
    llm = ChatAnthropic(model="claude-sonnet-4-20250514")
    prompt = f"""You are a WAMS warranty expert. Use both vector-retrieved clauses AND
graph-retrieved facts to answer. Include the reasoning path in your response.

VECTOR RETRIEVAL (warranty clause text):
{vector_context}

GRAPH RETRIEVAL (structured facts):
{graph_context}

QUESTION: {query}

Respond in JSON:
{{
  "answer": "...",
  "eligible": true/false/null,
  "clause_ref": "Clause X.Y",
  "confidence": 0.0-1.0,
  "source_snippet": "exact quote",
  "reasoning_path": {{
    "nodes": ["entity1", "entity2"],
    "relationships": ["OWNS", "COVERED_BY"],
    "cypher_summary": "one-line description"
  }},
  "providers": [{{ "name": "...", "rating": 4.5 }}],
  "retrieval_methods_used": ["vector", "graph_traversal"]
}}"""

    response = await llm.ainvoke(prompt)
    return json.loads(response.content)
```

---

## THU 25 JUN — Sasmita M8: MCP Architecture (1.5h)

### Theory — Model Context Protocol

MCP (Model Context Protocol) is an open standard that lets AI models call tools in a uniform, auditable way. Think of it as a **standardised REST API specifically designed for AI tool calls**.

```
Without MCP:                    With MCP:
  LLM → custom code             LLM → MCP client → MCP server → tools
  Different format per tool     Standard protocol for all tools
  Hard to audit                 Every call logged uniformly
  No access control             Read-only by default, allowlists
```

**WAMS MCP tool contract:**

```python
# Each WAMS MCP tool has:
# 1. Name (snake_case)
# 2. Description (what it does, in plain English for LLM)
# 3. Input schema (Pydantic model or JSON Schema)
# 4. Output schema (Pydantic model)
# 5. Permissions: read-only, allowlisted, audited

# Tool 1: get_warranty_status
# Input:  serial_number: str
# Output: {eligible: bool, warranty_end_date: str, clause_ref: str}

# Tool 2: find_service_providers
# Input:  city: str, skill: str, language: str
# Output: list[{name, rating, phone}]

# Tool 3: get_amc_details
# Input:  customer_id: str
# Output: {amc_active: bool, expiry_date: str, covered_devices: list}

# Tool 4: check_claim_history
# Input:  customer_id: str
# Output: list[{claim_id, status, date, amount}]
```

---

## THU 25 JUN — Self-Study: Ed Agentic Wk6 MCP Deep Dive (1h)

### Theory — MCP Server Lifecycle

```python
# Understand these MCP concepts from Ed's course:
# 1. Server registration: tools are declared at startup
# 2. Tool discovery: LLM (or client) lists available tools
# 3. Tool call: LLM sends tool_name + args → server executes → returns result
# 4. Audit: every call logged with: caller_id, tool, params, result, timestamp

# MCP Python SDK basics
from mcp.server import Server
from mcp.server.models import InitializationOptions
from mcp import types

server = Server("wams-mcp-server")

@server.list_tools()
async def list_tools() -> list[types.Tool]:
    return [
        types.Tool(
            name="get_warranty_status",
            description="Check warranty status for a device by serial number",
            inputSchema={
                "type": "object",
                "properties": {
                    "serial_number": {"type": "string", "description": "Device serial number"}
                },
                "required": ["serial_number"]
            }
        ),
        # ... 3 more tools
    ]
```

---

## FRI 26 JUN — Sasmita M8: Secure Tool Access (1.5h)

### Theory — Read-Only, Allowlists, Audit

**WAMS MCP security principles:**

1. **Read-only by default** — no WAMS MCP tool modifies data. All 4 tools are SELECT-only.
2. **Allowlisted inputs** — `skill` parameter only accepts known skills: `["AC", "WM", "REF", "Elec"]`
3. **Rate limiting** — max 100 calls per hour per caller_id
4. **Audit log** — every tool call written to PostgreSQL: timestamp, caller_id, tool, params, result_hash

```python
# Audit every MCP tool call
async def audit_tool_call(
    tool_name: str,
    params: dict,
    caller_id: str,
    result_summary: str
):
    await conn.execute(
        """INSERT INTO wams_mcp_audit_log
           (tool_name, params, caller_id, result_summary, called_at)
           VALUES ($1, $2::jsonb, $3, $4, NOW())""",
        tool_name, json.dumps(params), caller_id, result_summary
    )
```

---

## FRI 26 JUN — Self-Study: Build wams-mcp-server Tools 1 + 2 (1h)

### Lab Practice

```bash
cd ~/wams-ai
uv init wams-mcp-server
cd wams-mcp-server
uv add mcp fastapi uvicorn pydantic asyncpg python-dotenv
```

```python
# server.py — Tools 1 and 2
from mcp.server import Server
from mcp import types
import asyncpg, json, os

server = Server("wams-mcp-server")
_pool: asyncpg.Pool | None = None

async def get_pool():
    global _pool
    if _pool is None:
        _pool = await asyncpg.create_pool(os.getenv("DATABASE_URL"))
    return _pool

@server.list_tools()
async def list_tools() -> list[types.Tool]:
    return [
        types.Tool(
            name="get_warranty_status",
            description="Check warranty eligibility and status for a WAMS device",
            inputSchema={
                "type": "object",
                "properties": {
                    "serial_number": {"type": "string"}
                },
                "required": ["serial_number"]
            }
        ),
        types.Tool(
            name="find_service_providers",
            description="Find certified service providers by city, device skill, and language",
            inputSchema={
                "type": "object",
                "properties": {
                    "city": {"type": "string"},
                    "skill": {"type": "string", "enum": ["AC", "WM", "REF", "Elec"]},
                    "language": {"type": "string"}
                },
                "required": ["city", "skill"]
            }
        ),
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    pool = await get_pool()
    async with pool.acquire() as conn:
        if name == "get_warranty_status":
            serial = arguments["serial_number"]
            # Read-only: query WAMS view
            row = await conn.fetchrow(
                """SELECT d.model, d.brand, d.purchase_date,
                          w.end_date, w.status, wc.clause_ref
                   FROM devices d
                   LEFT JOIN warranties w ON w.device_serial = d.serial_number
                   LEFT JOIN warranty_clauses wc ON wc.id = w.primary_clause_id
                   WHERE d.serial_number = $1""",
                serial
            )
            if not row:
                result = {"error": f"Device {serial} not found"}
            else:
                result = dict(row)

        elif name == "find_service_providers":
            city    = arguments["city"]
            skill   = arguments["skill"]
            language = arguments.get("language", "%")
            rows = await conn.fetch(
                """SELECT name, city, rating, phone_masked
                   FROM service_providers_v
                   WHERE city = $1 AND $2 = ANY(skills) AND $3 ILIKE ANY(languages)
                   ORDER BY rating DESC LIMIT 5""",
                city, skill, language
            )
            result = [dict(r) for r in rows]
        else:
            result = {"error": f"Unknown tool: {name}"}

    return [types.TextContent(type="text", text=json.dumps(result, default=str))]
```

---

## SAT 27 JUN — Weekend Lab 1 (3h): Project 1 — WAMS GraphRAG Service

### Lab Goals — Complete wams-graphrag-service

```bash
# Step 1: Start all services
docker-compose up wams-graphrag-service neo4j chromadb

# Step 2: Verify connectivity
curl http://localhost:8003/health

# Step 3: Test find-warranty-coverage
curl -X POST http://localhost:8003/find-warranty-coverage \
  -H "Content-Type: application/json" \
  -d '{"query":"Is Samsung AC compressor covered?",
       "serial_number":"SA2024KA001","customer_id":"C001"}'
# Expected: answer + clause_ref + reasoning_path.nodes

# Step 4: Test find-service-provider
curl -X POST http://localhost:8003/find-service-provider \
  -H "Content-Type: application/json" \
  -d '{"customer_id":"C001"}'
# Expected: providers list with TechServ Chennai first (rating 4.5)

# Step 5: Run all 10 WAMS test queries — record pass/fail
```

**10 WAMS test queries for GraphRAG:**

| # | Query | Expected |
|---|-------|----------|
| 1 | Coverage for SA2024KA001 (Samsung AC) | eligible=true, Clause 2.1a, path: Customer→Device→Warranty |
| 2 | Providers for C001 (Chennai, Tamil) | TechServ Chennai, CoolBreeze Chennai |
| 3 | Claim path for CLM-2026-000001 | DECIDED_BY clause, fraud_score in path |
| 4 | Coverage for washing machine motor after 18 months | eligible=false, Clause 2.2 |
| 5 | Providers in Bangalore for AC repair | CoolAir Bangalore |
| 6 | Is Voltas AC covered in Maharashtra? | Clause 4.2, region in graph |
| 7 | Multi-hop: Telugu-speaking WM provider in Hyderabad | Hyderabad Home Care |
| 8 | Why was claim rejected? (use DECIDED_BY path) | clause text + graph path |
| 9 | Samsung certified providers in Chennai | TechServ Chennai |
| 10 | Complete warranty details for device LG2025MH001 | Motor 2yr, Parts 1yr, from graph + vector |

---

## SUN 28 JUN — Weekend Lab 2 (3h): WAMS MCP Server — All 4 Tools

### Lab Goals — Complete wams-mcp-server

**Implement Tools 3 + 4:**

```python
# Tool 3: get_amc_details
elif name == "get_amc_details":
    customer_id = arguments["customer_id"]
    rows = await conn.fetch(
        """SELECT a.id, a.status, a.start_date, a.end_date,
                  a.covered_device_count, a.price_inr
           FROM amc_contracts a
           WHERE a.customer_id = $1 AND a.status = 'ACTIVE'
           ORDER BY a.end_date ASC""",
        customer_id
    )
    result = {"customer_id": customer_id, "amc_contracts": [dict(r) for r in rows]}

# Tool 4: check_claim_history
elif name == "check_claim_history":
    customer_id = arguments["customer_id"]
    rows = await conn.fetch(
        """SELECT c.claim_id, c.status, c.filed_date,
                  c.claim_amount_inr, c.decision_reason
           FROM claims_summary_v c
           WHERE c.customer_id = $1
           ORDER BY c.filed_date DESC LIMIT 10""",
        customer_id
    )
    result = {"customer_id": customer_id, "claims": [dict(r) for r in rows]}
```

**Test all 4 tools from Claude Code (after adding MCP config):**

```json
// .claude/settings.json — add WAMS MCP server
{
  "mcpServers": {
    "wams": {
      "command": "uv",
      "args": ["run", "python", "-m", "server"],
      "cwd": "/path/to/wams-mcp-server"
    }
  }
}
```

Then in Claude Code session:
```
/mcp  ← verify wams tools appear
Use get_warranty_status with serial_number SA2024KA001
Use find_service_providers with city Chennai, skill AC, language Tamil
Use get_amc_details with customer_id C001
Use check_claim_history with customer_id C001
```

---

## Week 5 Checklist — Complete Before Monday 29 Jun

### Theory
- [ ] GraphRAG: can explain 3-step hybrid retrieval (vector + full-text + graph traversal)
- [ ] "Show evidence + show path" pattern: know why reasoning_path is included in response
- [ ] MCP architecture: understand tool registration, discovery, and execution lifecycle
- [ ] Secure tool design: can list 3 security controls for WAMS MCP tools
- [ ] CrewAI vs LangGraph: can explain when to use each in one paragraph

### Build
- [ ] wams-graphrag-service FastAPI scaffolded on port 8003
- [ ] VectorRetriever + GraphRetriever + HybridMerger implemented
- [ ] `/find-warranty-coverage` endpoint working (hybrid results)
- [ ] `/find-service-provider` endpoint working (Cypher multi-hop)
- [ ] All 10 WAMS GraphRAG test queries passing
- [ ] wams-mcp-server FastAPI scaffolded on port 8004
- [ ] All 4 MCP tools registered and callable
- [ ] Audit log writing for every tool call
- [ ] Tested from Claude Code via MCP protocol

---

## Week 6 Preview (29 Jun–05 Jul 2026)

**Sasmita:** M9 Safety Engineering (threat model, prompt injection, allowlists, HITL in production) → M10 Langfuse (evaluation, traces, cost monitoring) → M11 n8n (workflow automation, AMC renewal)

**Self-study:** Harden all 4 WAMS services with Pydantic guardrails. Instrument wams-rag-service and wams-agent-service with Langfuse. Build wams-sql-agent (Text-to-SQL with approval gate).

**Weekend Lab:**
- SAT: Project 4 complete — WAMS Text-to-SQL ops agent with schema injection + approval gate
- SUN: Project 5 — Langfuse dashboard live, all 4 agents observable

**Key deliverable:** All WAMS AI services hardened with guardrails + fully instrumented in Langfuse with cost/latency dashboards.
