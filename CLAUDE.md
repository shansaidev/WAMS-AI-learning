# WAMS-AI — Learning Docs Repo

## What this repo is
Learning artefacts for the Sasmita/Durgosoft Agentic AI course + WAMS project design.
Not a code repo. Contains: MD specs, XLSX plans, CLAUDE.md templates, curriculum notes.

## Location
`D:\me\learn\ai\durga-soft\WAMS-AI\`

## Directory map
```
WAMS-AI/
├── docs/
│   ├── learning-plans/
│   │   ├── WAMS_AI_Learning_Plan_v4.xlsx      ← master schedule (18.5h/week, all 7 weeks)
│   │   ├── WAMS_Week1_Learning_Plan.md        ← Week 1: M1 + M2 theory + labs
│   │   ├── WAMS_Week1_Implementation_Spec.md  ← Week 1: Java scaffold + wams-rag-service skeleton
│   │   ├── WAMS_Week2_Learning_Plan.md        ← Week 2: M2 + M3 theory + labs
│   │   ├── WAMS_Week2_Implementation_Spec.md  ← Week 2: wams-rag-service full RAG chain
│   │   ├── WAMS_Week3_Learning_Plan.md        ← Week 3: M3 LCEL + M4 LangGraph
│   │   ├── WAMS_Week3_Implementation_Spec.md  ← Week 3: wams-agent-service LangGraph workflow
│   │   ├── WAMS_Week4_Learning_Plan.md        ← Week 4: M5 Agentic RAG + M6 Neo4j
│   │   ├── WAMS_Week4_Implementation_Spec.md  ← Week 4: Agentic RAG upgrade + Neo4j 100 nodes
│   │   ├── WAMS_Week5_Learning_Plan.md        ← Week 5: M7 GraphRAG + M8 MCP
│   │   ├── WAMS_Week5_Implementation_Spec.md  ← Week 5: wams-graphrag-service + wams-mcp-server
│   │   ├── WAMS_Week6_Learning_Plan.md        ← Week 6: M9 Safety + M10 Langfuse + M11 n8n
│   │   ├── WAMS_Week6_Implementation_Spec.md  ← Week 6: guardrails + Text-to-SQL + observability
│   │   ├── WAMS_Week7_Learning_Plan.md        ← Week 7: M12 + course wrap-up + Phase 2 plan
│   │   └── WAMS_Week7_Implementation_Spec.md  ← Week 7: full integration + portfolio publish
│   ├── theory/
│   │   ├── AI_Transformers_Theory.md
│   │   └── LLM_Theory_and_ML_Taxonomy.md
│   └── susmita-curriculum.txt                 ← Sasmita course syllabus (raw)
└── README.md
```

## Commands
```bash
# View all week files
ls docs/learning-plans/ | grep Week

# Search all specs for a topic
grep -r "LangGraph" docs/learning-plans/

# Word count check (keep specs readable)
wc -l docs/learning-plans/WAMS_Week*.md
```

## Document conventions — ENFORCE THESE
- Every week = exactly 2 files: `WAMS_Week{N}_Learning_Plan.md` + `WAMS_Week{N}_Implementation_Spec.md`
- All files live in `docs/learning-plans/` — never in `docs/` root
- Week number = Sasmita session week (Week 1 = May 25–31 2026)
- Implementation spec MUST contain: C4 L1–L4 diagrams, all Java classes, all Python files, SQL migrations, docker-compose, status checklist, curl verification commands
- Learning plan MUST contain: per-day schedule table, theory explanation with Java mental-model comparisons, full working code labs, 10 WAMS test queries with expected answers
- Filenames: no spaces, use underscores, include week number
- Headings: sentence case always

## Content rules
- WAMS domain terms (never deviate): `claim` not ticket · `device` not product · `serviceProvider` not vendor · `fraudScore` not risk · `eligibleFlag` not approved · `claimNumber` not reference
- Code blocks: always include language tag (```java ```python ```sql ```bash)
- Status markers: `✅ DONE` · `🔨 IN PROGRESS` · `🔴 NOT STARTED` · `⚠️ BLOCKED`
- Port assignments: gateway=8080, claims=8081, customer=8082, provider=8083, rag=8001, agent=8002, graphrag=8003, mcp=8004

## Weekly schedule (all 7 weeks)
| Week | Dates | Sasmita Modules | Key Build Target |
|------|-------|-----------------|------------------|
| 1 | 25–31 May 2026 | M1 Agentic AI Essentials + M2 Architecture | Java scaffold + wams-rag-service skeleton |
| 2 | 01–07 Jun 2026 | M2 Agent Internals + M3 LangChain Data Ingestion | wams-rag-service full RAG in Docker |
| 3 | 08–14 Jun 2026 | M3 LCEL/Reliability + M4 LangGraph | wams-agent-service LangGraph claim workflow |
| 4 | 15–21 Jun 2026 | M5 Agentic RAG + M6 Knowledge Graphs (Neo4j) | Agentic RAG + 100-node Neo4j graph |
| 5 | 22–28 Jun 2026 | M7 GraphRAG + M8 MCP | wams-graphrag-service + wams-mcp-server |
| 6 | 29 Jun–05 Jul 2026 | M9 Safety/Guardrails + M10 Langfuse + M11 n8n | Text-to-SQL + full Langfuse observability |
| 7 | 06–12 Jul 2026 | M12 Databricks/Text-to-SQL + Course wrap-up | Full integration test + portfolio publish |

## Current state (update after each week)
- **Active week:** Week 2 (01–07 Jun 2026)
- **Course start:** 25 May 2026 (Mon) — Sasmita course first session
- Week 1 files: WAMS_Week1_Learning_Plan.md ✅ · WAMS_Week1_Implementation_Spec.md ✅
- Week 2 files: WAMS_Week2_Learning_Plan.md ✅ · WAMS_Week2_Implementation_Spec.md ✅
- Week 3 files: WAMS_Week3_Learning_Plan.md ✅ · WAMS_Week3_Implementation_Spec.md ✅
- Week 4 files: WAMS_Week4_Learning_Plan.md ✅ · WAMS_Week4_Implementation_Spec.md ✅
- Week 5 files: WAMS_Week5_Learning_Plan.md ✅ · WAMS_Week5_Implementation_Spec.md ✅
- Week 6 files: WAMS_Week6_Learning_Plan.md ✅ · WAMS_Week6_Implementation_Spec.md ✅
- Week 7 files: WAMS_Week7_Learning_Plan.md ✅ · WAMS_Week7_Implementation_Spec.md ✅

## WAMS AI services (5 projects → 5 Python services)
| Service | Port | Tech Stack | Sasmita Project | Target Date |
|---------|------|-----------|-----------------|-------------|
| wams-rag-service | 8001 | FastAPI + LangChain + ChromaDB | P5 Observability base | Week 2 |
| wams-agent-service | 8002 | FastAPI + LangGraph + PostgreSQL | P2 Multi-Agent Claim Workflow | Wed 24 Jun |
| wams-graphrag-service | 8003 | FastAPI + Neo4j + ChromaDB | P1 Knowledge Intelligence | Sat 27 Jun |
| wams-mcp-server | 8004 | FastAPI + MCP SDK | P3 MCP Tool-Augmented Agent | Sun 28 Jun |
| wams-sql-agent | 8005 | FastAPI + LangChain + psycopg2 | P4 Text-to-SQL Ops Agent | Sat 04 Jul |

## Do NOT do
- Do not add code to this repo (code lives in wams-platform or wams-ai-services)
- Do not create files outside `docs/`
- Do not rename existing files (breaks cross-references in specs)
- Do not put week files in `docs/` root — they belong in `docs/learning-plans/`
