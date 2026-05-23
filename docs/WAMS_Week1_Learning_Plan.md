# WAMS AI — Week 1 Learning Plan
## 23–29 May 2026 · Sasmita Course + Self-Study + Weekend Labs

---

## Schedule at a Glance

| Day | Sasmita (1.5h) | Self-Study (1h) | Total |
|-----|---------------|-----------------|-------|
| Sat 23 May | M1: Agentic AI Essentials | Ed Core Wk1: First LLM API call | 2.5h |
| Sun 24 May | M1: Autonomous Agents + HITL | Ed Core Wk1: Commercial AI product | 2.5h |
| Mon 25 May | M1: Framework Overview | Ed Core Wk2: Structured output | 2.5h |
| Tue 26 May | M1: Responsible AI | Ed Core Wk2: Chatbot project | 2.5h |
| Wed 27 May | M2: Architecture Patterns start | WAMS architecture diagram | 2.5h |
| **Thu 28 May** | — | **LAB: Python env + WAMS RAG prototype** | **3h** |
| **Fri 29 May** | — | **LAB: Neo4j Aura — WAMS knowledge graph** | **3h** |
| **TOTAL** | | | **18.5h** |

---

## AI Ecosystem You Are Learning This Week

```
┌─────────────────────────────────────────────────────────────────┐
│  LAYER          WHAT YOU LEARN          WAMS APPLICATION        │
├─────────────────────────────────────────────────────────────────┤
│  LLM APIs       Anthropic Claude API    Warranty eligibility     │
│                 OpenAI GPT-4o           LLM calls from Python    │
│                 Google Gemini           Fallback option          │
├─────────────────────────────────────────────────────────────────┤
│  Frameworks     LangChain              RAG pipelines             │
│                 LangGraph              Claim workflow state mgr  │
│                 LlamaIndex             Document ingestion        │
├─────────────────────────────────────────────────────────────────┤
│  Language       Python 3.12            AI service layer          │
│                 FastAPI                REST API for Java callers │
│                 Pydantic               Structured output models  │
│                 uv                     Package management        │
├─────────────────────────────────────────────────────────────────┤
│  Graph DB       Neo4j Aura (free)      WAMS knowledge graph      │
│                 Cypher query lang      Entity + relationship      │
├─────────────────────────────────────────────────────────────────┤
│  Java side      Spring Boot 3.5        Business logic stays here │
│  (your home)    gRPC / REST            Calls Python AI services  │
│                 Java 25 virtual thd    Equivalent to Python async│
└─────────────────────────────────────────────────────────────────┘
```

---

## SAT 23 MAY — Sasmita M1: Agentic AI Essentials (1.5h)

### Theory — What Sasmita Covers

**AI Agents vs Agentic AI**

- **AI Agent**: a software entity that perceives its environment, makes decisions, and takes actions to achieve a goal. It is *goal-directed* — it persists across multiple steps.
- **Agentic AI**: a *system design philosophy* where AI components operate with autonomy, plan multi-step tasks, use tools, and self-correct. An agentic system may contain multiple agents.
- **Contrast with Generative AI**: GenAI generates content on request (one-shot). Agentic AI *acts* over time — it loops, reflects, uses tools, and adapts.
- **Contrast with Traditional AI**: rule-based systems (if-else, decision trees). No learning, no tool use, no autonomy.

**Agentic AI Building Blocks**

```
Perception  →  input from environment (documents, APIs, sensor data)
Memory      →  short-term (context window) + long-term (vector DB, SQL)
Reasoning   →  LLM call: understand, plan, decide
Action      →  tool call, API call, DB write, human notification
Reflection  →  evaluate own output, retry if quality is low
```

**Framework Overview**

| Framework | Primary Use | When to Choose |
|-----------|------------|----------------|
| **LangChain** | RAG pipelines, LCEL chains, document loaders | Building retrieval pipelines and composable chains |
| **LangGraph** | Stateful multi-step agent workflows | When you need state machine, branching, HITL |
| **LlamaIndex** | Document ingestion, structured querying | Heavy document processing, knowledge bases |

> **WAMS Decision (write in your notes):** LangGraph for claim processing workflow (stateful, branching, HITL). LangChain for RAG (warranty clause retrieval). LlamaIndex optional for advanced document parsing later.

### WAMS Application — Map M1 Concepts to Your Project

```
Claim Processing Agent (M1 concept: Agentic AI)
├── Perception:  read claim form + uploaded bill image
├── Memory:      short-term = claim context | long-term = customer history in PostgreSQL
├── Reasoning:   LLM decides: is product under warranty? Is claim legitimate?
├── Action:      update claim status in WAMS DB | send notification
└── Reflection:  if confidence < 0.7 → rewrite query → retry retrieval

WAMS Agents Inventory (identify during session):
1. Claim Processing Agent   → supervisor-worker pattern
2. AMC Renewal Agent        → planner-executor pattern
3. Customer Support Agent   → router pattern (Tamil/English/Kannada)
4. Provider Matching Agent  → GraphRAG + reasoning
5. Ops Analytics Agent      → Text-to-SQL + approval gate
```

**Questions to ask / note during session:**
- What pattern fits WAMS claim processing — planner-executor or supervisor-worker?
- At what point does LangGraph become necessary vs a simple LangChain chain?
- How do Sasmita's examples map to a financial/warranty domain?

---

## SAT 23 MAY — Self-Study: Ed Donner Core Wk1 (1h)

### Theory — LLM API Call Pattern in Python

The fundamental pattern you must internalize before everything else:

```python
# The anatomy of every LLM call you will make
import anthropic

client = anthropic.Anthropic()   # reads ANTHROPIC_API_KEY from env

message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system="You are a warranty eligibility expert for home appliances in India.",
    messages=[
        {"role": "user", "content": "Is a Samsung 1.5 ton split AC compressor covered under warranty after 18 months from purchase in Tamil Nadu?"}
    ]
)
print(message.content[0].text)
```

**Key concepts:**
- `system`: sets the agent's persona and constraints — equivalent to your Java service's business rules
- `messages`: the conversation history — stateless, you must pass it all each time
- `model`: the brain — `claude-sonnet-4-20250514` is your primary, `claude-haiku-4-5` as fallback
- `max_tokens`: hard cap on response length — set appropriately for your use case

### Lab Practice

**File:** `warranty_eligibility_prompt.py`

```python
import anthropic
import json
import os

client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

# WAMS test data — real-world warranty scenarios
TEST_CLAIMS = [
    {
        "product": "Samsung 1.5 Ton Split AC (Model: AR18BYNZABE)",
        "purchase_date": "2024-10-15",
        "claim_date": "2026-05-23",
        "issue": "Compressor not cooling",
        "region": "Tamil Nadu",
        "customer": "Rajesh Kumar"
    },
    {
        "product": "LG 8kg Front Load Washing Machine (Model: FHM1408BDL)",
        "purchase_date": "2025-01-20",
        "claim_date": "2026-05-23",
        "issue": "Drum bearing noise",
        "region": "Karnataka",
        "customer": "Priya Sharma"
    },
    {
        "product": "Voltas 1.5 Ton Window AC (Model: 185 DZA)",
        "purchase_date": "2023-06-01",
        "claim_date": "2026-05-23",
        "issue": "Gas leakage",
        "region": "Maharashtra",
        "customer": "Suresh Nair"
    },
]

SYSTEM_PROMPT = """You are a warranty eligibility expert for WAMS (Warranty and AMC Management System).
Standard warranty periods for Indian market:
- Compressor: 5 years from purchase date
- Motor/Drum: 2 years from purchase date
- Parts: 1 year from purchase date
- Gas/Refrigerant: 1 year from purchase date (considered consumable after that)

Always respond in JSON format with keys: eligible (bool), reason (str), clause_ref (str), confidence (float 0-1)"""

def check_warranty(claim: dict) -> dict:
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=512,
        system=SYSTEM_PROMPT,
        messages=[{
            "role": "user",
            "content": f"""Check warranty eligibility:
Product: {claim['product']}
Purchase Date: {claim['purchase_date']}
Claim Date: {claim['claim_date']}
Issue: {claim['issue']}
Region: {claim['region']}"""
        }]
    )
    try:
        return json.loads(response.content[0].text)
    except json.JSONDecodeError:
        return {"raw": response.content[0].text}

if __name__ == "__main__":
    for claim in TEST_CLAIMS:
        print(f"\nCustomer: {claim['customer']} | Issue: {claim['issue']}")
        result = check_warranty(claim)
        print(json.dumps(result, indent=2))
```

**Expected output format:**
```json
{
  "eligible": true,
  "reason": "Compressor covered under 5-year warranty. Claim is within 19 months from purchase.",
  "clause_ref": "Samsung Warranty Clause 3.1 - Compressor Coverage",
  "confidence": 0.95
}
```

**Run and verify:**
```bash
cd ~/wams-ai/experiments/week1
python warranty_eligibility_prompt.py
# Should print 3 eligibility decisions — study each one
```

---

## SUN 24 MAY — Sasmita M1: Autonomous Agents + HITL (1.5h)

### Theory — Autonomous Agents and Human-in-the-Loop

**Autonomous Agent** — operates without human intervention for defined tasks. Perceives → Reasons → Acts in a loop. Stops only when goal is achieved or error threshold exceeded.

**Human-in-the-Loop (HITL)** — the agent *pauses* at defined checkpoints and waits for human input before proceeding. Critical for high-stakes decisions.

```
Fully Autonomous               HITL                    Human-Driven
      │                          │                           │
   No pause               Pause + wait                  Human decides
   agent decides          human approves                agent executes
      │                          │                           │
   Low-risk tasks         Medium/high-risk            Mission-critical
   e.g. FAQ answer        e.g. claim approval         e.g. legal action
```

**Single vs Multi-Agent Systems**

| Aspect | Single Agent | Multi-Agent |
|--------|-------------|-------------|
| Complexity | Simple, one loop | Multiple specialized agents |
| Coordination | Not needed | Supervisor or orchestrator |
| Failure | Single point | Isolated — one agent fails, others continue |
| WAMS example | Customer FAQ agent | Claim processing pipeline |

### WAMS Application — HITL Design for Claim Processing

```
WAMS Claim HITL Decision Tree:

fraud_score < 0.4  →  AUTO APPROVE  (no human needed)
fraud_score 0.4–0.7 → HITL REQUIRED  (ops team reviews)
fraud_score > 0.7  →  AUTO REJECT   (with explanation)

claim_amount > ₹25,000 → ALWAYS HITL regardless of fraud score

Product not in warranty DB → HITL (data gap, not fraud)

Write this in your WAMS ADR (Architecture Decision Record)
```

---

## SUN 24 MAY — Self-Study: Ed Core Wk1 Commercial AI Product (1h)

### Theory — Python Async Pattern (Java Comparison)

The single most important Python concept for a Java developer:

```python
# Python async — equivalent to Java CompletableFuture / virtual threads
import asyncio
import anthropic

client = anthropic.Anthropic()

async def check_claim_async(claim_id: str, product: str) -> dict:
    """Equivalent to Java: CompletableFuture<ClaimResult> checkClaim(...)"""
    response = client.messages.create(   # blocking in sync, use AsyncAnthropic for true async
        model="claude-sonnet-4-20250514",
        max_tokens=256,
        messages=[{"role": "user", "content": f"Eligibility for {product}?"}]
    )
    return {"claim_id": claim_id, "result": response.content[0].text}

async def process_multiple_claims(claims: list) -> list:
    """Process claims concurrently — Java: CompletableFuture.allOf(...)"""
    tasks = [check_claim_async(c["id"], c["product"]) for c in claims]
    return await asyncio.gather(*tasks)

# Java mental model:
# async def  ==  CompletableFuture / virtual thread method
# await      ==  .get() or .join()
# asyncio.gather  ==  CompletableFuture.allOf(...)
```

### Lab Practice

Build a simple product search + recommendation using the Ed Donner pattern:

**File:** `wams_product_advisor.py`

```python
import anthropic, json

client = anthropic.Anthropic()

WAMS_PRODUCTS = {
    "AC": ["Samsung AR18BYNZABE", "Voltas 185 DZA", "Daikin FTKF50TV"],
    "WM": ["LG FHM1408BDL", "Samsung WW70T4020EX", "Whirlpool 360"],
    "REF": ["LG GL-B201RPZY", "Samsung RT28T3523S8"],
}

def recommend_amc(product_category: str, usage_years: int) -> dict:
    context = f"Products: {json.dumps(WAMS_PRODUCTS.get(product_category, []))}"
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=400,
        system=f"You are a WAMS AMC advisor. {context}. Respond in JSON: {{recommended: bool, reason: str, amc_price_range_inr: str}}",
        messages=[{"role":"user","content":f"Should customer buy AMC for {product_category} after {usage_years} years?"}]
    )
    return json.loads(response.content[0].text)

# Test with WAMS scenarios
for cat, years in [("AC", 3), ("WM", 1), ("REF", 5)]:
    result = recommend_amc(cat, years)
    print(f"{cat} after {years}yrs: {result}")
```

---

## MON 25 MAY — Sasmita M1: Framework Overview (1.5h)

### Theory — LangChain, LangGraph, LlamaIndex Deep Comparison

**LangChain** — composable pipeline library

```
Document  →  Loader  →  Splitter  →  Embedder  →  VectorStore  →  Retriever
                                                                        ↓
User Query  →  Prompt Template  →  LLM  →  Output Parser  →  Response
```

Core abstraction: **LCEL (LangChain Expression Language)**
```python
chain = retriever | prompt | llm | output_parser
result = chain.invoke({"query": "Is my AC under warranty?"})
```

**LangGraph** — stateful graph-based workflow engine

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict

class ClaimState(TypedDict):      # your state schema
    claim_id: str
    product: str
    status: str
    fraud_score: float
    eligible: bool | None
    evidence: list[str]

graph = StateGraph(ClaimState)
graph.add_node("validate", validate_claim)
graph.add_node("check_eligibility", check_eligibility)
graph.add_node("score_fraud", score_fraud)
graph.add_node("decide", make_decision)
graph.add_edge("validate", "check_eligibility")
graph.add_edge("check_eligibility", "score_fraud")
graph.add_conditional_edges("score_fraud", route_by_fraud_score)
```

**LlamaIndex** — document intelligence and structured data querying

Best for: ingesting diverse document formats (PDF, DOCX, HTML, tables), building knowledge bases with metadata filtering, querying structured + unstructured data together.

### WAMS Technology Stack Decision — Document This

```
wams-rag-service:
  LangChain LCEL     → warranty clause RAG pipeline
  LangChain loaders  → PDF ingestion (PyPDFLoader)
  ChromaDB           → vector store for embeddings
  sentence-transformers → local embedding model (cost saving)
  FastAPI            → REST API for Java ClaimsService to call

wams-agent-service:
  LangGraph          → claim processing state machine
  LangChain          → RAG within eligibility node
  PostgreSQL         → long-term memory (claim history)
  FastAPI            → REST API

wams-graphrag-service:
  Neo4j              → knowledge graph
  LangChain Neo4j    → graph + vector hybrid retrieval
  ChromaDB           → vector side of hybrid
  FastAPI            → REST API

wams-mcp-server:
  MCP Python SDK     → tool registration and execution
  FastAPI            → underlying HTTP server
  All tools read-only, each call audit-logged
```

---

## MON 25 MAY — Self-Study: Ed Core Wk2 Structured Output (1h)

### Theory — Pydantic Structured Output (Java Records Equivalent)

Pydantic is Python's type system for data validation — your Java Records/POJOs equivalent:

```python
from pydantic import BaseModel, Field
from typing import Literal
import anthropic, json

# WAMS domain models — equivalent to Java @Record or @Entity
class WarrantyEligibilityResponse(BaseModel):
    eligible: bool = Field(description="Is the claim eligible?")
    reason: str = Field(description="Clear explanation of decision")
    clause_ref: str = Field(description="Warranty clause number supporting decision")
    confidence: float = Field(ge=0.0, le=1.0, description="Confidence score 0-1")
    requires_human_review: bool = Field(description="Should ops team review this?")
    estimated_repair_cost_inr: int | None = Field(default=None)

class ClaimStatus(BaseModel):
    claim_id: str
    customer_name: str
    product: str
    eligibility: WarrantyEligibilityResponse

def get_structured_eligibility(claim_data: dict) -> ClaimStatus:
    client = anthropic.Anthropic()

    schema = WarrantyEligibilityResponse.model_json_schema()

    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        system=f"""You are a WAMS warranty eligibility expert.
Always respond with valid JSON matching this exact schema:
{json.dumps(schema, indent=2)}
No explanation outside the JSON.""",
        messages=[{
            "role": "user",
            "content": f"Assess warranty eligibility: {json.dumps(claim_data)}"
        }]
    )

    raw = response.content[0].text
    # Parse and validate with Pydantic
    eligibility = WarrantyEligibilityResponse.model_validate_json(raw)
    return ClaimStatus(
        claim_id=claim_data["claim_id"],
        customer_name=claim_data["customer"],
        product=claim_data["product"],
        eligibility=eligibility
    )

# Test
claim = {
    "claim_id": "CLM-2026-001",
    "customer": "Rajesh Kumar",
    "product": "Samsung 1.5 Ton Split AC",
    "purchase_date": "2024-10-15",
    "issue": "Compressor failure",
    "months_since_purchase": 19
}
result = get_structured_eligibility(claim)
print(result.model_dump_json(indent=2))
```

**Java mental model:**
```
Pydantic BaseModel  ==  Java @Record / @Data (Lombok)
.model_validate_json()  ==  ObjectMapper.readValue()
.model_dump_json()      ==  ObjectMapper.writeValueAsString()
Field(ge=0, le=1)       ==  @Min(0) @Max(1) Bean Validation
```

---

## TUE 26 MAY — Sasmita M1: Responsible AI (1.5h)

### Theory — Ethical and Responsible AI in Agentic Systems

**Key responsible AI principles for agentic systems:**

1. **Transparency** — the agent must be able to explain *why* it made a decision. In WAMS: "Your claim was rejected because Clause 3.1 excludes gas leakage after 12 months — your product is 18 months old."

2. **Fairness** — agent decisions must not discriminate based on location, language, or demographic. WAMS risk: does the fraud scoring model penalise rural PIN codes unfairly?

3. **Human oversight** — high-stakes decisions (large claim amounts, borderline fraud scores) must have human approval gates. Never fully autonomous for consequential outcomes.

4. **Auditability** — every agent action must be logged with: timestamp, agent version, input, output, confidence, human override status.

5. **Least privilege** — agents should have access only to what they need. The eligibility agent should not be able to update the customer's personal details.

6. **Data minimisation** — do not pass unnecessary personal data to LLMs. Strip Aadhaar numbers, phone numbers before sending to external LLM APIs.

### WAMS Responsible AI Checklist — Build This Document

```markdown
# WAMS AI Responsible AI Checklist

## Data Privacy
- [ ] No Aadhaar/PAN numbers sent to LLM APIs
- [ ] Customer names anonymised in Langfuse traces
- [ ] Phone numbers masked in logs (show only last 4 digits)

## Fairness
- [ ] Fraud scoring model tested for regional bias
- [ ] Tamil/Kannada/Telugu queries treated equally to English
- [ ] Rural PIN codes not penalised in fraud scoring

## Auditability
- [ ] Every claim decision logged: timestamp, agent_version, input, output
- [ ] Human override recorded with approver ID
- [ ] Langfuse trace_id linked to WAMS claim_id

## Explainability
- [ ] Every rejection includes clause reference
- [ ] Every approval includes warranty coverage basis
- [ ] Provider recommendations include reasoning path

## Oversight
- [ ] fraud_score > 0.6 → ALWAYS human approval
- [ ] claim_amount > ₹25,000 → ALWAYS human approval
- [ ] First claim for new product type → HITL review
```

---

## TUE 26 MAY — Self-Study: Ed Core Wk2 Chatbot (1h)

### Lab Practice — WAMS Customer Support Chatbot

**File:** `wams_support_chatbot.py`

```python
import anthropic

client = anthropic.Anthropic()

SYSTEM = """You are a WAMS customer support agent for home appliances in India.
You help customers with:
1. Checking warranty status
2. Understanding AMC (Annual Maintenance Contract) options
3. Finding nearest service providers
4. Filing warranty claims

Rules:
- Always be polite and empathetic
- If you cannot confirm warranty status without the serial number, ask for it
- Support English, Tamil (transliterated), and Hindi
- Never promise outcomes you cannot guarantee
- Always give a reference number format: WAMS-YYYY-XXXXX

You do NOT have access to live WAMS database. Tell customers you will escalate to backend systems."""

def chat_with_customer():
    history = []
    print("WAMS Customer Support (type 'quit' to exit)\n")

    # Simulate real WAMS customer scenarios
    test_inputs = [
        "Hi, my AC is not working properly, I bought it 8 months ago",
        "It's a Samsung 1.5 ton split AC, model AR18BYNZABE",
        "The serial number is SA2024KA123456",
        "Yes please, I want to file a warranty claim",
    ]

    for user_input in test_inputs:
        print(f"Customer: {user_input}")
        history.append({"role": "user", "content": user_input})

        response = client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=512,
            system=SYSTEM,
            messages=history
        )

        assistant_msg = response.content[0].text
        history.append({"role": "assistant", "content": assistant_msg})
        print(f"WAMS Agent: {assistant_msg}\n")

if __name__ == "__main__":
    chat_with_customer()
```

**What to observe and note:**
1. How does the LLM maintain context across turns? (this is what LangGraph memory replaces for complex flows)
2. What happens if the customer says "Compressor paneer karuvaadu" (Tamil colloquial)? Test it.
3. Note the stateless nature — each call passes full history. This is why we need vector DB for long-term memory.

---

## WED 27 MAY — Sasmita M2: Architecture Patterns (1.5h)

### Theory — The Three Core Agent Architecture Patterns

**Pattern 1: Router**
```
User Request → Router Agent → decides which sub-agent handles it
                            ├── Warranty FAQ Agent
                            ├── Claim Filing Agent
                            └── AMC Renewal Agent
```
Best for: customer-facing systems where request type determines handling. WAMS Customer Support uses this.

**Pattern 2: Planner-Executor**
```
Goal → Planner Agent → creates step-by-step plan
                     → Executor Agent runs each step
                     → evaluates result → re-plans if needed
```
Best for: complex, multi-step tasks where steps are not fixed in advance. WAMS AMC renewal campaign uses this.

**Pattern 3: Supervisor-Worker**
```
Task → Supervisor Agent → decomposes into parallel sub-tasks
                        → spawns Worker Agents
                        → aggregates worker results
                        → makes final decision
```
Best for: parallel processing, claim pipeline. **WAMS Claim Processing uses this.**

```
WAMS Supervisor-Worker Claim Pipeline:

ClaimSupervisor
├── Worker 1: DocumentIntelligenceAgent  (parse bill, extract serial, purchase date)
├── Worker 2: EligibilityAgent           (RAG over warranty clauses)
├── Worker 3: FraudScoringAgent          (anomaly detection)
└── Worker 4: DecisionAgent              (aggregate → approve/reject/HITL)
```

**Design Tradeoffs — fill this table in your notes:**

| Concern | Router | Planner-Executor | Supervisor-Worker |
|---------|--------|-----------------|-------------------|
| Latency | Low (one hop) | High (sequential planning) | Medium (parallel workers) |
| Cost | Low | High (multiple LLM calls) | Medium |
| Reliability | Simple = reliable | Complex = more failure points | Medium |
| WAMS fit | Customer FAQ | AMC campaign | Claim processing |

**ReAct Pattern (Reason + Act)**

```
Thought: I need to check if the compressor is covered after 19 months
Action: search_warranty_db(product="Samsung AC", component="compressor")
Observation: Compressor covered 5 years from purchase date
Thought: 19 months < 60 months, so eligible
Action: approve_claim(claim_id="CLM-001", clause="3.1")
```

---

## WED 27 MAY — Self-Study: WAMS Architecture Diagram (1h)

### Practice — Draw Your WAMS AI Architecture

Create this diagram in your notes or draw.io:

```
┌─────────────────────────────────────────────────────────────────┐
│                    WAMS Architecture                             │
│                                                                  │
│  ┌──────────────┐      REST/gRPC      ┌───────────────────────┐│
│  │ Java Spring  │ ─────────────────── │ Python AI Services    ││
│  │ Boot 3.5     │                     │                       ││
│  │              │ → POST /process-    │ wams-agent-service    ││
│  │ ClaimsService│   claim             │ (LangGraph workflow)  ││
│  │              │ ← {status, reason,  │                       ││
│  │              │   clause_ref}       │ wams-rag-service      ││
│  │ ProviderSvc  │ → POST /find-       │ (LangChain + Chroma)  ││
│  │              │   coverage          │                       ││
│  │              │                     │ wams-graphrag-service ││
│  │ AMCService   │ → POST /recommend-  │ (Neo4j + hybrid)      ││
│  │              │   amc               │                       ││
│  └──────────────┘                     │ wams-mcp-server       ││
│                                       │ (4 read-only tools)   ││
│  ┌──────────────┐                     └───────────────────────┘│
│  │  PostgreSQL  │ ← Java writes                                 │
│  │  (WAMS DB)   │ ← Python reads (via views only)              │
│  └──────────────┘                                               │
│                                                                  │
│  ┌──────────────┐      ┌──────────────┐                        │
│  │   Neo4j      │      │  ChromaDB    │  AI data stores        │
│  │   Aura       │      │  (vectors)   │                        │
│  └──────────────┘      └──────────────┘                        │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Langfuse (AI Observability) — traces all Python agents  │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**Write this ADR entry:**
```
ADR-001: WAMS Polyglot Architecture Decision
Date: 23 May 2026
Status: Accepted

Decision: Python for AI services, Java for business logic.

Rationale:
- LangGraph, LangChain, LlamaIndex have no production-grade Java equivalent
- Python AI services called via REST from Java Spring Boot services
- Java remains authoritative for: transactions, domain models, PostgreSQL writes
- Python has read-only access to WAMS PostgreSQL (via views only)

Communication: REST (primary), gRPC (where latency critical)
```

---

## THU 28 MAY — Weekend Lab 1 (3h): Python Environment + WAMS RAG Prototype

### Infrastructure to Set Up

**Step 1: Install uv and create project (30 min)**

```bash
# Install uv (Python package manager — much faster than pip)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create wams-ai workspace
mkdir ~/wams-ai && cd ~/wams-ai

# Create first service project
uv init wams-rag-service
cd wams-rag-service

# Add all dependencies at once
uv add fastapi uvicorn pydantic anthropic langchain langchain-anthropic \
       langchain-community chromadb sentence-transformers pypdf python-dotenv

# Create .env file
echo "ANTHROPIC_API_KEY=your_key_here" > .env
```

**Step 2: Project structure (10 min)**

```
wams-rag-service/
├── .env
├── pyproject.toml        (created by uv)
├── main.py               (FastAPI app)
├── rag/
│   ├── __init__.py
│   ├── loader.py         (PDF ingestion)
│   ├── embedder.py       (ChromaDB vector store)
│   └── chain.py          (LCEL retrieval chain)
├── models/
│   └── schemas.py        (Pydantic models)
├── data/
│   └── warranty_docs/    (put PDFs here)
└── Dockerfile
```

**Step 3: Pydantic schemas (15 min)**

```python
# models/schemas.py
from pydantic import BaseModel, Field
from typing import Optional

class WarrantyQueryRequest(BaseModel):
    query: str = Field(description="Customer's warranty question")
    product_category: Optional[str] = Field(default=None)
    region: Optional[str] = Field(default=None)

class WarrantyQueryResponse(BaseModel):
    answer: str
    eligible: Optional[bool] = None
    clause_ref: str = Field(description="Warranty clause supporting the answer")
    warranty_doc_page: Optional[int] = None
    confidence: float = Field(ge=0.0, le=1.0)
    source_snippet: str = Field(description="Exact text from warranty doc")
```

**Step 4: Warranty document loader (20 min)**

```python
# rag/loader.py
from langchain_community.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from pathlib import Path

def load_warranty_docs(docs_dir: str = "data/warranty_docs") -> list:
    """Load all PDFs from warranty_docs directory."""
    docs = []
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=500,      # ~2-3 warranty clauses per chunk
        chunk_overlap=50,    # overlap to avoid cutting mid-clause
        separators=["\n\n", "\n", ".", " "]
    )

    for pdf_path in Path(docs_dir).glob("*.pdf"):
        loader = PyPDFLoader(str(pdf_path))
        pages = loader.load()
        chunks = splitter.split_documents(pages)
        # Add source metadata
        for chunk in chunks:
            chunk.metadata["source_file"] = pdf_path.name
        docs.extend(chunks)
        print(f"Loaded {len(chunks)} chunks from {pdf_path.name}")

    return docs

# TEST DATA: If you don't have real PDFs yet, create synthetic warranty text
SAMPLE_WARRANTY_TEXT = """
SAMSUNG HOME APPLIANCES WARRANTY TERMS — INDIA

Clause 1: Scope of Coverage
This warranty covers manufacturing defects in materials and workmanship
under normal use conditions in India.

Clause 2: Warranty Period
2.1 Air Conditioners:
  - Compressor: 5 years from original purchase date
  - PCB and electrical components: 1 year from purchase date
  - Gas/refrigerant: 1 year (considered consumable after)
2.2 Washing Machines:
  - Motor: 2 years from purchase date
  - Parts and labour: 1 year from purchase date

Clause 3: Exclusions
3.1 Physical damage caused by misuse, neglect, or accident
3.2 Damage from voltage fluctuations without proper stabilizer
3.3 Consumable items including gas/refrigerant after warranty period
3.4 Service by unauthorized technicians

Clause 4: Regional Coverage
4.1 This warranty is valid only for products purchased in India
4.2 Coverage is applicable in all states and union territories
4.3 Service availability: Tamil Nadu, Karnataka, Maharashtra, Andhra Pradesh,
    Telangana, Kerala, Gujarat, Rajasthan, Delhi NCR, West Bengal

Clause 5: Claim Process
5.1 Customer must present original purchase invoice
5.2 Serial number must match invoice
5.3 Claim must be filed within warranty period
"""
```

**Step 5: ChromaDB embedder (20 min)**

```python
# rag/embedder.py
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain.schema import Document

# Use local embedding model — no API cost, works offline
EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L6-v2"  # 80MB, fast

def create_vector_store(documents: list[Document], persist_dir: str = "data/chroma_db") -> Chroma:
    embeddings = HuggingFaceEmbeddings(model_name=EMBEDDING_MODEL)
    vectorstore = Chroma.from_documents(
        documents=documents,
        embedding=embeddings,
        persist_directory=persist_dir
    )
    print(f"Created vector store with {vectorstore._collection.count()} chunks")
    return vectorstore

def load_vector_store(persist_dir: str = "data/chroma_db") -> Chroma:
    embeddings = HuggingFaceEmbeddings(model_name=EMBEDDING_MODEL)
    return Chroma(persist_directory=persist_dir, embedding_function=embeddings)
```

**Step 6: LCEL RAG chain (20 min)**

```python
# rag/chain.py
from langchain_anthropic import ChatAnthropic
from langchain.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
from langchain_community.vectorstores import Chroma
from models.schemas import WarrantyQueryResponse
import json

PROMPT = ChatPromptTemplate.from_template("""
You are a WAMS warranty eligibility expert. Use ONLY the warranty clauses below to answer.

WARRANTY CLAUSES:
{context}

CUSTOMER QUESTION: {question}

Respond in JSON matching exactly:
{{
  "answer": "clear explanation",
  "eligible": true or false or null,
  "clause_ref": "clause number e.g. Clause 2.1",
  "warranty_doc_page": page number or null,
  "confidence": 0.0 to 1.0,
  "source_snippet": "exact quote from warranty text"
}}
""")

def build_rag_chain(vectorstore: Chroma):
    retriever = vectorstore.as_retriever(
        search_type="similarity",
        search_kwargs={"k": 4}  # retrieve top 4 most relevant chunks
    )
    llm = ChatAnthropic(model="claude-sonnet-4-20250514", max_tokens=1024)

    def format_docs(docs):
        return "\n\n".join(
            f"[Page {d.metadata.get('page', '?')} | {d.metadata.get('source_file', 'unknown')}]\n{d.page_content}"
            for d in docs
        )

    chain = (
        {"context": retriever | format_docs, "question": RunnablePassthrough()}
        | PROMPT
        | llm
        | StrOutputParser()
    )
    return chain, retriever
```

**Step 7: FastAPI app (20 min)**

```python
# main.py
from fastapi import FastAPI, HTTPException
from models.schemas import WarrantyQueryRequest, WarrantyQueryResponse
from rag.loader import load_warranty_docs, SAMPLE_WARRANTY_TEXT
from rag.embedder import create_vector_store, load_vector_store
from rag.chain import build_rag_chain
from langchain.schema import Document
import json, os
from pathlib import Path

app = FastAPI(title="WAMS RAG Service", version="1.0.0")

vectorstore = None
rag_chain = None
retriever = None

@app.on_event("startup")
async def startup():
    global vectorstore, rag_chain, retriever
    chroma_dir = "data/chroma_db"

    if Path(chroma_dir).exists():
        vectorstore = load_vector_store(chroma_dir)
    else:
        # Use sample data if no PDFs available
        docs = [Document(page_content=SAMPLE_WARRANTY_TEXT,
                         metadata={"source_file": "samsung_warranty_sample.txt", "page": 1})]
        # Split it manually for demo
        from langchain.text_splitter import RecursiveCharacterTextSplitter
        splitter = RecursiveCharacterTextSplitter(chunk_size=400, chunk_overlap=40)
        chunks = splitter.create_documents([SAMPLE_WARRANTY_TEXT])
        vectorstore = create_vector_store(chunks, chroma_dir)

    rag_chain, retriever = build_rag_chain(vectorstore)
    print("WAMS RAG Service ready")

@app.get("/health")
def health(): return {"status": "ok", "service": "wams-rag-service"}

@app.post("/query", response_model=WarrantyQueryResponse)
async def query_warranty(request: WarrantyQueryRequest):
    try:
        result = rag_chain.invoke(request.query)
        parsed = json.loads(result)
        return WarrantyQueryResponse(**parsed)
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/debug/retrieve")
async def debug_retrieve(request: WarrantyQueryRequest):
    """Debug endpoint — see raw retrieved chunks"""
    docs = retriever.invoke(request.query)
    return [{"content": d.page_content, "metadata": d.metadata} for d in docs]
```

**Step 8: Test it (25 min)**

```bash
# Start the service
uv run uvicorn main:app --reload --port 8001

# Test health
curl http://localhost:8001/health

# Test warranty query
curl -X POST http://localhost:8001/query \
  -H "Content-Type: application/json" \
  -d '{"query": "Is the compressor of my Samsung AC covered after 19 months?"}'

# Test debug retrieval — see which chunks were retrieved
curl -X POST http://localhost:8001/debug/retrieve \
  -H "Content-Type: application/json" \
  -d '{"query": "gas leakage warranty coverage"}'
```

**Expected response:**
```json
{
  "answer": "Yes, the compressor is covered. Samsung provides 5-year compressor warranty. 19 months is well within this period.",
  "eligible": true,
  "clause_ref": "Clause 2.1",
  "warranty_doc_page": 1,
  "confidence": 0.92,
  "source_snippet": "Compressor: 5 years from original purchase date"
}
```

**Step 9: Dockerfile (10 min)**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Install uv
RUN pip install uv --no-cache-dir

COPY pyproject.toml .
RUN uv sync --no-dev

COPY . .

EXPOSE 8001
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8001"]
```

```yaml
# docker-compose.yml (add to existing WAMS compose)
services:
  wams-rag-service:
    build: ./wams-rag-service
    ports:
      - "8001:8001"
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
    volumes:
      - ./wams-rag-service/data:/app/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8001/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### Test Data for Saturday Lab

Run these 10 queries and record pass/fail:

| # | Query | Expected |
|---|-------|----------|
| 1 | "Is my Samsung AC compressor covered after 19 months?" | eligible: true, Clause 2.1 |
| 2 | "Is gas leakage covered after 14 months?" | eligible: false, Clause 3.3 |
| 3 | "AC damaged by power surge, is it covered?" | eligible: false, Clause 3.2 |
| 4 | "Washing machine motor issue after 18 months?" | eligible: false, Clause 2.2 |
| 5 | "Washing machine motor issue after 6 months?" | eligible: true, Clause 2.2 |
| 6 | "Is my product covered in Tamil Nadu?" | eligible: true, Clause 4.2 |
| 7 | "Can I claim if unauthorized technician repaired it?" | eligible: false, Clause 3.4 |
| 8 | "Do I need to show purchase invoice?" | N/A eligibility, Clause 5.1 |
| 9 | "AC PCB failure after 8 months?" | eligible: true, Clause 2.1 |
| 10 | "AC PCB failure after 18 months?" | eligible: false, Clause 2.1 |

**Target: 8/10 correct answers → your RAG is working**

---

## FRI 29 MAY — Weekend Lab 2 (3h): Neo4j WAMS Knowledge Graph

### Infrastructure

- Account: Neo4j Aura Free → https://console.neo4j.io
- Create free instance, get connection URI + password
- Python driver: `uv add neo4j` in wams-graphrag-service project

### Libraries Used

```
neo4j          → Python driver for Neo4j Aura
py2neo         → higher-level OGM (Object Graph Mapper)
```

### WAMS Graph Schema

```
Nodes:
  (Customer {id, name, phone, region, language})
  (Device {serial_number, model, category, brand, purchase_date})
  (Warranty {id, type, start_date, end_date, status})
  (WarrantyClause {id, clause_ref, text, coverage_type})
  (ServiceProvider {id, name, city, state, skills[], languages[], rating})
  (Region {name, state, pin_code_range})

Relationships:
  (Customer)-[:OWNS]->(Device)
  (Device)-[:COVERED_BY]->(Warranty)
  (Warranty)-[:GOVERNED_BY]->(WarrantyClause)
  (WarrantyClause)-[:APPLICABLE_IN]->(Region)
  (ServiceProvider)-[:SERVES]->(Region)
  (ServiceProvider)-[:HAS_SKILL]->(skill:string)
```

### Lab Script

```python
# neo4j_seed_wams.py
from neo4j import GraphDatabase
import os

URI = os.getenv("NEO4J_URI")        # from Aura console
AUTH = (os.getenv("NEO4J_USER"), os.getenv("NEO4J_PASSWORD"))

driver = GraphDatabase.driver(URI, auth=AUTH)

def clear_db(session):
    session.run("MATCH (n) DETACH DELETE n")
    print("Database cleared")

def create_constraints(session):
    session.run("CREATE CONSTRAINT IF NOT EXISTS FOR (d:Device) REQUIRE d.serial_number IS UNIQUE")
    session.run("CREATE CONSTRAINT IF NOT EXISTS FOR (c:Customer) REQUIRE c.id IS UNIQUE")
    session.run("CREATE CONSTRAINT IF NOT EXISTS FOR (w:Warranty) REQUIRE w.id IS UNIQUE")
    print("Constraints created")

def seed_customers(session):
    customers = [
        {"id":"C001","name":"Rajesh Kumar","phone":"98765xxxxx","region":"Chennai","language":"Tamil"},
        {"id":"C002","name":"Priya Sharma","phone":"87654xxxxx","region":"Bangalore","language":"Kannada"},
        {"id":"C003","name":"Suresh Nair","phone":"76543xxxxx","region":"Mumbai","language":"Marathi"},
        {"id":"C004","name":"Anitha Reddy","phone":"65432xxxxx","region":"Hyderabad","language":"Telugu"},
        {"id":"C005","name":"Mohammed Ali","phone":"54321xxxxx","region":"Chennai","language":"Tamil"},
    ]
    for c in customers:
        session.run("MERGE (c:Customer {id:$id}) SET c += $props",
                    id=c["id"], props=c)
    print(f"Created {len(customers)} customers")

def seed_devices_and_warranties(session):
    devices = [
        {"serial":"SA2024KA001","model":"Samsung AR18BYNZABE","brand":"Samsung",
         "category":"AC","purchase_date":"2024-10-15","customer_id":"C001"},
        {"serial":"LG2025MH001","model":"LG FHM1408BDL","brand":"LG",
         "category":"WM","purchase_date":"2025-01-20","customer_id":"C002"},
        {"serial":"VL2023TN001","model":"Voltas 185 DZA","brand":"Voltas",
         "category":"AC","purchase_date":"2023-06-01","customer_id":"C003"},
        {"serial":"DK2024KA002","model":"Daikin FTKF50TV","brand":"Daikin",
         "category":"AC","purchase_date":"2024-03-10","customer_id":"C004"},
        {"serial":"WP2025TN001","model":"Whirlpool 360 BF","brand":"Whirlpool",
         "category":"WM","purchase_date":"2025-02-28","customer_id":"C005"},
    ]
    for d in devices:
        session.run("""
            MERGE (dev:Device {serial_number: $serial})
            SET dev.model=$model, dev.brand=$brand, dev.category=$category,
                dev.purchase_date=$purchase_date
            WITH dev
            MATCH (c:Customer {id: $customer_id})
            MERGE (c)-[:OWNS]->(dev)
        """, **d)
    print(f"Created {len(devices)} devices")

def seed_warranty_clauses(session):
    clauses = [
        {"id":"WC001","ref":"Clause 2.1a","text":"AC Compressor covered 5 years from purchase","coverage":"Compressor"},
        {"id":"WC002","ref":"Clause 2.1b","text":"AC PCB and electrical components covered 1 year","coverage":"PCB"},
        {"id":"WC003","ref":"Clause 2.1c","text":"Gas/refrigerant covered 1 year only (consumable after)","coverage":"Gas"},
        {"id":"WC004","ref":"Clause 2.2a","text":"Washing machine motor covered 2 years","coverage":"Motor"},
        {"id":"WC005","ref":"Clause 2.2b","text":"WM parts and labour covered 1 year","coverage":"Parts"},
        {"id":"WC006","ref":"Clause 3.1","text":"Physical damage from misuse excluded","coverage":"Exclusion"},
        {"id":"WC007","ref":"Clause 3.2","text":"Voltage fluctuation damage excluded","coverage":"Exclusion"},
        {"id":"WC008","ref":"Clause 4.1","text":"Valid only for products purchased in India","coverage":"Geo"},
    ]
    for c in clauses:
        session.run("MERGE (wc:WarrantyClause {id:$id}) SET wc += $props",
                    id=c["id"], props=c)
    print(f"Created {len(clauses)} warranty clauses")

def seed_service_providers(session):
    providers = [
        {"id":"SP001","name":"TechServ Chennai","city":"Chennai","state":"Tamil Nadu",
         "skills":["AC","WM"],"languages":["Tamil","English"],"rating":4.5},
        {"id":"SP002","name":"CoolAir Bangalore","city":"Bangalore","state":"Karnataka",
         "skills":["AC"],"languages":["Kannada","English"],"rating":4.2},
        {"id":"SP003","name":"AppliFix Mumbai","city":"Mumbai","state":"Maharashtra",
         "skills":["AC","WM","REF"],"languages":["Marathi","Hindi","English"],"rating":4.7},
        {"id":"SP004","name":"Hyderabad Home Care","city":"Hyderabad","state":"Telangana",
         "skills":["AC","WM"],"languages":["Telugu","Hindi","English"],"rating":4.3},
        {"id":"SP005","name":"CoolBreeze Chennai","city":"Chennai","state":"Tamil Nadu",
         "skills":["AC"],"languages":["Tamil","English"],"rating":4.0},
    ]
    for p in providers:
        session.run("MERGE (sp:ServiceProvider {id:$id}) SET sp += $props",
                    id=p["id"], props=p)
    print(f"Created {len(providers)} service providers")

# Verification queries
VERIFICATION_QUERIES = [
    ("Find all customers with their devices",
     "MATCH (c:Customer)-[:OWNS]->(d:Device) RETURN c.name, d.model, d.serial_number"),

    ("Find Samsung AC owners",
     "MATCH (c:Customer)-[:OWNS]->(d:Device {brand:'Samsung', category:'AC'}) RETURN c.name, d.serial_number"),

    ("Find Tamil-speaking service providers for AC in Chennai",
     "MATCH (sp:ServiceProvider) WHERE 'AC' IN sp.skills AND 'Tamil' IN sp.languages AND sp.city='Chennai' RETURN sp.name, sp.rating ORDER BY sp.rating DESC"),

    ("Multi-hop: Customer C001 device + applicable warranty",
     "MATCH (c:Customer {id:'C001'})-[:OWNS]->(d:Device) RETURN c.name, d.model, d.purchase_date"),
]

if __name__ == "__main__":
    with driver.session() as session:
        clear_db(session)
        create_constraints(session)
        seed_customers(session)
        seed_devices_and_warranties(session)
        seed_warranty_clauses(session)
        seed_service_providers(session)

        print("\n--- VERIFICATION QUERIES ---")
        for desc, query in VERIFICATION_QUERIES:
            print(f"\n{desc}:")
            result = session.run(query)
            for record in result:
                print(f"  {dict(record)}")

    driver.close()
    print("\nNeo4j WAMS graph seeded successfully!")
```

**Run:**
```bash
export NEO4J_URI="neo4j+s://xxxxx.databases.neo4j.io"
export NEO4J_USER="neo4j"
export NEO4J_PASSWORD="your_password"

python neo4j_seed_wams.py
```

**Then open Neo4j Browser** (console.neo4j.io → Open) and run:
```cypher
// Visualise the whole graph
MATCH (n)-[r]->(m) RETURN n, r, m LIMIT 50

// Count all node types
MATCH (n) RETURN labels(n) as type, count(n) as count
```

**Target for Friday:** 20 nodes created, all 4 verification queries returning correct data.

---

## Week 1 Checklist — Complete Before Saturday 30 May

### Theory (Sasmita + Self-Study)
- [ ] M1: Agentic AI vs AI Agent — can explain difference in 2 sentences
- [ ] M1: HITL triggers for WAMS claim processing documented
- [ ] M1: LangChain vs LangGraph vs LlamaIndex — when to use which
- [ ] M1: Responsible AI checklist for WAMS started
- [ ] M2: 3 architecture patterns — can draw each on whiteboard
- [ ] M2: WAMS claim pipeline mapped to supervisor-worker pattern
- [ ] ReAct pattern — understand Reason + Act loop

### Practical (Self-Study)
- [ ] `warranty_eligibility_prompt.py` running → 3 test claims processed
- [ ] `Pydantic WarrantyEligibilityResponse` model working
- [ ] `wams_support_chatbot.py` — 4 turn conversation working
- [ ] WAMS architecture diagram drawn and saved
- [ ] ADR-001 written in WAMS repo

### Weekend Labs
- [ ] Python env: uv + all dependencies installed
- [ ] `wams-rag-service` FastAPI running on port 8001
- [ ] `/health` endpoint returns 200
- [ ] `/query` returns structured `WarrantyQueryResponse`
- [ ] 8/10 test queries answered correctly
- [ ] Docker container builds and runs
- [ ] Neo4j Aura account created
- [ ] WAMS graph seeded: 5 customers, 5 devices, 8 clauses, 5 providers
- [ ] All 4 verification Cypher queries pass

---

## Week 2 Preview (26 May – 1 Jun)

**Sasmita:** M2 Architecture complete (reflection, ReAct) → M3 LangChain LCEL (data ingestion, embeddings, vector DBs, structured output, reliability)

**Self-study:** Ed Donner Core Wk5 (RAG pipeline in depth — directly feeds M3)

**Weekend Lab:**
- SAT: Upgrade wams-rag-service with query rewriting + reranker
- SUN: Neo4j 50-node graph + multi-hop Cypher verification

**Key deliverable:** wams-rag-service fully working with citation output, Docker deployed, called from Java ClaimsService via REST.
