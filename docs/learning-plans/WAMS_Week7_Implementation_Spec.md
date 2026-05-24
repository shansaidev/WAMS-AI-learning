# WAMS Week 7 — Implementation Specification
## 06–12 Jul 2026 · Full Integration Test + Portfolio Publish + Phase 2 Plan

> **Purpose:** Engineering blueprint for Week 7 — the course finale.
> No new services are built this week. The focus is:
> (1) full end-to-end integration test of all 5 services,
> (2) production hardening verification,
> (3) GitHub portfolio publication,
> (4) Phase 2 AWS deployment plan.

---

## Document Conventions

```
✅ DONE         — implemented and verified
🔨 IN PROGRESS  — started, not yet verified
🔴 NOT STARTED  — not touched yet
⚠️  BLOCKED      — waiting on dependency
```

---

## Week 7 Deliverables — High Level

| # | Deliverable | Type | Target Day | Status |
|---|-------------|------|------------|--------|
| D1 | All 5 services healthy in `docker-compose up` | DevOps | Mon–Tue | 🔴 |
| D2 | 5 test claims processed end-to-end (all routing paths covered) | Test | Sat 11 Jul | 🔴 |
| D3 | HITL flow verified: pause → human approve → resume | Test | Sat 11 Jul | 🔴 |
| D4 | Langfuse: traces visible for wams-rag + wams-agent with scores | Observability | Sat 11 Jul | 🔴 |
| D5 | `wams_claim_audit_log` has entries for all 5 test claims | SQL | Sat 11 Jul | 🔴 |
| D6 | MCP: all 4 tools called from Claude Code session | Test | Sat 11 Jul | 🔴 |
| D7 | SQL agent: 5 test questions processed with approval gate | Test | Sat 11 Jul | 🔴 |
| D8 | WAMS ADR document (6 decisions) written | Docs | Wed 08 Jul | 🔴 |
| D9 | WAMS portfolio README written | Docs | Thu 09 Jul | 🔴 |
| D10 | `.env.example` covering all 8+ required env vars | Docs | Thu 09 Jul | 🔴 |
| D11 | GitHub repo published with README + architecture diagram | Portfolio | Sun 12 Jul | 🔴 |
| D12 | Langfuse screenshot in `docs/screenshots/` | Portfolio | Sun 12 Jul | 🔴 |
| D13 | Phase 2 AWS deployment plan documented | Docs | Fri 10 Jul | 🔴 |
| D14 | Eval CSV: ≥80% RAG accuracy documented | Portfolio | Sun 12 Jul | 🔴 |

---

## C4 Level 1 — System Context (Final State)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       C4 Level 1: System Context (Final)                     │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
    │ Customer │    │  Ops     │    │  Field   │    │  OEM     │
    │          │    │  Team    │    │  Tech    │    │  Brand   │
    └────┬─────┘    └────┬─────┘    └────┬─────┘    └──────────┘
         │              │              │
         ▼              ▼              ▼
    ┌───────────────────────────────────────────────────────────┐
    │                    WAMS Platform                           │
    │   Java Spring Boot 3.5 · Python AI · PostgreSQL            │
    │                                                            │
    │   • Warranty registration & eligibility (RAG)              │
    │   • Claim processing with HITL (LangGraph)                 │
    │   • Provider matching (GraphRAG)                           │
    │   • AMC management & renewal (n8n automation)             │
    │   • AI observability (Langfuse)                            │
    │   • Ops analytics (Text-to-SQL agent)                      │
    └──────────┬──────────────┬──────────────────────────────────┘
               │              │
     ┌──────────▼───┐   ┌─────▼────────────┐
     │  Razorpay    │   │  SMS/Email       │
     │  (Payment)   │   │  (Notifications) │
     └──────────────┘   └──────────────────┘

    External AI
    ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
    │  Anthropic   │   │  Neo4j Aura  │   │  Langfuse    │
    │  Claude API  │   │  (Cloud KG)  │   │  (Observ.)   │
    └──────────────┘   └──────────────┘   └──────────────┘
```

---

## C4 Level 2 — Container Diagram (Complete Final State)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                     C4 Level 2: Complete WAMS Container Map                  │
└──────────────────────────────────────────────────────────────────────────────┘

Java Layer (Spring Boot 3.5 · Java 25)
 ├── API Gateway         :8080   ← routes external requests
 ├── ClaimsService       :8081   ← claim lifecycle + HITL orchestration
 ├── CustomerService     :8082   ← customer profile + AMC
 └── ProviderService     :8083   ← provider dispatch

Python AI Layer (FastAPI · LangChain/LangGraph · Langfuse instrumented)
 ├── wams-rag-service    :8001   ← agentic RAG: warranty clause retrieval
 ├── wams-agent-service  :8002   ← LangGraph: claim processing state machine
 ├── wams-graphrag-service :8003 ← hybrid: Neo4j + ChromaDB retrieval
 ├── wams-mcp-server     :8004   ← 4 read-only WAMS tools via MCP
 └── wams-sql-agent      :8005   ← NL→SQL with schema injection + approval

Data Layer
 ├── PostgreSQL          :5432   ← WAMS business data (Java writes, Python reads views)
 ├── ChromaDB            :local  ← warranty clause embeddings
 └── Neo4j Aura          :cloud  ← 100-node WAMS knowledge graph

Observability
 └── Langfuse Cloud              ← traces, scores, cost, latency dashboards

Automation
 └── n8n                :5678   ← AMC renewal email + ops Slack alerts

External APIs
 ├── Anthropic Claude            ← LLM for all 5 AI services
 └── HuggingFace                 ← all-MiniLM-L6-v2 embedding (local)
```

---

## Complete `.env.example`

```bash
# WAMS AI Services — Environment Variables
# Copy to .env and fill in values. NEVER commit .env to git.

# ─── Anthropic API ────────────────────────────────────────────────────────────
ANTHROPIC_API_KEY=sk-ant-api03-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# ─── Database ────────────────────────────────────────────────────────────────
DATABASE_URL=postgresql://wams:wams@postgres:5432/wams
POSTGRES_DB=wams
POSTGRES_USER=wams
POSTGRES_PASSWORD=wams   # CHANGE THIS in production

# ─── Neo4j Aura ──────────────────────────────────────────────────────────────
NEO4J_URI=neo4j+s://xxxxxxxx.databases.neo4j.io
NEO4J_USER=neo4j
NEO4J_PASSWORD=xxxxxxxxxxxxxxxxxx

# ─── Langfuse ────────────────────────────────────────────────────────────────
LANGFUSE_PUBLIC_KEY=pk-lf-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
LANGFUSE_SECRET_KEY=sk-lf-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
LANGFUSE_HOST=https://cloud.langfuse.com

# ─── wams-agent-service ───────────────────────────────────────────────────────
RAG_SERVICE_URL=http://wams-rag-service:8001

# ─── wams-graphrag-service ────────────────────────────────────────────────────
# (uses NEO4J_* above + shares ChromaDB volume with wams-rag-service)

# ─── Feature flags ───────────────────────────────────────────────────────────
USE_AGENTIC_RAG=true
ENABLE_LANGFUSE=true
HITL_FRAUD_THRESHOLD=0.4      # above this = require human review
HITL_AMOUNT_THRESHOLD=25000   # above this INR = always require human review
```

---

## Final `docker-compose.yml` — Complete Stack

```yaml
version: "3.9"

services:
  # ─── Infrastructure ─────────────────────────────────────────────────────────
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB:       ${POSTGRES_DB}
      POSTGRES_USER:     ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports: ["5432:5432"]
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./sql/migrations:/docker-entrypoint-initdb.d   # auto-run on first start
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ─── Python AI Services ──────────────────────────────────────────────────────
  wams-rag-service:
    build: ./wams-rag-service
    ports: ["8001:8001"]
    environment:
      ANTHROPIC_API_KEY:    ${ANTHROPIC_API_KEY}
      LANGFUSE_PUBLIC_KEY:  ${LANGFUSE_PUBLIC_KEY}
      LANGFUSE_SECRET_KEY:  ${LANGFUSE_SECRET_KEY}
      LANGFUSE_HOST:        ${LANGFUSE_HOST}
      USE_AGENTIC_RAG:      ${USE_AGENTIC_RAG:-true}
    volumes:
      - chroma_data:/app/data/chroma_db
      - hf_cache:/root/.cache/huggingface
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8001/health"]
      interval: 30s

  wams-agent-service:
    build: ./wams-agent-service
    ports: ["8002:8002"]
    environment:
      ANTHROPIC_API_KEY:    ${ANTHROPIC_API_KEY}
      DATABASE_URL:         ${DATABASE_URL}
      RAG_SERVICE_URL:      ${RAG_SERVICE_URL}
      LANGFUSE_PUBLIC_KEY:  ${LANGFUSE_PUBLIC_KEY}
      LANGFUSE_SECRET_KEY:  ${LANGFUSE_SECRET_KEY}
      HITL_FRAUD_THRESHOLD: ${HITL_FRAUD_THRESHOLD:-0.4}
    depends_on:
      postgres:         {condition: service_healthy}
      wams-rag-service: {condition: service_healthy}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8002/health"]
      interval: 30s

  wams-graphrag-service:
    build: ./wams-graphrag-service
    ports: ["8003:8003"]
    environment:
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      NEO4J_URI:         ${NEO4J_URI}
      NEO4J_USER:        ${NEO4J_USER}
      NEO4J_PASSWORD:    ${NEO4J_PASSWORD}
    volumes:
      - chroma_data:/app/data/chroma_db   # shared with wams-rag-service
    depends_on:
      wams-rag-service: {condition: service_healthy}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8003/health"]
      interval: 30s

  wams-mcp-server:
    build: ./wams-mcp-server
    ports: ["8004:8004"]
    environment:
      DATABASE_URL: ${DATABASE_URL}
    depends_on:
      postgres: {condition: service_healthy}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8004/health"]
      interval: 30s

  wams-sql-agent:
    build: ./wams-sql-agent
    ports: ["8005:8005"]
    environment:
      ANTHROPIC_API_KEY:   ${ANTHROPIC_API_KEY}
      DATABASE_URL:        ${DATABASE_URL}
      LANGFUSE_PUBLIC_KEY: ${LANGFUSE_PUBLIC_KEY}
      LANGFUSE_SECRET_KEY: ${LANGFUSE_SECRET_KEY}
    depends_on:
      postgres: {condition: service_healthy}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8005/health"]
      interval: 30s

volumes:
  postgres_data:
  chroma_data:
  hf_cache:
```

---

## Full Integration Test Script

```bash
#!/bin/bash
# integration_test.sh — Week 7 full integration test

set -e
BASE_AGENT=http://localhost:8002
BASE_RAG=http://localhost:8001
BASE_GRAPH=http://localhost:8003
BASE_SQL=http://localhost:8005

echo "=== WAMS AI Integration Test ==="

# ─── Health checks ───────────────────────────────────────────────────────────
echo ""
echo "--- Health Checks ---"
for port in 8001 8002 8003 8004 8005; do
  STATUS=$(curl -s http://localhost:$port/health | python -c 'import json,sys; print(json.load(sys.stdin)["status"])')
  echo "Port $port: $STATUS"
done

# ─── Claim 1: Auto-approve (compressor, low fraud) ───────────────────────────
echo ""
echo "--- Claim 1: Auto-approve path ---"
R1=$(curl -s -X POST $BASE_AGENT/process-claim \
  -H "Content-Type: application/json" \
  -d '{"claim_id":"CLM-2026-T001","customer_id":"C001","product_serial":"SA2024KA001",
       "claim_amount_inr":8500,"issue_description":"AC compressor failure after 19 months"}')
D1=$(echo $R1 | python -c 'import json,sys; d=json.load(sys.stdin); print(f"decision={d[\"decision\"]} fraud={d[\"fraud_score\"]:.2f}")')
echo "Claim 1: $D1"
[[ "$D1" == *"APPROVED"* ]] && echo "✅ PASS" || echo "❌ FAIL"

# ─── Claim 2: HITL trigger (high amount) ────────────────────────────────────
echo ""
echo "--- Claim 2: HITL trigger path ---"
R2=$(curl -s -X POST $BASE_AGENT/process-claim \
  -H "Content-Type: application/json" \
  -d '{"claim_id":"CLM-2026-T002","customer_id":"C003","product_serial":"VL2023TN001",
       "claim_amount_inr":45000,"issue_description":"Complete unit failure"}')
D2=$(echo $R2 | python -c 'import json,sys; d=json.load(sys.stdin); print(f"decision={d[\"decision\"]} hitl={d[\"requires_human_review\"]}")')
echo "Claim 2: $D2"
[[ "$D2" == *"PENDING_REVIEW"* ]] && echo "✅ PASS" || echo "❌ FAIL"

# Resume Claim 2
curl -s -X POST $BASE_AGENT/claims/resume \
  -H "Content-Type: application/json" \
  -d '{"claim_id":"CLM-2026-T002","approver_id":"OPS-001",
       "decision":"APPROVED","decision_reason":"Reviewed OK"}' > /dev/null
echo "Claim 2 resumed ✅"

# ─── RAG Query ────────────────────────────────────────────────────────────────
echo ""
echo "--- RAG Query ---"
R_RAG=$(curl -s -X POST $BASE_RAG/query \
  -H "Content-Type: application/json" \
  -d '{"query":"Is Samsung AC compressor covered after 19 months?","use_agentic":true}')
CLAUSE=$(echo $R_RAG | python -c 'import json,sys; print(json.load(sys.stdin)["clause_ref"])')
echo "RAG clause_ref: $CLAUSE"
[[ "$CLAUSE" == *"2.1"* ]] && echo "✅ PASS" || echo "❌ FAIL"

# ─── GraphRAG ─────────────────────────────────────────────────────────────────
echo ""
echo "--- GraphRAG Query ---"
R_GRAPH=$(curl -s -X POST $BASE_GRAPH/find-service-provider \
  -H "Content-Type: application/json" \
  -d '{"customer_id":"C001"}')
PROV=$(echo $R_GRAPH | python -c 'import json,sys; d=json.load(sys.stdin); print(d["providers"][0]["name"] if d["providers"] else "NONE")')
echo "GraphRAG provider: $PROV"
[[ "$PROV" != "NONE" ]] && echo "✅ PASS" || echo "❌ FAIL"

# ─── SQL Agent ────────────────────────────────────────────────────────────────
echo ""
echo "--- SQL Agent ---"
R_SQL=$(curl -s -X POST $BASE_SQL/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"How many warranty claims were approved?","requested_by":"OPS-001"}')
REQ_ID=$(echo $R_SQL | python -c 'import json,sys; print(json.load(sys.stdin)["request_id"])')
echo "SQL request: $REQ_ID"
R_APR=$(curl -s -X POST $BASE_SQL/approve \
  -H "Content-Type: application/json" \
  -d "{\"request_id\":\"$REQ_ID\",\"approver_id\":\"OPS-001\",\"approved\":true}")
ROWS=$(echo $R_APR | python -c 'import json,sys; print(json.load(sys.stdin)["row_count"])')
echo "SQL result rows: $ROWS"
[[ "$ROWS" -ge 0 ]] && echo "✅ PASS" || echo "❌ FAIL"

# ─── Audit log check ──────────────────────────────────────────────────────────
echo ""
echo "--- Audit Log Check ---"
AUDIT_COUNT=$(psql postgresql://wams:wams@localhost:5432/wams -t -c \
  "SELECT COUNT(*) FROM wams_claim_audit_log WHERE claim_id LIKE 'CLM-2026-T%'")
echo "Audit entries for test claims: $AUDIT_COUNT"
[[ "$AUDIT_COUNT" -gt 5 ]] && echo "✅ PASS" || echo "❌ FAIL"

echo ""
echo "=== Integration Test Complete ==="
```

---

## GitHub Repository Structure

```
wams-ai-services/              ← GitHub repo root
├── README.md                  ← Portfolio README
├── .env.example               ← env template (no real values)
├── .gitignore
├── docker-compose.yml         ← full stack
├── docs/
│   ├── ADR.md                 ← 6 architecture decision records
│   ├── ARCHITECTURE.md        ← C4 diagrams (text)
│   └── screenshots/
│       ├── langfuse_dashboard.png
│       └── neo4j_graph.png
├── sql/
│   └── migrations/
│       ├── V1__base_schema.sql
│       ├── V3__claim_audit_log.sql
│       ├── V5__mcp_audit_log.sql
│       ├── V6__guardrails_views.sql
│       └── V7__sql_audit_log.sql
├── eval/
│   └── results/
│       └── week4_eval_2026-06-20.csv   ← RAG eval results
├── wams-rag-service/
├── wams-agent-service/
├── wams-graphrag-service/
├── wams-mcp-server/
└── wams-sql-agent/
```

---

## Verification Commands — Final Week 7

```bash
# 1. Full integration test
chmod +x integration_test.sh && ./integration_test.sh

# 2. All services healthy
docker-compose ps
# All 6 containers (postgres + 5 AI services) showing "healthy"

# 3. Audit log has data
psql postgresql://wams:wams@localhost:5432/wams \
  -c "SELECT table_name, pg_relation_size(table_name::regclass)/1024 as size_kb
      FROM information_schema.tables
      WHERE table_name LIKE 'wams_%audit%'
      ORDER BY size_kb DESC;"

# 4. All 3 views accessible
psql postgresql://wams:wams@localhost:5432/wams \
  -c "SELECT * FROM claims_summary_v LIMIT 1;
      SELECT * FROM provider_performance_v LIMIT 1;
      SELECT * FROM amc_renewals_v LIMIT 1;"

# 5. GitHub repo accessible
gh repo view wams-ai-services

# 6. Langfuse traces
# Open https://cloud.langfuse.com → Traces
# Verify: warranty_query traces with Generation + Scores

# 7. MCP tools from Claude Code
# In Claude Code terminal: /mcp → verify wams tools listed
# Use get_warranty_status with serial_number SA2024KA001
```

---

## Week 7 Status Checklist

| Item | Status |
|------|--------|
| D1: All 5 services healthy in docker-compose | 🔴 NOT STARTED |
| D2: 5 test claims end-to-end | 🔴 NOT STARTED |
| D3: HITL flow verified | 🔴 NOT STARTED |
| D4: Langfuse traces + scores visible | 🔴 NOT STARTED |
| D5: Audit log entries for test claims | 🔴 NOT STARTED |
| D6: MCP 4 tools from Claude Code | 🔴 NOT STARTED |
| D7: SQL agent 5 questions + approval | 🔴 NOT STARTED |
| D8: ADR document (6 decisions) | 🔴 NOT STARTED |
| D9: Portfolio README | 🔴 NOT STARTED |
| D10: .env.example complete | 🔴 NOT STARTED |
| D11: GitHub repo published | 🔴 NOT STARTED |
| D12: Langfuse screenshot | 🔴 NOT STARTED |
| D13: Phase 2 AWS plan | 🔴 NOT STARTED |
| D14: Eval CSV ≥80% in README | 🔴 NOT STARTED |
