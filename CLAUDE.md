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
│   ├── WAMS_AI_Learning_Plan_v3.xlsx      ← master schedule (18.5h/week)
│   ├── WAMS_Week{N}_Learning_Plan.md      ← theory + lab guide per week
│   ├── WAMS_Week{N}_Implementation_Spec.md ← C4 diagrams + code for week N
│   ├── wams-platform-CLAUDE.md            ← Java repo CLAUDE.md template
│   └── wams-ai-services-CLAUDE.md         ← Python repo CLAUDE.md template
└── README.md
```

## Commands
```bash
# View current week
ls docs/ | grep Week

# Search all specs for a topic
grep -r "LangGraph" docs/

# Word count check (keep specs readable)
wc -l docs/WAMS_Week*.md
```

## Document conventions — ENFORCE THESE
- Every week = exactly 2 files: `WAMS_Week{N}_Learning_Plan.md` + `WAMS_Week{N}_Implementation_Spec.md`
- Week number = Sasmita session week (Week 1 = May 23–29 2026)
- Implementation spec MUST contain: C4 L1–L4 diagrams, all Java classes, all Python files, SQL migrations, docker-compose, status checklist, curl verification commands
- Learning plan MUST contain: per-day schedule table, theory explanation with Java mental-model comparisons, full working code labs, 10 WAMS test queries with expected answers
- Filenames: no spaces, use underscores, include week number
- Headings: sentence case always

## Content rules
- WAMS domain terms (never deviate): `claim` not ticket · `device` not product · `serviceProvider` not vendor · `fraudScore` not risk · `eligibleFlag` not approved · `claimNumber` not reference
- Code blocks: always include language tag (```java ```python ```sql ```bash)
- Status markers: `✅ DONE` · `🔨 IN PROGRESS` · `🔴 NOT STARTED` · `⚠️ BLOCKED`
- Port assignments: gateway=8080, claims=8081, customer=8082, provider=8083, rag=8001, agent=8002, graphrag=8003, mcp=8004

## Current state (update after each week)
- Active week: Week 2 (30 May – 05 Jun 2026)
- Week 1 started: 23 May 2026 (Sat) — Sasmita M1 Agentic AI Essentials + M2 Architecture Patterns
- Week 1 files: WAMS_Week1_Learning_Plan.md ✅ · WAMS_Week1_Implementation_Spec.md ✅
- Week 2 files: WAMS_Week2_Learning_Plan.md ✅ · WAMS_Week2_Implementation_Spec.md ✅
- Sasmita modules this week: M2 Agent Internals (continued) + M3 LangChain Data Ingestion
- Key build target: wams-rag-service (FastAPI + LangChain + ChromaDB) fully running in Docker

## Do NOT do
- Do not add code to this repo (code lives in wams-platform or wams-ai-services)
- Do not create files outside docs/
- Do not rename existing files (breaks cross-references in specs)
