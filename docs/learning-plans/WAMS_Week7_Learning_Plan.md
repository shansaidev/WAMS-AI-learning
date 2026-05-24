# WAMS AI — Week 7 Learning Plan
## 06–12 Jul 2026 · M12 Databricks/SQL + Course Wrap-Up + Portfolio + Phase 2 Plan

---

## Schedule at a Glance

| Day | Sasmita (1.5h) | Self-Study / Build (1–3h) | Total |
|-----|----------------|---------------------------|-------|
| Mon 06 Jul | M12: Unity Catalog / PostgreSQL views-only pattern, schema-aware SQL generation | Self-study: SQL validator refinements + WAMS allowlisted views verification | 2.5h |
| Tue 07 Jul | M12: Approval gate before executing generated SQL — approve/edit/reject pattern | Docker-compose all 5 WAMS AI services together — integration test | 2.5h |
| Wed 08 Jul | Course retrospective with Sasmita — Q&A, gaps, production advice | WAMS Architecture Decision Record — finalise all AI service decisions | 2.5h |
| Thu 09 Jul | Course close: deployment patterns, production checklist, career path | WAMS AI portfolio README — all 5 services documented | 2.5h |
| Fri 10 Jul | Ed Donner Production Wk4: Langfuse in production — dashboards, alerting | Plan Phase 2: AWS App Runner + Terraform + GitHub Actions CI/CD | 2.5h |
| **Sat 11 Jul** | — | **LAB: Full WAMS integration test — 5 real test claims end-to-end** | **3h** |
| **Sun 12 Jul** | — | **LAB: WAMS AI portfolio publish — GitHub, architecture diagram, screenshots** | **3h** |
| **TOTAL** | | | **18.5h** |

---

## What You Finish This Week

```
Week 6 output                        →    Week 7 deliverables
──────────────────────────────────────────────────────────────────────────
5 services running independently     →    All 5 services integrated + tested
Individual traces in Langfuse        →    Langfuse dashboards with alerts
SQL agent with approval gate         →    M12 theory validates your design
No AWS deployment                    →    Phase 2 roadmap documented
```

**This is the graduation week.** By Sunday evening you have:
- A fully working WAMS AI system (5 services, Java integration, audit logs)
- Every service observable in Langfuse
- The full system published to GitHub as your AI engineering portfolio
- A concrete Phase 2 roadmap for AWS production deployment

---

## MON 06 JUL — Sasmita M12: Unity Catalog + Views-Only Pattern (1.5h)

### Theory — Schema-Aware SQL Generation (Databricks + WAMS)

Sasmita covers Databricks Unity Catalog. Your WAMS equivalent uses PostgreSQL views with the same governance principles:

| Databricks Concept | WAMS PostgreSQL Equivalent |
|-------------------|---------------------------|
| Unity Catalog (catalog/schema/table) | PostgreSQL (database/schema/view) |
| Compute policy (cluster access) | PostgreSQL GRANT on views |
| Views-only query pattern | `claims_summary_v`, `provider_performance_v` |
| Schema injection into prompt | `ALLOWED_VIEWS` dict in `generator.py` |
| Delta table | PostgreSQL table (base data) |
| Run registry | `wams_sql_audit_log` table |

**WAMS schema injection (what you already built in Week 6):**

```python
# The schema injected into every LLM prompt:
# VIEW claims_summary_v:
#   claim_id VARCHAR
#   customer_ref VARCHAR
#   status VARCHAR
#   filed_date DATE
#   claim_amount_inr INTEGER
#   device_category VARCHAR
#   decision_reason TEXT
```

This is exactly the Unity Catalog approach: inject column names + datatypes → LLM generates schema-aware SQL that references real column names.

### Sasmita M12 Session Notes Template

```markdown
# M12 Notes — Databricks Governance

## What I Already Built (WAMS)
- Views-only pattern: claims_summary_v, provider_performance_v, amc_renewals_v
- Schema injection: ALLOWED_VIEWS dict in generator.py
- Approval gate: /ask → show SQL → /approve → execute
- Audit log: wams_sql_audit_log (question + SQL + approver + result count)

## New from Sasmita
- [ ] Write Delta results to run registry (WAMS: audit log = run registry)
- [ ] Unity Catalog uniqueness vs PostgreSQL schemas
- [ ] Databricks-specific LIMIT equivalents
- [ ] Any production patterns for Text-to-SQL at scale?

## Questions to Ask Sasmita
- How do you handle SQL generation for multi-language user questions (Tamil/Hindi)?
- Schema drift: when columns change, how do you update the injected schema automatically?
- Databricks vs PostgreSQL for audit trails — any meaningful difference?
```

---

## MON 06 JUL — Self-Study: SQL Validator + Views Verification (1h)

### Lab Practice — Verify All Allowlisted Views Exist

```sql
-- Verify all 3 views exist and return data
SELECT * FROM claims_summary_v LIMIT 5;
SELECT * FROM provider_performance_v LIMIT 5;
SELECT * FROM amc_renewals_v LIMIT 5;

-- Verify audit log is working
SELECT request_id, question, outcome, executed_at
FROM wams_sql_audit_log
ORDER BY executed_at DESC LIMIT 10;

-- Test SQL validator edge cases
-- These should be BLOCKED:
-- SELECT * FROM customers LIMIT 10        → not allowlisted
-- SELECT * FROM claims_summary_v          → no LIMIT
-- DELETE FROM claims_summary_v LIMIT 10  → forbidden keyword
-- SELECT * FROM claims_summary_v LIMIT 5000 → exceeds 1000

-- These should be ALLOWED:
-- SELECT COUNT(*) FROM claims_summary_v WHERE status='APPROVED' LIMIT 1
-- SELECT name, rating FROM provider_performance_v ORDER BY rating DESC LIMIT 10
```

---

## TUE 07 JUL — Sasmita M12: Approval Gate Pattern (1.5h)

### Theory — Approve/Edit/Reject Before Execution

Sasmita's Databricks version has the same three-step pattern you built in Week 6:

```
1. Generate SQL (LLM)
   ↓
2. Show to user (approve / edit / reject)
   ↓
3a. APPROVE → validate → execute → log result
3b. EDIT    → validate edited SQL → execute → log
3c. REJECT  → log rejection → done
```

**Production hardening Sasmita covers:**
- Write results to Delta (WAMS: write result summary to audit log ✅ done)
- Run registry: every SQL execution gets a `run_id` (WAMS: `request_id` ✅ done)
- Schema drift detection: alert when column names change
- Cost-per-query: track tokens used for SQL generation

**Map everything you built in Week 6 to Sasmita's framework** — you're at ~90% parity already.

---

## TUE 07 JUL — Self-Study: Full Docker-Compose Integration (1h)

### Lab Practice — Bring All 5 Services Up

```bash
# From WAMS AI project root
docker-compose up --build --detach

# Verify all services healthy
docker-compose ps
# Expected: all 5 services show "healthy"
# postgres          Up (healthy)
# wams-rag-service  Up (healthy)
# wams-agent-service Up (healthy)
# wams-graphrag-service Up (healthy)
# wams-mcp-server   Up (healthy)
# wams-sql-agent    Up (healthy)

# Quick smoke test: all health endpoints
for port in 8001 8002 8003 8004 8005; do
  echo "Port $port:"
  curl -s http://localhost:$port/health | python -m json.tool
done
```

**Troubleshooting common issues:**

| Issue | Cause | Fix |
|-------|-------|-----|
| ChromaDB data not found | Volume mount path wrong | Check docker-compose volumes |
| Neo4j connection refused | Aura credentials expired | Re-generate connection string |
| Langfuse traces missing | Missing env vars | Check LANGFUSE_PUBLIC_KEY in compose |
| postgres not ready | Service startup order | Add `depends_on + condition: service_healthy` |

---

## WED 08 JUL — Sasmita: Course Retrospective + Q&A (1.5h)

### Prepare 5 Targeted Questions for Sasmita

```markdown
# My Production Questions for Sasmita

Q1: Indic language models in production
"For Tamil and Kannada customers, should I use a specialised Indic model
 (e.g., Krutrim, Sarvam) for query rewriting, or is Claude with good prompting sufficient?"

Q2: Vector DB at scale
"We use ChromaDB locally. At 100,000+ warranty documents, should we migrate to
 Pinecone or Weaviate? What's your recommendation for Indian enterprise?"

Q3: LangGraph vs CrewAI in production
"For the WAMS claim processing pipeline, we chose LangGraph for explicit state control.
 Is there a scenario where CrewAI would be better for this use case?"

Q4: Agent observability gaps
"Beyond Langfuse traces, what monitoring do you recommend for production agents?
 Specifically for detecting when an agent is 'stuck' or producing low-quality output?"

Q5: Career path advice
"As a Java engineer moving into AI services, what's the most valuable skill to deepen next?
 LLM fine-tuning? Cloud (AWS Bedrock)? Agent frameworks?"
```

---

## WED 08 JUL — Self-Study: WAMS Architecture Decision Record (1h)

### Write WAMS ADR Document

```markdown
# WAMS AI Architecture Decision Records

## ADR-001: Polyglot Architecture — Python for AI, Java for Business Logic
Date: 25 May 2026 | Status: Accepted

Decision: Python AI services (FastAPI + LangChain/LangGraph) called via REST from
Java Spring Boot business services.

Rationale: LangGraph, LangChain, LlamaIndex have no production-grade Java equivalent.
Java remains authoritative for: transactions, domain models, PostgreSQL writes.
Python has read-only access to WAMS PostgreSQL (views only).

## ADR-002: LangGraph for Claim Processing (not CrewAI)
Date: 10 Jun 2026 | Status: Accepted

Decision: Use LangGraph StateGraph for wams-agent-service claim workflow.

Rationale:
- Explicit ClaimState TypedDict → every field auditable
- interrupt_before for HITL → built-in, tested
- Conditional edges with exact fraud_score thresholds
- PostgreSQL checkpointing for claim state persistence

## ADR-003: ChromaDB for Development, Migration Path to Pinecone
Date: 01 Jun 2026 | Status: Accepted (revisit at 50k docs)

Decision: ChromaDB for current scale (<5,000 warranty docs).
Migration trigger: >50,000 docs OR p95 retrieval latency >500ms.

## ADR-004: Views-Only PostgreSQL Access for Python Services
Date: 15 Jun 2026 | Status: Accepted

Decision: All Python services query PostgreSQL via read-only views only.
No Python service has INSERT/UPDATE/DELETE permissions.

Rationale: Separation of concerns. Java owns business data integrity.
Python accesses summary views with PII masked.

## ADR-005: Langfuse for AI Observability (not LangSmith)
Date: 01 Jul 2026 | Status: Accepted

Decision: Langfuse Cloud for traces, evaluation, and prompt versioning.
Rationale: Open-source core, Indian pricing, better Anthropic SDK support.

## ADR-006: Read-Only MCP Tools Only
Date: 26 Jun 2026 | Status: Accepted

Decision: All 4 wams-mcp-server tools are read-only (SELECT only).
No MCP tool may write to WAMS database. All calls audit-logged.
```

---

## THU 09 JUL — Sasmita: Course Close + Production Checklist (1.5h)

### Theory — Production Checklist for WAMS AI Services

**Complete before any production deployment:**

```markdown
# WAMS AI Production Readiness Checklist

## Security
- [ ] All inputs validated with Pydantic (422 on invalid)
- [ ] Prompt injection patterns blocked at FastAPI layer
- [ ] Python services have read-only DB access (views only)
- [ ] MCP tools are read-only with audit log
- [ ] No secrets in Docker images or source code
- [ ] ANTHROPIC_API_KEY in secrets manager (not .env)

## Reliability
- [ ] All services have /health endpoint
- [ ] All services have lifespan startup/shutdown
- [ ] LLM calls have retry (with_retry) + fallback (with_fallbacks)
- [ ] Pydantic output validation with safe fallback
- [ ] Claude Haiku fallback configured when Sonnet fails
- [ ] Docker healthchecks on all containers

## Observability
- [ ] Langfuse traces on all LLM calls (trace_id = claim_id)
- [ ] Cost per claim tracked in Langfuse
- [ ] Citation coverage score on every RAG trace
- [ ] Fraud score logged to audit table + Langfuse span
- [ ] Alerts: groundedness < 0.7 → Slack notification
- [ ] Alerts: cost/claim > ₹2 → email to ops

## Data Privacy
- [ ] Customer Aadhaar/PAN never sent to Anthropic API
- [ ] Phone numbers masked in all logs
- [ ] Customer names anonymised in Langfuse traces
- [ ] PII stripped from ChromaDB documents at ingestion

## Performance
- [ ] RAG query latency < 3s p95 (measure in Langfuse)
- [ ] Agent full workflow < 8s p95
- [ ] ChromaDB warmed at startup (not cold on first query)
- [ ] Connection pools configured: asyncpg min_size=2, max_size=10
```

---

## THU 09 JUL — Self-Study: WAMS Portfolio README (1h)

### Write `README.md` for wams-ai-services repo

```markdown
# WAMS AI Services — Warranty & AMC Management AI Layer

## Overview
5 Python AI microservices providing AI capabilities to the WAMS Java platform.

## Architecture

[Architecture diagram — ASCII or draw.io export]

## Services

| Service | Port | Purpose | Tech Stack |
|---------|------|---------|-----------|
| wams-rag-service | 8001 | Warranty clause retrieval (agentic RAG) | FastAPI, LangChain, ChromaDB, Claude |
| wams-agent-service | 8002 | Claim processing state machine | FastAPI, LangGraph, PostgreSQL |
| wams-graphrag-service | 8003 | Hybrid graph+vector retrieval | FastAPI, Neo4j, ChromaDB |
| wams-mcp-server | 8004 | 4 read-only WAMS tools via MCP | FastAPI, MCP Python SDK |
| wams-sql-agent | 8005 | NL→SQL with approval gate | FastAPI, LangChain, asyncpg |

## Quick Start

\`\`\`bash
# Prerequisites: Docker, Anthropic API key, Neo4j Aura account
cp .env.example .env   # fill in API keys
docker-compose up --build
# All services ready in ~60 seconds
\`\`\`

## Test the system

\`\`\`bash
# Check warranty eligibility
curl -X POST http://localhost:8001/query \
  -d '{"query":"Is Samsung AC compressor covered after 19 months?"}'

# Process a claim
curl -X POST http://localhost:8002/process-claim \
  -d '{"claim_id":"CLM-2026-000001","customer_id":"C001",
       "product_serial":"SA2024KA001","claim_amount_inr":8500,
       "issue_description":"Compressor not cooling"}'

# Ask business question
curl -X POST http://localhost:8005/ask \
  -d '{"question":"How many claims approved last month?","requested_by":"OPS-001"}'
\`\`\`

## Observability
- Langfuse dashboard: https://cloud.langfuse.com (credentials required)
- Every LLM call traced with input, output, tokens, cost, scores
- Alerts configured for groundedness < 0.7 and cost/claim > ₹2

## Design decisions
See `docs/ADR.md` for all architecture decisions with rationale.
```

---

## FRI 10 JUL — Langfuse Production Alerts + Phase 2 AWS Plan (1.5h + 1h)

### Langfuse Production Alerts

```python
# Configure in Langfuse dashboard (Settings → Alerts):
# Alert 1: Low groundedness
#   Metric: avg(citation_present) over 1h window
#   Threshold: < 0.85
#   Action: Slack webhook → #wams-ai-alerts

# Alert 2: High cost
#   Metric: sum(generation.cost_usd) per claim
#   Threshold: > $0.025 (≈ ₹2)
#   Action: Email → ops@wams.example.com

# Alert 3: High latency
#   Metric: p95(trace.latency_ms) for warranty_query
#   Threshold: > 3000ms
#   Action: PagerDuty or Slack
```

### Phase 2 AWS Deployment Plan

```markdown
# WAMS AI Phase 2 — AWS Production Deployment (July 2026)

## Target architecture
All 5 wams-*-service → AWS App Runner (containerised, auto-scaling)
PostgreSQL (WAMS) → Amazon RDS PostgreSQL (existing)
ChromaDB → Amazon OpenSearch Serverless (vector) [migrate from local ChromaDB]
Neo4j Aura → Neo4j Aura Enterprise (or self-hosted on EC2)
Langfuse → Langfuse Cloud (remain) or self-hosted on ECS

## Deployment pipeline
GitHub → GitHub Actions CI/CD
  → docker build + push to ECR
  → Terraform apply (App Runner service update)
  → Health check → promote to production

## Infrastructure as code
Terraform modules:
  /terraform/app-runner/    ← one module per service
  /terraform/rds/           ← existing, add read replica
  /terraform/opensearch/    ← vector DB migration
  /terraform/iam/           ← least-privilege roles

## Cost estimate (AWS ap-south-1 Mumbai)
App Runner (5 services × 0.25 vCPU, 0.5GB): ~$50/month
RDS PostgreSQL (db.t3.micro): ~$15/month (existing)
Anthropic API (estimated): ~$30-80/month based on claim volume
Langfuse Cloud: free tier (up to 50k events)
─────────────────────────────────────────────────────
TOTAL: ~$100-150/month for development/staging
```

---

## SAT 11 JUL — Weekend Lab 1 (3h): Full WAMS Integration Test

### Lab Goals — 5 Real Test Claims End-to-End

```bash
# Start everything
docker-compose up --detach
sleep 30   # wait for services to stabilise

# Test Claim 1: Eligible AC claim (auto-approve expected)
CLAIM1=$(curl -s -X POST http://localhost:8002/process-claim \
  -H "Content-Type: application/json" \
  -d '{"claim_id":"CLM-2026-TEST01","customer_id":"C001",
       "product_serial":"SA2024KA001","claim_amount_inr":8500,
       "issue_description":"AC compressor failure after 19 months"}')
echo "Claim 1: $(echo $CLAIM1 | python -c 'import json,sys; d=json.load(sys.stdin); print(d["decision"], d["fraud_score"])')"
# Expected: APPROVED 0.0X

# Test Claim 2: WM motor (ineligible after 18 months)
CLAIM2=$(curl -s -X POST http://localhost:8002/process-claim \
  -d '{"claim_id":"CLM-2026-TEST02","customer_id":"C002",
       "product_serial":"LG2025MH001","claim_amount_inr":6000,
       "issue_description":"Washing machine motor noise after 18 months"}')
echo "Claim 2: $(echo $CLAIM2 | python -c 'import json,sys; d=json.load(sys.stdin); print(d["decision"])')"
# Expected: REJECTED (motor warranty is 2 years, claim at 18 months = within warranty)

# Test Claim 3: High-value (HITL expected)
CLAIM3=$(curl -s -X POST http://localhost:8002/process-claim \
  -d '{"claim_id":"CLM-2026-TEST03","customer_id":"C003",
       "product_serial":"VL2023TN001","claim_amount_inr":45000,
       "issue_description":"Complete unit failure, high-value claim"}')
echo "Claim 3: $(echo $CLAIM3 | python -c 'import json,sys; d=json.load(sys.stdin); print(d["decision"], d["requires_human_review"])')"
# Expected: PENDING_REVIEW true

# Resume Claim 3 (HITL approval)
curl -s -X POST http://localhost:8002/claims/resume \
  -d '{"claim_id":"CLM-2026-TEST03","approver_id":"OPS-001",
       "decision":"APPROVED","decision_reason":"Reviewed - legitimate unit failure"}'

# Test Claim 4: GraphRAG — find coverage + provider
curl -s -X POST http://localhost:8003/find-warranty-coverage \
  -d '{"query":"Is my Samsung AC covered?","serial_number":"SA2024KA001","customer_id":"C001"}'

# Test Claim 5: SQL agent — business question
REQ=$(curl -s -X POST http://localhost:8005/ask \
  -d '{"question":"How many claims processed this week?","requested_by":"OPS-001"}')
REQ_ID=$(echo $REQ | python -c 'import json,sys; print(json.load(sys.stdin)["request_id"])')
curl -s -X POST http://localhost:8005/approve \
  -d "{\"request_id\":\"$REQ_ID\",\"approver_id\":\"OPS-001\",\"approved\":true}"
```

**Verification targets for Saturday:**
- [ ] All 5 claims processed without errors
- [ ] Claim 1: decision=APPROVED
- [ ] Claim 3: HITL triggered and resumed successfully
- [ ] Claim 4: GraphRAG returns reasoning_path with nodes
- [ ] Claim 5: SQL executed and result returned
- [ ] PostgreSQL: `wams_claim_audit_log` has 3+ entries
- [ ] Langfuse: 5+ traces visible with spans and scores
- [ ] MCP tools: all 4 callable from Claude Code session

---

## SUN 12 JUL — Weekend Lab 2 (3h): Portfolio Publish to GitHub

### Lab Goals

```bash
# Step 1: Create GitHub repository
gh repo create wams-ai-services --public --description "WAMS AI Services — 5 Python AI microservices for warranty management"

# Step 2: Review what to include / exclude
# INCLUDE:
#   - All 5 service source code (no secrets)
#   - docker-compose.yml (with ${ENV_VAR} placeholders)
#   - .env.example (with placeholder values)
#   - docs/ADR.md, docs/ARCHITECTURE.md
#   - README.md (with architecture diagram)
#   - SQL migrations
#   - Eval results CSV

# EXCLUDE (add to .gitignore):
#   - .env (secrets)
#   - data/chroma_db/ (large vector store)
#   - data/warranty_docs/ (proprietary PDFs)
#   - __pycache__/ *.pyc
#   - .venv/ (virtual environments)

# Step 3: Generate architecture diagram
# Option A: ASCII in README (already have from WAMS docs)
# Option B: draw.io export as PNG
# Option C: Mermaid diagram in README

# Step 4: Add Langfuse screenshot
# Langfuse dashboard → export screenshot → docs/screenshots/langfuse_dashboard.png

# Step 5: Push
git add .
git commit -m "Initial WAMS AI Services portfolio — 5 production-ready AI microservices"
git push origin main

# Step 6: Add GitHub topics
gh repo edit wams-ai-services --add-topic langchain,langgraph,neo4j,mcp,fastapi,ai-agents,rag,python
```

---

## Week 7 Checklist — Course Complete

### Theory
- [ ] M12: Unity Catalog → WAMS PostgreSQL views mapping documented
- [ ] Approval gate pattern: can draw the flow in < 5 minutes
- [ ] Production checklist: security + reliability + observability all addressed
- [ ] Phase 2 AWS plan: App Runner + ECR + Terraform outlined
- [ ] Career: 3 specific next-learning priorities identified with Sasmita's input

### Build
- [ ] All 5 services healthy in docker-compose
- [ ] 5 real test claims processed end-to-end successfully
- [ ] HITL flow tested: pause → human decision → resume
- [ ] Langfuse: traces visible for all services
- [ ] WAMS ADR document written (6 decisions)
- [ ] GitHub repo published with README + architecture diagram
- [ ] .env.example covers all required env vars
- [ ] Langfuse screenshot in docs/screenshots/

### Portfolio ready
- [ ] GitHub repo URL shareable
- [ ] README explains system clearly to a non-AI reader
- [ ] docker-compose up → all services healthy (5 minutes from clone)
- [ ] Eval results show ≥80% RAG accuracy
- [ ] Langfuse cost/claim is documented

---

## Post-Course: Phase 2 Roadmap (July 2026 onwards)

```
July 2026:  Ed Donner Production Track (AWS Bedrock, Indic models, Docker production)
Aug 2026:   AWS App Runner deployment for all 5 WAMS AI services
Sep 2026:   Indic language support (Tamil/Kannada query rewriting with Sarvam)
Oct 2026:   Fine-tune embedding model on WAMS warranty corpus
Nov 2026:   A/B testing prompts in production using Langfuse experiments
Dec 2026:   WAMS AI services handling real warranty claims in production
```

**Congratulations — you've completed the 7-week WAMS Agentic AI engineering course.**
You've gone from zero Python AI to 5 production-grade AI services in 7 weeks.
