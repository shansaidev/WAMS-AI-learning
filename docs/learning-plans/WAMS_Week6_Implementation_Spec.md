# WAMS Week 6 — Implementation Specification
## 29 Jun–05 Jul 2026 · Safety Guardrails + Langfuse Observability + wams-sql-agent

> **Purpose:** Engineering blueprint for Week 6.
> Harden all existing WAMS services with input/output guardrails.
> Add Langfuse observability across all 4 AI services.
> Build `wams-sql-agent` (Text-to-SQL with schema injection + approval gate).

---

## Document Conventions

```
✅ DONE         — implemented and verified
🔨 IN PROGRESS  — started, not yet verified
🔴 NOT STARTED  — not touched yet
⚠️  BLOCKED      — waiting on dependency
```

---

## Week 6 Deliverables — High Level

| # | Deliverable | Type | Target Day | Status |
|---|-------------|------|------------|--------|
| D1 | `guardrails/input_sanitizer.py` — Pydantic validators + injection blocking | Python | Mon 29 Jun | 🔴 |
| D2 | Guardrails applied to wams-agent-service + wams-mcp-server | Python | Mon 29 Jun | 🔴 |
| D3 | `guardrails/output_validator.py` — safe fallback on LLM schema failure | Python | Tue 30 Jun | 🔴 |
| D4 | PostgreSQL views: `claims_summary_v`, `provider_performance_v`, `amc_renewals_v` | SQL | Tue 30 Jun | 🔴 |
| D5 | Langfuse SDK in wams-rag-service — trace + spans + scores | Python | Wed 01 Jul | 🔴 |
| D6 | Langfuse SDK in wams-agent-service — trace per claim, span per node | Python | Wed 01 Jul | 🔴 |
| D7 | `wams-sql-agent` project scaffold (FastAPI + asyncpg + LangChain) | Python | Thu 02 Jul | 🔴 |
| D8 | `sql_agent/generator.py` — schema injection + Claude Sonnet SQL gen | Python | Thu 02 Jul | 🔴 |
| D9 | `sql_agent/validator.py` — SELECT-only + allowlist + LIMIT check | Python | Thu 02 Jul | 🔴 |
| D10 | FastAPI: `POST /ask` (generate) + `POST /approve` (execute) + `GET /health` | Python | Sat 04 Jul | 🔴 |
| D11 | Docker + docker-compose for wams-sql-agent on port 8005 | DevOps | Sat 04 Jul | 🔴 |
| D12 | 10 test questions pass (incl. 2 blocked injection attempts) | Test | Sat 04 Jul | 🔴 |
| D13 | Langfuse dashboard: traces visible for wams-rag + wams-agent | Observability | Sun 05 Jul | 🔴 |
| D14 | Langfuse: citation_present + confidence scores on RAG traces | Observability | Sun 05 Jul | 🔴 |

---

## C4 Level 2 — Container Diagram (Week 6 — full 5-service stack)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        C4 Level 2: Full WAMS AI Stack                        │
└──────────────────────────────────────────────────────────────────────────────┘

  Java Layer (Spring Boot 3.5)
   ├── ClaimsService    :8081 ──→ wams-agent-service   :8002
   ├── ProviderService  :8083 ──→ wams-graphrag-service :8003
   └── CustomerService  :8082

  Python AI Layer (all with Langfuse instrumentation)
   ├── wams-rag-service     :8001  [+ Langfuse traces]
   ├── wams-agent-service   :8002  [+ guardrails + Langfuse traces]
   ├── wams-graphrag-service :8003  [+ guardrails]
   ├── wams-mcp-server      :8004  [+ guardrails]
   └── wams-sql-agent       :8005  [NEW: NL→SQL + approval gate]

  Observability
   └── Langfuse Cloud         [traces all 4 AI services]

  Automation
   └── n8n                    [AMC renewal emails, ops alerts]

  Data Layer
   ├── PostgreSQL :5432       [+ 3 new read-only views]
   ├── ChromaDB   :local
   └── Neo4j Aura :cloud
```

---

## C4 Level 3 — Component: wams-sql-agent

```
┌────────────────────────────────────────────────────────────────────────────┐
│  wams-sql-agent  (FastAPI + LangChain + asyncpg)                            │
│                                                                              │
│  API Layer (main.py)                                                         │
│   POST /ask      → generate SQL from NL question                             │
│   POST /approve  → validate approval → execute SQL → log result             │
│   GET  /health                                                               │
│                                                                              │
│  SQL Generation (sql_agent/generator.py)                                     │
│   schema_injector  → ALLOWED_VIEWS schema as string → prepend to prompt      │
│   llm_generate     → Claude Sonnet → raw SQL string                         │
│                                                                              │
│  SQL Validation (sql_agent/validator.py)                                     │
│   step 1: starts with SELECT?                                                │
│   step 2: no forbidden keywords (INSERT/DROP/EXEC...)?                       │
│   step 3: only queries ALLOWED_VIEWS?                                        │
│   step 4: LIMIT clause present (max 1000)?                                   │
│                                                                              │
│  Approval Gate                                                               │
│   pending_requests: dict[request_id, {sql, question, requested_by}]         │
│   /ask returns {request_id, generated_sql} → frontend shows to ops user     │
│   /approve receives decision → if approved → execute via asyncpg            │
│                                                                              │
│  Audit (sql_agent/audit.py)                                                  │
│   wams_sql_audit_log table → question + sql + approved_by + result_rows     │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## C4 Level 4 — Code: Complete File Listing

### `guardrails/input_sanitizer.py` (shared across services)

```python
import re
from pydantic import BaseModel, Field, field_validator

INJECTION_PATTERNS = [
    r'ignore\s+(previous|above|all)\s+instructions',
    r'you\s+are\s+now\s+(a|an)',
    r'jailbreak',
    r'system\s+prompt',
    r'drop\s+table',
    r'delete\s+from',
    r'--\s*$',
    r'\/\*.*?\*\/',
    r'<script',
    r'SELECT\s+.*\s+FROM',   # SQL in natural language field
]
_PATTERN = re.compile('|'.join(INJECTION_PATTERNS), re.IGNORECASE | re.DOTALL)

def check_injection(value: str, field_name: str) -> str:
    if _PATTERN.search(value):
        raise ValueError(f"{field_name}: contains disallowed pattern. Use plain language.")
    return value

class SafeClaimRequest(BaseModel):
    claim_id: str = Field(pattern=r'^CLM-\d{4}-\d{6}$')
    customer_id: str = Field(pattern=r'^C\d{3,6}$')
    product_serial: str = Field(pattern=r'^[A-Z0-9]{8,20}$')
    claim_amount_inr: int = Field(gt=0, le=500_000)
    issue_description: str = Field(min_length=10, max_length=500)

    @field_validator('issue_description')
    @classmethod
    def no_injection(cls, v): return check_injection(v, 'issue_description')

class SafeSerialNumber(BaseModel):
    serial_number: str = Field(pattern=r'^[A-Z0-9\-]{8,20}$')

class SafeSQLRequest(BaseModel):
    question: str = Field(min_length=5, max_length=300)
    requested_by: str = Field(pattern=r'^OPS-\d{3,6}$')

    @field_validator('question')
    @classmethod
    def no_sql_or_injection(cls, v): return check_injection(v, 'question')
```

### `sql_agent/generator.py`

```python
from langchain_anthropic import ChatAnthropic

ALLOWED_VIEWS = {
    "claims_summary_v": [
        "claim_id VARCHAR", "customer_ref VARCHAR", "status VARCHAR",
        "filed_date DATE", "claim_amount_inr INTEGER",
        "device_category VARCHAR", "decision_reason TEXT",
    ],
    "provider_performance_v": [
        "name VARCHAR", "city VARCHAR", "state VARCHAR",
        "skills TEXT[]", "rating FLOAT",
        "total_claims_handled INTEGER", "avg_resolution_days FLOAT",
    ],
    "amc_renewals_v": [
        "amc_id VARCHAR", "customer_ref VARCHAR", "expiry_date DATE",
        "device_category VARCHAR", "days_to_expiry INTEGER",
    ],
}

_SCHEMA = "\n".join(
    f"VIEW {v}:\n" + "\n".join(f"  {c}" for c in cols)
    for v, cols in ALLOWED_VIEWS.items()
)

_SYSTEM = f"""You are a PostgreSQL expert for WAMS (Warranty and AMC Management System).
Generate read-only SQL queries using ONLY these views:

{_SCHEMA}

Rules:
- ALWAYS start with SELECT
- NEVER use INSERT, UPDATE, DELETE, DROP, ALTER, EXEC, TRUNCATE
- ALWAYS include LIMIT 1000 or less
- Query ONLY the views listed above
- Use standard PostgreSQL syntax

Respond with ONLY the SQL query. No explanation. No markdown. No semicolons needed."""

async def generate_sql(question: str) -> str:
    llm = ChatAnthropic(model="claude-sonnet-4-20250514", max_tokens=512)
    response = await llm.ainvoke([
        {"role": "system", "content": _SYSTEM},
        {"role": "user", "content": question}
    ])
    return response.content.strip().rstrip(";")
```

### `sql_agent/validator.py`

```python
import re

FORBIDDEN = re.compile(
    r'\b(INSERT|UPDATE|DELETE|DROP|ALTER|EXEC|EXECUTE|TRUNCATE|CREATE|GRANT|REVOKE)\b',
    re.IGNORECASE
)
ALLOWED_NAMES = {v.lower() for v in [
    "claims_summary_v", "provider_performance_v", "amc_renewals_v",
    # SQL keywords and functions — not table names
    "select", "from", "where", "and", "or", "not", "in", "like",
    "order", "by", "group", "having", "limit", "offset", "count",
    "sum", "avg", "max", "min", "distinct", "as", "join", "on",
    "case", "when", "then", "else", "end", "cast", "date", "now",
    "interval", "between", "is", "null", "true", "false",
]}

def validate_sql(sql: str) -> tuple[bool, str]:
    sql = sql.strip()

    if not sql.upper().startswith("SELECT"):
        return False, "Only SELECT queries are allowed"

    if FORBIDDEN.search(sql):
        match = FORBIDDEN.search(sql)
        return False, f"Forbidden keyword detected: {match.group()}"

    if "LIMIT" not in sql.upper():
        return False, "Query must include LIMIT clause"

    limit_match = re.search(r'LIMIT\s+(\d+)', sql, re.IGNORECASE)
    if limit_match and int(limit_match.group(1)) > 1000:
        return False, "LIMIT must be 1000 or less"

    # Check for non-allowlisted table/view references in FROM clause
    from_pattern = re.findall(r'FROM\s+(\w+)', sql, re.IGNORECASE)
    join_pattern  = re.findall(r'JOIN\s+(\w+)', sql, re.IGNORECASE)
    for table_name in from_pattern + join_pattern:
        if table_name.lower() not in ALLOWED_NAMES:
            return False, f"Table/view '{table_name}' is not in the allowlist"

    return True, "Valid"
```

### `sql_agent/main.py`

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from guardrails.input_sanitizer import SafeSQLRequest
from sql_agent.generator import generate_sql
from sql_agent.validator import validate_sql
from sql_agent.audit import write_sql_audit
import asyncpg, os, uuid, json
from datetime import datetime

_pool: asyncpg.Pool | None = None
_pending: dict = {}   # request_id → {sql, question, requested_by}

@asynccontextmanager
async def lifespan(app: FastAPI):
    global _pool
    _pool = await asyncpg.create_pool(os.getenv("DATABASE_URL"))
    yield
    await _pool.close()

app = FastAPI(title="wams-sql-agent", version="1.0.0", lifespan=lifespan)

class AskResponse(BaseModel):
    request_id: str
    question: str
    generated_sql: str
    validation_status: str
    validation_message: str
    approval_required: bool = True

class ApproveRequest(BaseModel):
    request_id: str
    approver_id: str
    approved: bool
    edited_sql: str | None = None   # ops team can edit SQL before approving

class ApproveResponse(BaseModel):
    request_id: str
    approved: bool
    result_rows: list[dict] | None = None
    sql_executed: str | None = None
    row_count: int = 0

@app.get("/health")
def health(): return {"status": "ok", "service": "wams-sql-agent"}

@app.post("/ask", response_model=AskResponse)
async def ask(req: SafeSQLRequest):
    sql = await generate_sql(req.question)
    valid, message = validate_sql(sql)

    if not valid:
        raise HTTPException(400, f"Generated SQL failed validation: {message}")

    request_id = f"REQ-{uuid.uuid4().hex[:8].upper()}"
    _pending[request_id] = {
        "sql": sql, "question": req.question, "requested_by": req.requested_by
    }
    return AskResponse(
        request_id=request_id,
        question=req.question,
        generated_sql=sql,
        validation_status="VALID",
        validation_message=message,
        approval_required=True,
    )

@app.post("/approve", response_model=ApproveResponse)
async def approve(req: ApproveRequest):
    pending = _pending.pop(req.request_id, None)
    if not pending:
        raise HTTPException(404, f"Request {req.request_id} not found")

    if not req.approved:
        await write_sql_audit(_pool, req.request_id, pending, req.approver_id, "REJECTED", None)
        return ApproveResponse(request_id=req.request_id, approved=False)

    # Use edited SQL if provided, else original
    sql_to_run = req.edited_sql or pending["sql"]
    valid, message = validate_sql(sql_to_run)
    if not valid:
        raise HTTPException(400, f"Edited SQL failed validation: {message}")

    async with _pool.acquire() as conn:
        rows = await conn.fetch(sql_to_run)
    result = [dict(r) for r in rows]

    await write_sql_audit(_pool, req.request_id, pending, req.approver_id, "EXECUTED",
                          f"{len(result)} rows returned")

    return ApproveResponse(
        request_id=req.request_id, approved=True,
        result_rows=result[:100],   # return max 100 rows to caller
        sql_executed=sql_to_run, row_count=len(result),
    )
```

---

## SQL Migrations

```sql
-- V6__guardrails_views.sql

-- Read-only views for wams-sql-agent (no PII exposure)
CREATE OR REPLACE VIEW claims_summary_v AS
SELECT c.claim_id,
       CONCAT('CUST-', c.customer_id) AS customer_ref,
       c.status, c.filed_date, c.claim_amount_inr,
       c.device_category, c.decision_reason
FROM claims c;

CREATE OR REPLACE VIEW provider_performance_v AS
SELECT sp.name, sp.city, sp.state, sp.skills, sp.rating,
       COUNT(cl.id) AS total_claims_handled,
       ROUND(AVG(cl.resolution_days), 1) AS avg_resolution_days
FROM service_providers sp
LEFT JOIN claims cl ON cl.assigned_provider_id = sp.id
GROUP BY sp.id, sp.name, sp.city, sp.state, sp.skills, sp.rating;

CREATE OR REPLACE VIEW amc_renewals_v AS
SELECT a.id AS amc_id,
       CONCAT('CUST-', a.customer_id) AS customer_ref,
       a.expiry_date, a.device_category,
       EXTRACT(DAY FROM a.expiry_date - NOW())::INTEGER AS days_to_expiry
FROM amc_contracts a
WHERE a.status = 'ACTIVE';

-- V7__sql_audit_log.sql
CREATE TABLE IF NOT EXISTS wams_sql_audit_log (
    id           BIGSERIAL    PRIMARY KEY,
    request_id   VARCHAR(20)  NOT NULL,
    question     TEXT         NOT NULL,
    generated_sql TEXT        NOT NULL,
    requested_by VARCHAR(30),
    approved_by  VARCHAR(30),
    outcome      VARCHAR(20)  NOT NULL,  -- EXECUTED | REJECTED
    result_summary TEXT,
    executed_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_sql_audit_request ON wams_sql_audit_log(request_id);
CREATE INDEX idx_sql_audit_outcome ON wams_sql_audit_log(outcome);
```

---

## Docker Compose (Week 6 — wams-sql-agent added)

```yaml
  wams-sql-agent:
    build: ./wams-sql-agent
    ports: ["8005:8005"]
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      DATABASE_URL: postgresql://wams:wams@postgres:5432/wams
      LANGFUSE_PUBLIC_KEY: ${LANGFUSE_PUBLIC_KEY}
      LANGFUSE_SECRET_KEY: ${LANGFUSE_SECRET_KEY}
    depends_on:
      postgres: {condition: service_healthy}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8005/health"]
      interval: 30s

  # Add Langfuse env to all existing services
  wams-rag-service:
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      LANGFUSE_PUBLIC_KEY: ${LANGFUSE_PUBLIC_KEY}
      LANGFUSE_SECRET_KEY: ${LANGFUSE_SECRET_KEY}
      LANGFUSE_HOST: https://cloud.langfuse.com
```

---

## Verification Commands

```bash
# 1. Health checks
curl http://localhost:8005/health

# 2. Valid NL → SQL
curl -X POST http://localhost:8005/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"How many warranty claims were rejected last month?","requested_by":"OPS-001"}'
# Expected: generated_sql contains "claims_summary_v" + "LIMIT"

# 3. Approve and execute
curl -X POST http://localhost:8005/approve \
  -H "Content-Type: application/json" \
  -d '{"request_id":"REQ-XXXXXXXX","approver_id":"OPS-001","approved":true}'
# Expected: result_rows with count

# 4. Injection attempt — must be blocked at input validation
curl -X POST http://localhost:8005/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"DROP TABLE claims","requested_by":"OPS-001"}'
# Expected: 422 Unprocessable Entity

# 5. Non-allowlisted table — must be blocked at SQL validation
# (if LLM generates: SELECT * FROM customers LIMIT 10)
# Expected: 400 Bad Request — table not in allowlist

# 6. Check audit log
psql postgresql://wams:wams@localhost:5432/wams \
  -c "SELECT request_id, outcome, result_summary FROM wams_sql_audit_log ORDER BY executed_at DESC LIMIT 5;"

# 7. Langfuse verification — open dashboard at https://cloud.langfuse.com
# Traces → should see warranty_query traces
# Each trace → Generation with model claude-sonnet-4-20250514
# Scores → citation_present, confidence
```

---

## Week 6 Status Checklist

| Item | Status |
|------|--------|
| D1: guardrails/input_sanitizer.py | 🔴 NOT STARTED |
| D2: Guardrails in wams-agent + wams-mcp | 🔴 NOT STARTED |
| D3: guardrails/output_validator.py | 🔴 NOT STARTED |
| D4: 3 PostgreSQL read-only views | 🔴 NOT STARTED |
| D5: Langfuse in wams-rag-service | 🔴 NOT STARTED |
| D6: Langfuse in wams-agent-service | 🔴 NOT STARTED |
| D7: wams-sql-agent scaffold | 🔴 NOT STARTED |
| D8: sql_agent/generator.py | 🔴 NOT STARTED |
| D9: sql_agent/validator.py | 🔴 NOT STARTED |
| D10: FastAPI /ask + /approve endpoints | 🔴 NOT STARTED |
| D11: Docker + docker-compose | 🔴 NOT STARTED |
| D12: 10 test questions (8 valid + 2 blocked) | 🔴 NOT STARTED |
| D13: Langfuse traces visible | 🔴 NOT STARTED |
| D14: Scores (citation_present, confidence) | 🔴 NOT STARTED |
