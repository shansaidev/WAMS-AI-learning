---
name: wams-week-docs
description: Generate a new week's learning plan and implementation spec for the WAMS AI course. Trigger when asked to create Week N documents, produce study plan, write implementation spec, or generate next week's files.
---

# Skill: WAMS Weekly Document Generator

## When this skill is invoked
User asks to generate Week N learning plan or implementation spec, or says "create week N docs", "next week files", "write the spec for week N".

## Output: always two files per week

### File 1: WAMS_Week{N}_Learning_Plan.md

Required sections in order:
1. **Schedule table** — 7 rows (Mon–Sun), columns: Day · Sasmita 1.5h · Self-study 1h · Total. Weekend rows show 3h lab.
2. **AI ecosystem map** — ASCII table: Layer | What you learn | WAMS application. Layers: LLM APIs · Frameworks · Language · Graph DB · Java side.
3. **Per-day theory** — For EACH day (Mon–Sun): Sasmita session theory fully explained, Java mental-model comparison for every concept, WAMS application of that concept.
4. **Per-day lab** — For EACH weekday self-study session: full working Python or Java code (not snippets — complete runnable files), exact file paths, exact terminal commands.
5. **Weekend lab guides** — Saturday 3h + Sunday 3h: step-by-step with all code, infrastructure setup, test data (10 WAMS queries with expected answers for RAG labs).
6. **Week checklist** — 3 sections: Theory, Practical, Weekend Labs. Every item has a checkbox `- [ ]`.
7. **Week N+1 preview** — 3 bullets: what Sasmita covers, what Ed Donner chapter to watch, weekend deliverable.

### File 2: WAMS_Week{N}_Implementation_Spec.md

Required sections in order:
1. **Deliverables table** — columns: # · Deliverable · Type · Target Day · Status (🔴)
2. **C4 Level 1** — System context ASCII diagram. WAMS in the world. External actors: Customer, Field Tech, OEM Brand, Ops Admin.
3. **C4 Level 2** — Container diagram ASCII. All services with ports. Mark week's deliverables with ★. Show Java vs Python boundary clearly.
4. **C4 Level 3** — Component diagram for each ★ service. Show internal components + their relationships.
5. **C4 Level 4** — Class/model diagram. Java: all @Entity fields + types + enums. Python: all Pydantic BaseModel fields with Field() annotations.
6. **Java project** — Full file tree, pom.xml complete, every Java class with all fields and methods (not stubs — working code), application.yml.
7. **SQL migrations** — All Flyway V{n}__*.sql files: CREATE TABLE with all columns + types + constraints + indexes + test data INSERTs.
8. **Python project** — Full file tree, pyproject.toml, every Python file complete (not stubs).
9. **docker-compose.yml** — All services wired with healthchecks, env vars, volumes.
10. **Tests** — Java: unit test + integration test (Testcontainers). Python: pytest with 10 WAMS test cases.
11. **Status checklist** — 3 tables: Infrastructure · Java service · Python service. Every line item with 🔴.
12. **API contract** — All endpoints for week's services: method + path + request JSON + response JSON.
13. **Verification commands** — Numbered bash commands in execution order. Each has expected output commented.
14. **Week N+1 additions** — What gets added next week (table).

## WAMS context to embed in every file

**Course schedule:**
- Sasmita: Mon–Fri, 1.5h/day (starts 19 May 2026)
- Self-study: +1h/day weekdays (Ed Donner or WAMS build)
- Saturday: 3h lab
- Sunday: 3h lab
- Total: 18.5h/week

**Sasmita module sequence:**
- Week 1: M1 Agentic AI Essentials + M2 Architecture start
- Week 2: M2 complete + M3 LangChain LCEL start
- Week 3: M3 complete + M4 LangGraph
- Week 4: M5 Agentic RAG + M6 Neo4j KG
- Week 5: M7 GraphRAG + M8 MCP
- Week 6: M9 Safety + M10 Langfuse + M11 n8n
- Week 7: M12 Text-to-SQL + Portfolio close

**Ed Donner parallel tracks:**
- Wk 1–3: Core Track Wk1 (LLM API), Wk2 (structured output), Wk5 (RAG)
- Wk 3–4: Agentic Track Wk3 (LangGraph), Wk4 (CrewAI)
- Wk 5: Agentic Track Wk6 (MCP)
- Wk 6: Production Track Wk4 (Langfuse prod)

**Java service ports:** gateway=8080, claims=8081, customer=8082, provider=8083
**Python service ports:** rag=8001, agent=8002, graphrag=8003, mcp=8004

**Tech stack:**
- Java: 25, Spring Boot 3.5, PostgreSQL 16, Flyway, Resilience4j, WebClient, Testcontainers
- Python: 3.12, FastAPI, uv, Pydantic v2, LangChain 0.3, LangGraph, ChromaDB, sentence-transformers, Neo4j
- LLM: claude-sonnet-4-20250514 (primary), claude-haiku-4-5-20251001 (fallback)
- Embedding: sentence-transformers/all-MiniLM-L6-v2 (local, no API cost)

**WAMS domain terms:** claim · device · warranty · serviceProvider · fraudScore · eligibleFlag · claimNumber · claimAuditLog

**Test data always used:**
- 5 customers: Rajesh Kumar (Chennai/Tamil), Priya Sharma (Bangalore/Kannada), Suresh Nair (Mumbai/Marathi), Anitha Reddy (Hyderabad/Telugu), Mohammed Ali (Chennai/Tamil)
- 5 devices: Samsung AC, LG WM, Voltas AC, Daikin AC, Whirlpool WM
- 10 standard RAG test queries (always same set — see shared/wams_test_data.py)

## Quality gates before completing
- [ ] Learning plan: every day has both Sasmita theory AND self-study code
- [ ] Learning plan: weekend labs have complete runnable code (not pseudocode)
- [ ] Impl spec: all 4 C4 levels present
- [ ] Impl spec: all Java entity fields have types (no `// fields here` stubs)
- [ ] Impl spec: all SQL has test data INSERTs
- [ ] Impl spec: status checklist has 🔴 on every item (not pre-filled)
- [ ] Impl spec: verification commands have expected output
- [ ] Both files: WAMS domain terms consistent
